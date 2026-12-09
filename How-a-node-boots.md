What happens between `kona create cluster` and a Ready node. Code:
`internal/cluster/cluster.go` (`Create`, `ensureNode`),
`internal/runtime/container` (`RunArgs`), `images/node/kona-node`.

## 1. Plan

`Create` checks the host (the `doctor` checks), then plans the cluster and
saves it to `~/Library/Application Support/kona/<cluster>/cluster.json`
before creating anything, so a crash leaves state that `delete` (or a
`create --retain` resume) can work from:

- **Subnet**: the first `/24` from `192.168.70.0` to `192.168.99.0` that
  overlaps no existing `container` network (`netplan.PickSubnet`).
- **Addresses**: control planes from `.10`, workers from `.20`, the registry
  at `.200` (`netplan`).
- **MACs**: derived from the cluster and node name (`netplan.MAC`), so a
  node keeps its MAC across recreation.
- **Secrets**: join tokens (and on kubeadm the certificate key) in
  `secrets.json`, mode 0600.

## 2. Network and volumes

- `container network create kona-<cluster> --subnet <subnet>`.
- Control planes get a 10G block volume (`<node>-data`) for the datastore:
  kine/SQLite or etcd on k3s, etcd on kubeadm.

Everything kona creates in `container` carries the labels
`kona.cluster=<cluster>` and `kona.role=<role>`. That's how
`get clusters` finds orphans and `delete --all` finds everything.

## 3. `container run`

Each node is one `container run`, built by `RunArgs`:

```text
container run -d --progress none --name kona-worker-1
  --cap-add ALL --masked-path NONE --read-only-path NONE
  --init                                    # k3s only
  --tmpfs /run --tmpfs /tmp                 # kubeadm only
  --kernel ~/Library/Application Support/kona/kernels/vmlinux-6.18.35-kona
  --network kona-kona,mac=<mac>,mtu=1500
  --dns <resolver>
  --cpus 2 --memory 2G
  -e KONA_NODE_IP=192.168.70.20/24 -e K3S_TOKEN=…
  -e KONA_REQUIRE=CONFIG_NET_SCH_INGRESS                     # Cilium only
  -l kona.cluster=kona -l kona.role=worker
  -v kona-control-plane-1-data:/var/lib/rancher/k3s/server/db   # control planes
  ghcr.io/lestex/kona-node:v1.37.0-k3s1-r2
  agent --server https://192.168.70.10:6443 --node-ip 192.168.70.20 …
```

- `--cap-add ALL`, no masked or read-only `/proc` and `/sys` paths:
  containerd and the kubelet need them, as in `container`'s own k8s mode.
- `--init` (k3s): `container`'s init is PID 1 and reaps zombies. kubeadm
  images run systemd as PID 1 instead, which needs `/run` and `/tmp` as
  tmpfs.
- `--network …,mac=`: a fixed MAC. `container` has **no static IP
  option**; the address is fixed inside the VM (next step).

## 4. `kona-node`, inside the VM

The image's entrypoint, `images/node/kona-node`, prepares the VM and then
hands over to the distribution:

1. **Address.** `container`'s allocator gives the VM an address from
   anywhere in the subnet, possibly another node's static IP. `kona-node`
   flushes eth0's IPv4 addresses, adds `KONA_NODE_IP`, restores the default
   route with the node IP as source, and sends a gratuitous ARP so the
   subnet forgets stale entries.
2. **Kernel features.** It checks bridge netfilter, overlayfs, cgroup v2,
   nf_tables and VXLAN. A missing one stops the node with exit code 78 and
   the `CONFIG_*` name, instead of a kubelet failing obscurely later.
   Features listed in `KONA_REQUIRE` are checked too: kona sets it on
   Cilium nodes to `CONFIG_NET_SCH_INGRESS` (the clsact qdisc Cilium
   attaches to, checked with `tc`), from `cni.CiliumKernelRequires()`.
   The entrypoint can also check `CONFIG_GENEVE`, which nothing requires
   while Cilium uses VXLAN.
3. **cgroup v2** (k3s): moves every process into `/init` and delegates all
   controllers to child cgroups. Otherwise the kubelet can't create
   `kubepods` with controllers ("no internal processes" rule). systemd
   does this itself on kubeadm.
4. **Mount propagation.** `mount --make-rshared /` and a shared bpffs at
   `/sys/fs/bpf`. Every mount starts private in the VM, but CNIs mount
   into the node from pods (Cilium's bpffs and cgroup2), as in kind.
5. **sysctls.** IP forwarding, bridge-nf-call-iptables, and higher inotify
   limits.
6. **Hand-over.**
   - k3s: starts chronyd (guest clocks stop while the Mac sleeps; chrony
     steps them back), then `exec k3s server|agent <args>`.
   - kubeadm: writes `--node-ip` for the kubelet, then `exec /sbin/init`.

## 5. Bootstrap and wait

- **k3s** bootstraps itself from its arguments: the first control plane
  with `--cluster-init` for HA, others with `--server`, workers as agents
  with the shared token.
- **kubeadm**: kona writes a kubeadm config into each node and runs
  `kubeadm init --config … --upload-certs` on the first control plane
  (with `--skip-phases=addon/kube-proxy` for Cilium), then
  `kubeadm join --config …` everywhere else. The join config carries the
  token, the CA hash read from the first control plane, and for extra
  control planes the certificate key. Without Cilium, kona applies the
  embedded flannel manifest.
- With `--cni cilium`, kona installs Cilium from the Mac with the pinned
  `cilium` CLI, using a private Helm home under the state folder.
- If images were loaded before, the node gets the registry mirror files
  (`hosts.toml`).

`create` then waits until `/readyz` answers, every node is Ready with its
**current** boot ID, and `kona verify cluster` passes. It writes the
kubeconfig, sets the phase in `cluster.json` to `ready`, and prints the
`kubectl` line.

On failure everything is rolled back, unless `--retain` was given; then
`create` with the same name resumes, because each step checks what
already exists.
