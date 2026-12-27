<p align="center">
  <img src="https://go-zpkg.github.io/img/logo.svg" alt="go-zpkg" width="96" height="96">
</p>

<h1 align="center">go-zpkg</h1>

<p align="center">
  <em>A package manager in pure Go — run and install packages on <code>FROM scratch</code>,
  with one static binary each, a shared backend, and a signed, attested package registry.</em>
</p>

<p align="center">
  <a href="https://go-zpkg.github.io/">Home</a> ·
  <a href="https://go-zpkg.github.io/docs/latest/">Docs</a> ·
  <a href="https://github.com/go-zpkg/zpkx">zpkx</a> ·
  <a href="https://github.com/go-zpkg/zpkm">zpkm</a> ·
  <a href="https://github.com/go-zpkg/artifact">artifact</a>
</p>

---

Everything is `CGO_ENABLED=0` Go with no runtime dependencies of its own — single
static binaries that materialise a package's full dependency closure on demand and
work on a literally-empty `FROM scratch` image.

`zpkm` **installs**, `zpkx` **runs** without installing, and `zpks` **answers
about** packages. The last two ship from one release, because the word after
`zpkx` is a *package*: `zpkx ls` runs GNU ls, so the verbs needed a command of
their own.

| repo | role |
| --- | --- |
| [**zpkx**](https://github.com/go-zpkg/zpkx) | **runtime** — run packages on the fly (`zpkx node@22`), bring several into an environment (`zpkx +git +bash -- …`), and name and load environments with a module system that needs no Lmod |
| [**zpkm**](https://github.com/go-zpkg/zpkm) | **installer** — `install`/`uninstall`/`shim`/`list`/…, plus a `run` for scratch images |
| [**artifact**](https://github.com/go-zpkg/artifact) | **shared backend** — the artifact protocol: resolution, download, soname-exact `FROM scratch` closure completion, loader-aware exec |
| [**zpkb**](https://github.com/go-zpkg/zpkb) | **build tool** — pure Go, written from scratch: builds a recipe and packages an artifact, with the build *target* a first-class value, so Windows PE artifacts cross-build from a linux host |
| [**packages**](https://github.com/go-zpkg/packages) | **registry** — a pure-Go factory that builds **our own** recipes with `zpkb` and publishes **signed, attested** artifacts (SBOM + SLSA provenance + signature) |
| [**recipes**](https://github.com/go-zpkg/recipes) | **our recipes** — read through `ZPKG_RECIPES_OVERLAY`. Each one records in `provenance` which of the project's *own* build files it was written from, and separately whose packaging was read for facts |
| [**seed**](https://github.com/go-zpkg/seed) | **bootstrap** — gcc and glibc for x86_64 and aarch64, built from live-bootstrap's hex0 seed and published as signed images. The registry's packages are not built from it yet |
| [**sources**](https://github.com/go-zpkg/sources) | **source archives** — reserved for signed OCI copies of upstream tarballs; it holds none yet |
| [**mirror**](https://github.com/go-zpkg/mirror) | **mirror** — sync a local mirror of artifacts; serve it and point tools at it with `ZPKG_DIST` |
| [**registry-viewer**](https://github.com/go-zpkg/registry-viewer) | **the tree at <https://go-zpkg.github.io/packages/>** — a `CGO_ENABLED=0` WASM app drawing the registry as a filterable `TreeTable` to a `<canvas>`, with go-widgets/toolkit and go-widgets/painter, from the `registry.json` the factory emits |
| [**docs**](https://github.com/go-zpkg/docs) | **the documentation site** at <https://go-zpkg.github.io/docs/latest/> |
| [**brand**](https://github.com/go-zpkg/brand) | **logos and icons** |

## Install

One line each — it grabs the static binary for your os/arch from the named
release and verifies it against `SHA256SUMS`:

```sh
# Linux / macOS
curl -fsSL https://go-zpkg.github.io/install.sh | sh -s -- zpkm v0.11.0
curl -fsSL https://go-zpkg.github.io/install.sh | sh -s -- zpkx v0.47.0
curl -fsSL https://go-zpkg.github.io/install.sh | sh -s -- zpks v0.47.0
```

```powershell
# Windows (PowerShell)
irm https://go-zpkg.github.io/install.ps1 | iex
```

The version is named on purpose: this line copied today and the same line copied
in six months install the same bytes. Write `latest` where the version goes to
ask for the newest instead. Re-running *is* the updater — it skips the download
when the target version is already installed, and `ZPKM_FORCE=1` reinstalls
anyway. Go users can `go install github.com/go-zpkg/zpkm@latest`.

All three import `go-zpkg/artifact`, so there is one source of truth and no
duplication. `net/http` with an embedded CA bundle replaces curl+openssl;
`compress/gzip` + a pure-Go xz decoder replace info-zip+xz. The `packages`
factory signs every artifact against a pinned key, and `ZPKG_VERIFY=1` refuses
anything that does not verify. The tools and `artifact` are BSD-3-Clause, and CI
does not stop at cross-compiling: the suites **run** under `qemu-user` on arm64, riscv64,
ppc64le, s390x and loong64 — s390x because it is big-endian and nothing else is,
and this code reads formats it did not write.

The recipes are **written, not converted**: the upstream pantry this project
once tracked carries no licence, so it cannot seed ours. A source digest is
pinned in the recipe, and where upstream publishes a detached signature it is
verified at the moment that digest is recorded — against a key named by
fingerprint, with no keyserver ever asked.
