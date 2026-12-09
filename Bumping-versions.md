Every version kona depends on lives in **`versions.env`**, and only there.
The Makefile links it into the binary (`internal/version`), so `kona
version` prints it and the code reads pins with `version.Get` and
`version.Checksum`. The node image and kernel Makefiles `include` it.

## The groups

| Lines | Used by | After changing |
|---|---|---|
| `KUBERNETES_VERSION`, `K3S_VERSION`, `CONTAINERD_VERSION`, `RUNC_VERSION`, `CNI_PLUGINS_VERSION`, `CRICTL_VERSION`, `ETCD_VERSION` | node images | regenerate checksums, rebuild images |
| `FEDORA_DIGEST` | node images (base) | rebuild images |
| `FLANNEL_VERSION`, `FLANNEL_CNI_PLUGIN_VERSION` | kubeadm's flannel: `internal/distro/kubeadm/manifests/kube-flannel.yml`, embedded in the binary (k3s bundles its own flannel) | replace the manifest with the release's `kube-flannel.yml` |
| `SONOBUOY_VERSION` | the conformance gates in `docs/gates.md` | nothing |
| `CILIUM_VERSION`, `CILIUM_CLI_VERSION` | `--cni cilium`: the CLI is downloaded on the Mac, checked by sha256 | regenerate checksums |
| `REGISTRY_VERSION`, `REGISTRY_IMAGE_SHA256` | kona-registry (`kona load image`) | pin the new index digest |
| `KERNEL_VERSION`, `KONA_KERNEL_SHA256_ARM64` | the guest kernel | see [Building the guest kernel](Building-the-guest-kernel) |
| `CONTAINER_VERSION` | `kona doctor`'s minimum `container` version | nothing |
| `*_SHA256_*` | download checks | generated, never typed |

Pins whose name matches `*_SHA256*` or `*_DIGEST` are kept out of the
version matrix that `kona version` prints, and are read with
`version.Checksum`.

## Checksums

```sh
hack/pin-checksums.sh
```

prints a `versions.env` line for every downloaded artifact, taking each
sha256 from the checksum file the project itself publishes (k3s's
`sha256sum-arm64.txt`, `dl.k8s.io`'s `.sha256` files, containerd's
`.sha256sum`, etcd's `SHA256SUMS`, …), never from a download kona made.
It fails on a missing file or entry rather than printing an empty pin.
Paste its output over the existing lines.

The registry image is pinned by its **index** digest:

```sh
container image pull docker.io/library/registry:<version>
container image inspect docker.io/library/registry:<version>   # descriptor.digest
```

## A Kubernetes bump, step by step

1. Set `KUBERNETES_VERSION` and `K3S_VERSION` (and containerd, runc, CNI
   plugins, crictl, etcd if their upstream moved).
2. `hack/pin-checksums.sh` → paste into `versions.env`.
3. `make build`, then build both images locally
   (`make -C images/node build build-kubeadm`).
4. Create a cluster of each distribution, plus a Cilium and an HA one if
   the change could affect them, and run `kona verify cluster`.
5. PR. `node-images.yml` builds both images; on merge it publishes the new
   tags. The old tags stay on GHCR, so older kona releases keep working.
   A new Kubernetes version is a new tag by itself; reset nothing.
   `NODE_IMAGE_REVISION` only needs a bump when the image files change
   without a version change.

New node image tags only exist once the PR is merged, so a kona release
with the bump should be cut after `node-images.yml` has pushed.
