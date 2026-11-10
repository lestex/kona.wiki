kona's nodes boot their own Linux kernel (`container run --kernel`), not
`container`'s default. This page is about building and changing it. *Why*
each option is there is on the site:
[Guest kernel](https://alarin.dev/kona/kernel/).

## The pieces

| File | |
|---|---|
| `kernel/base-arm64.config` | `container`'s default kernel config, read from its `/proc/config.gz` |
| `kernel/kona.config` | the fragment kona adds on top (Cilium's tc/eBPF datapath, Geneve, socket diag, …) |
| `kernel/Containerfile` | the builder image: `ubuntu:22.04` pinned by digest, plus gcc, binutils, pahole |
| `kernel/build.sh` | runs inside the builder: merge configs, check, build `Image` |
| `kernel/Makefile` | builder image, source download, build, pin check |
| `versions.env` | `KERNEL_VERSION` and the pin `KONA_KERNEL_SHA256_ARM64` |

## Building

```sh
make -C kernel          # builder image → source tarball → build
make -C kernel check    # does the result match the pin?
```

1. **Builder image** (`make image`): `container build` of
   `kernel/Containerfile`, tagged `kona-kernel-builder:<version>`.
2. **Source** (`out/linux-<ver>.tar.xz`): downloaded from kernel.org and
   checked against kernel.org's `sha256sums.asc` before use. Downloaded
   once and kept in `kernel/out/`.
3. **Build** (`make kernel`): `container run` of the builder with
   `kernel/` mounted at `/kernel`, 8 vCPUs and 8 GB, running `build.sh`:
   - unpacks the source to `/kbuild` inside the VM (always a clean tree);
   - `merge_config.sh -m base-arm64.config kona.config`, then
     `make olddefconfig`;
   - **fails if any `CONFIG_X=y` from `kona.config` didn't survive**
     `olddefconfig`, printing its name. A dropped option almost always
     means an unmet dependency: find what it `depends on` and add that too;
   - builds `Image` with `LOCALVERSION=-kona`.
4. **Output** in `kernel/out/`: `vmlinux-<ver>-kona` (the uncompressed arm64
   `Image`, about 31 MB), `config-<ver>-kona` (the effective config) and
   `vmlinux-<ver>-kona.sha256`.

A full build takes about 10 minutes on an M-series Mac.

## Why the build is reproducible

The same source, config and builder image give a byte-identical `Image`
on any machine. That's what lets CI build the kernel and still match the
pin that was set from a Mac build. Three things had to be fixed for it:

- **Build stamps.** The kernel embeds the build user, host, time and build
  number in `/proc/version`. `build.sh` exports fixed values:
  `KBUILD_BUILD_TIMESTAMP="1970-01-01 00:00:00 UTC"`,
  `KBUILD_BUILD_USER=kona`, `KBUILD_BUILD_HOST=kona`,
  `KBUILD_BUILD_VERSION=1`. `uname -v` reads
  `#1 SMP 1970-01-01 00:00:00 UTC`.
- **BTF.** `CONFIG_DEBUG_INFO_BTF=y` makes pahole encode the kernel's type
  information. For pahole 1.25, the version in Ubuntu 22.04,
  `scripts/Makefile.btf` passes `-j<make jobs>`, and parallel pahole emits
  BTF types in a different order on every run (pahole only gained a
  `reproducible_build` mode in 1.26). Two builds differed in about 4 MB,
  all in the BTF section. `build.sh` passes Makefile.btf's 1.25 flags
  without `-j`:
  `PAHOLE_FLAGS="--btf_gen_floats --skip_encoding_btf_inconsistent_proto --btf_gen_optimized"`.
  Those flags are only right for 1.25, so `build.sh` checks
  `pahole --version` and stops on anything else.
- **Nothing random in the config.** `CONFIG_MODULES` is off, so there's no
  module signing key, and `CONFIG_RANDSTRUCT_NONE=y`.

To check reproducibility yourself, build twice and compare:

```sh
make -C kernel && cp kernel/out/vmlinux-*-kona /tmp/a
make -C kernel && cmp /tmp/a kernel/out/vmlinux-*-kona && echo identical
```

If two builds differ, `cmp -l a b | awk '{print int(($1-1)/65536)}' | uniq -c`
shows where; `diff <(strings -n 8 a) <(strings -n 8 b)` usually names it
(type names in a different order means BTF).

**Not pinned:** the builder's apt packages come from the Ubuntu 22.04
archive at build time. If Ubuntu updates gcc, binutils or pahole, the next
build stops matching the pin. The pin check then fails rather than
publishing a different kernel; update the pin on purpose if the new build
is fine.

## Changing the kernel

1. Edit `kernel/kona.config`, or bump `KERNEL_VERSION` in `versions.env`.
   For a new kernel version, regenerate `base-arm64.config` from the
   matching `container` default kernel if there is one:
   `container run --rm alpine:3.22 zcat /proc/config.gz > kernel/base-arm64.config`.
2. `make -C kernel`. Fix any option `build.sh` reports as dropped.
3. Test it: `kona kernel install --from kernel/out/vmlinux-<ver>-kona`
   **after** updating the pin (step 4), or pass it to one test cluster with
   `kona create cluster ktest --kernel "$PWD/kernel/out/vmlinux-<ver>-kona"`.
   A Cilium cluster (`--cni cilium`) exercises the most kernel features.
   `spikes/01-kernel/probe.sh <kernel>` boots it and lists features.
4. Put the new sha256 (from `kernel/out/vmlinux-<ver>-kona.sha256`) in
   `KONA_KERNEL_SHA256_ARM64`.
5. Open a PR. `kernel.yml` rebuilds it on GitHub's arm64 Linux runner and
   fails unless the result matches the pin.
6. On merge to main, `kernel.yml` publishes the GitHub release
   `kernel-<ver>-<sha256[:12]>` with the kernel, its `.sha256` and its
   config. `kona kernel install` downloads from that release.

The release tag contains the sha, so a config change without a version
bump becomes a new release and an existing one is never replaced. Kernel
releases aren't marked "latest"; kona's `v*` releases are. GoReleaser and
`make build` only look at `v*` tags, so `kernel-*` tags never become a
kona version.

## Existing clusters

A node VM keeps the kernel it was created with: `container start` after a
stop does **not** pick up a replaced kernel file. A new kernel reaches new
clusters and nodes added with `kona add node`. To move a cluster to it,
recreate the cluster.

## Builder problems

- **`strconv.ParseInt: parsing ""`** while building the builder image: a
  base image cached by an older `container`. Remove it
  (`container image rm docker.io/library/ubuntu@sha256:…`) and build again.
- **`content with digest sha256:… not found`** when running the builder:
  an older `container` stored the builder under an unqualified name
  (`kona-kernel-builder:<ver>`) next to the new
  `docker.io/library/kona-kernel-builder:<ver>`, and `run` picked the old
  one, whose layers are gone. `container image rm kona-kernel-builder:<ver>`
  fixes it. See [Apple container quirks](Apple-container-quirks).
- **Download fails behind a VPN**: the Makefile passes the host's first
  IPv4 resolver as `--dns`. Override with `make -C kernel DNS=1.1.1.1`.

## In CI

`kernel.yml` runs the same Makefile with docker in place of `container`:

```sh
make -C kernel kernel BUILD="docker build" RUN="docker run --rm"
make -C kernel check
```

It takes about 9 minutes on `ubuntu-24.04-arm`.
