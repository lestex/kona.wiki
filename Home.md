Technical notes for people working **on** kona: how its pieces are built,
how a node boots, and the quirks of Apple `container` that shaped the
design.

To **use** kona, see the documentation site at
[alarin.dev/kona](https://alarin.dev/kona/).

## Pages

| Page | What it covers |
|---|---|
| [Development setup](Development-setup) | Toolchain, make targets, tests, a scratch state folder, the docs site |
| [Building the guest kernel](Building-the-guest-kernel) | The kona kernel: config, the reproducible build, changing it, publishing |
| [Building node images](Building-node-images) | The k3s and kubeadm images: what's in them, building, testing, publishing |
| [Bumping versions](Bumping-versions) | `versions.env`, checksums, and what to rebuild after a bump |
| [How a node boots](How-a-node-boots) | From `kona create cluster` to a Ready node: the `container run` flags and the `kona-node` entrypoint |
| [Apple container quirks](Apple-container-quirks) | Image store, address allocator, kernels, bridges: what `container` does that kona works with |

## Repository map

| Path | |
|---|---|
| `cmd/kona`, `internal/cli` | the binary and its command tree |
| `internal/cluster` | create, delete, start/stop, verify, `load image`, support bundle |
| `internal/distro/{k3s,kubeadm}` | what each distribution runs inside a node |
| `internal/cni` | flannel and Cilium installs |
| `internal/runtime/container` | the Apple `container` CLI client |
| `internal/netplan`, `internal/state`, `internal/kubeconfig` | addresses, state on disk, kubeconfigs |
| `internal/doctor`, `internal/kernel` | host checks, guest kernel install |
| `internal/version` | the pinned matrix linked in from `versions.env` |
| `images/node` | node image Containerfiles and the `kona-node` entrypoint |
| `kernel` | guest kernel config and build |
| `hack` | helper scripts (`pin-checksums.sh`, gates, repros) |
| `spikes` | Phase 0 feasibility spikes, kept as history |
| `docs`, `website` | the documentation site: pages, and its Hugo configuration |

The design records that the site already carries are not repeated here:
[networking](https://alarin.dev/kona/networking/),
[guest kernel options](https://alarin.dev/kona/kernel/),
[failure modes](https://alarin.dev/kona/failure-modes/),
[releasing](https://alarin.dev/kona/release/).
