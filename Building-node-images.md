Every node VM boots one of two images from `ghcr.io/lestex/kona-node`:

| Tag | Distribution | Built from |
|---|---|---|
| `v1.37.0-k3s1-r2` (`K3S_VERSION`, `+` → `-`) | k3s | `images/node/Containerfile` |
| `v1.37.1-kubeadm-r2` (`KUBERNETES_VERSION` + `-kubeadm`) | kubeadm | `images/node/Containerfile.kubeadm` |

OCI tags can't contain `+`, hence `v1.37.0-k3s1` for k3s `v1.37.0+k3s1`.
The `-r2` is `NODE_IMAGE_REVISION` from `versions.env`. `container` never
re-pulls a tag it already has, so **bump the revision in any PR that
changes the image files** without changing a Kubernetes version;
otherwise machines that have the old image keep running it.

The tag is computed in two places that must agree: `images/node/Makefile`
and `distro.Image()` in `internal/distro` (used by each distro's
`DefaultImage()`).

## What's in them

Both start from `fedora:44` pinned by digest (`FEDORA_DIGEST`), and every
download is checked against a sha256 from `versions.env`.

**k3s image**
- Packages: chrony, conntrack, ethtool, iproute, iptables-nft, nftables,
  kmod, procps, util-linux, zstd.
- The `k3s` binary, with `kubectl`, `crictl` and `ctr` as symlinks to it.
  k3s bundles containerd, runc, flannel and the CNI plugins.
- k3s's **air-gap images** in `/var/lib/rancher/k3s/agent/images/`, so a
  node starts without pulling its system images. That's most of why k3s
  clusters come up in seconds.
- Entrypoint `kona-node`, which execs `k3s server|agent …` with the args
  `internal/distro/k3s` computes. PID 1 is `container`'s init (`--init`).

**kubeadm image**
- Packages as above plus systemd and socat. systemd is PID 1; units that
  make no sense in a VM (udevd, resolved, networkd, logind, getty,
  firstboot) are masked.
- kubeadm, kubelet, kubectl from `dl.k8s.io`; containerd, runc, the CNI
  plugins, crictl and etcdctl from their GitHub releases.
- `images/node/kubeadm/etc/`: containerd config (`config_path` for
  registry mirrors), the containerd and kubelet units, and the kubeadm
  kubelet drop-in.
- Entrypoint `kona-node` with `KONA_INIT=systemd`, which prepares the VM
  and then execs `/sbin/init`.

What `kona-node` does at boot is in [How a node boots](How-a-node-boots).

## Building locally

```sh
make -C images/node build            # k3s
make -C images/node build-kubeadm    # kubeadm
make -C images/node print-image      # the tag it builds
```

This runs `container build` with 4 vCPUs and 4 GB, the host's first IPv4
resolver as `--dns` (`container`'s builder DNS forwarder isn't reliable on
every network), and every pin from `versions.env` as a `--build-arg`. The
image is tagged with its `ghcr.io/lestex/kona-node:<tag>` name, so `kona
create cluster` uses the local build instead of pulling, as long as it's
in the local image store.

To test a changed image without touching that tag, build it under another
name and pass it explicitly:

```sh
make -C images/node build REPO=localhost/kona-node
kona create cluster itest --image localhost/kona-node:v1.37.0-k3s1-r2
```

A node that is already running keeps the image it booted from; recreate
the cluster to pick up a new one.

## Publishing

`.github/workflows/node-images.yml` builds both images on
`ubuntu-24.04-arm` with docker buildx, from the same Makefile:

```sh
make -C images/node build BUILD="docker buildx build --platform linux/arm64 --push \
  --label org.opencontainers.image.source=… --provenance=false"
```

- On a PR touching `images/node/**` or `versions.env`: build only (`--load`).
- On main, and on a manual run: push.
- `--provenance=false` keeps the image a single arm64 manifest, as a local
  `container build` makes, with no attestation manifest beside it.
- The `org.opencontainers.image.source` label links the package to the
  repository on GHCR.

The package must be **public**: kona pulls without credentials. GHCR makes
a new package private, so its visibility was switched once in the package
settings.

Tags are versions, not builds: a change to `kona-node` or a Containerfile
republishes the same tag. Macs that already have the image keep the old
one until it's removed from `container` (`container image rm …`) and
pulled again.

## Problems

- **`strconv.ParseInt: parsing ""`** during `container build`: the Fedora
  base cached by an older `container`. Remove it and build again; see
  [Apple container quirks](Apple-container-quirks).
- **A checksum mismatch** in a `RUN` step: the version and its pin in
  `versions.env` disagree. Regenerate the pins
  ([Bumping versions](Bumping-versions)).
