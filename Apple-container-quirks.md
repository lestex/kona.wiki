Behaviour of Apple `container` (1.7.1 on macOS 26/27) that kona's design
depends on or works around. Each problem with its root cause and history
is in [Failure modes](https://alarin.dev/kona/failure-modes/); this page
is the working knowledge.

## Networking

**No static IPs.** `container network create --subnet` gives a NAT
network, and `container run --network name,mac=…` can fix a VM's MAC but
not its address. The allocator rotates over the whole subnet (`.2`–`.253`),
so a VM can get **another node's** static address. kona fixes addresses
inside the VM: the `kona-node` entrypoint (and the registry's) flushes
eth0's IPv4 addresses and adds the kona address (see
[How a node boots](How-a-node-boots)). Nothing in kona uses `container`'s
own address.

**One bridge per network.** Each `container` network is a vmnet bridge on
the Mac (`bridge100`, `bridge101`, …), with the Mac at `.1` and one
`vmenetN` member per VM. The numbers follow creation order and can change
after a reboot; find a cluster's bridge by its subnet:

```sh
ifconfig | grep -B3 'inet 192.168.70.1 '
```

**The Mac reaches node IPs directly**, so kona needs no port publishing.
Pod and Service IPs aren't routed to the Mac.

**DNS.** The vmnet gateway's DNS forwarder isn't reliable on every
network, so kona passes the Mac's first IPv4 resolver as `--dns` to nodes,
image builds and the kernel build. It must be IPv4: pods are IPv4-only
(flannel), and CoreDNS forwarding to an IPv6 resolver fails with
SERVFAIL.

**Large TCP segments.** vmnet can stall TCP between sibling VMs on
segmentation-offloaded super-frames; see the TSO entry in
[Failure modes](https://alarin.dev/kona/failure-modes/) and
`hack/repro-vmnet-tso.sh`.

**Local Network permission.** A Homebrew `container` is ad-hoc signed, so
macOS ties its Local Network permission to that exact build. That matters
for `-p` port publishing; kona publishes no ports, so it doesn't depend
on it (`kona doctor` notes it).

## VMs and kernels

**A VM keeps its kernel.** The `--kernel` file is taken when the
container is created. Replacing the file and running `container stop` and
`container start` still boots the old kernel. A new kernel needs a new VM.

**Fixed memory.** VMs don't balloon: a node holds all of `--memory` while
running.

## Image store

**Old cached images can break builds.** A base image cached by an older
`container` fails as a digest-pinned base in the 1.7.1 builder with
`strconv.ParseInt: parsing ""`. Remove it so it's pulled again:

```sh
container image ls --format json   # find the exact reference
container image rm docker.io/library/ubuntu@sha256:…
```

`container image rm docker.io/library/ubuntu:22.04` fails when the image
is stored under its digest reference; use the reference exactly as
`image ls --format json` shows it.

**Unqualified names from older versions.** Older `container` stored a
locally built image under the bare name (`kona-kernel-builder:6.18.35`);
1.7.1 stores `docker.io/library/kona-kernel-builder:6.18.35`. With both
present, `container run kona-kernel-builder:6.18.35` picks the old one,
which can fail with `content with digest sha256:… not found` once its
layers are gone. Remove the bare-named one.

**Pushing needs a platform.** `container image push` of a pulled
multi-platform image fails on missing content, because only the arm64
variant is local. kona pushes with `--platform linux/arm64` (`kona load
image`).

## CI

GitHub's macOS runners can't run `container` VMs, so CI builds node
images and the kernel with docker on `ubuntu-24.04-arm` from the same
Containerfiles and Makefiles (`BUILD=` / `RUN=` overrides). The kernel
build is reproducible, so both produce the same kernel. Unit tests run on
macos-26 with fakes.
