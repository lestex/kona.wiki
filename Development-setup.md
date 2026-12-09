## Toolchain

- **Go**: the version in `go.mod` (also in `.go-version`). CI uses the
  same through `setup-go` with `go-version-file: go.mod`.
- **Apple `container`**: `brew install container && container system start`.
  Needed for anything that touches VMs: node images, the kernel build,
  real clusters. Unit tests don't need it.
- **goreleaser**, **shellcheck**: for `make snapshot` and the shell checks
  CI runs.
- **hugo** (`brew install hugo`): for the docs site (`make docs-serve`).
  The Hextra theme is a Hugo module, fetched through Go.

### mise, gopls and VS Code

With mise managing Go, `go install`ed tools land in the folder of the Go
version that was active at the time. kona pins an exact patch version, so
inside the repo mise switches to it, and a `gopls` installed under another
version isn't found. VS Code's Go extension then fails with
`gopls is not provided by the active go@1.26.x`.

Install gopls once, independent of the Go version:

```sh
mise use -g go:golang.org/x/tools/gopls@latest
```

then reload the VS Code window.

## Make targets

| Target | |
|---|---|
| `make build` | `bin/kona`, with `versions.env` linked in |
| `make check` | gofmt, `go vet`, `go test`: what CI and the release run |
| `make snapshot` | the GoReleaser release build for this Mac, into `dist/` |
| `make changelog TAG=vX.Y.Z` | `CHANGELOG.md` from the commit log |
| `make docs-serve` / `make docs-build` | the docs site, live or strict build |
| `make -C images/node build` / `build-kubeadm` | node images |
| `make -C kernel` / `make -C kernel check` | the guest kernel, and its pin check |

Always build kona with `make`, not a bare `go build`: without the linked
matrix, `kona version` is empty and kona can't pick a node image or kernel.

## Tests

Every external command, `container` included, goes through the
`execx.Runner` interface, and tests swap in `execx.Fake`, which records
commands and returns canned output. So `go test ./...` needs no
`container`, no VM and no network.

Changes to cluster behaviour are checked on real clusters: `kona verify
cluster` is the quick check, and the gates in
[docs/gates.md](https://alarin.dev/kona/gates/) are the full ones.

## A scratch state folder

`KONA_HOME` moves kona's state (and the installed kernel) away from
`~/Library/Application Support/kona`:

```sh
export KONA_HOME=$(mktemp -d)
bin/kona kernel install
bin/kona create cluster scratch --workers 0
```

Clusters still live in the one `container` instance, so pick a cluster
name your other clusters don't use (subnets are picked free automatically). `kona get clusters` from
the default state folder shows clusters it doesn't know as `orphan`.

## Commits and PRs

Work goes on a plainly named branch from `main`, merged through a PR. CI
(`ci.yml`) runs `make check`, the build, the release snapshot and
shellcheck on macos-26; `node-images.yml`, `kernel.yml` and `docs.yml`
run when their files change.
