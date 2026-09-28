# Building from source

Most people run a release archive or the container image — see [Installation](installation). This
page is for contributors and for anyone who wants to build rDownloader themselves: the
prerequisites, a local run, the build for every platform, the plugin components and the checks a
change is expected to pass.

## Prerequisites

| Tool | Version | Notes |
| --- | --- | --- |
| Rust | 1.98 (stable), Edition 2024 | `rust-toolchain.toml` installs Rustfmt, Clippy, `llvm-tools` and the targets `wasm32-unknown-unknown`, `wasm32-wasip1`, `wasm32-wasip2` and `x86_64-pc-windows-msvc` automatically on the first `cargo` invocation. |
| Node / pnpm | 24 / 12 | Only needed for the web frontend; the web tests need Node 24.15 or later. `web/package.json` pins the pnpm version (`packageManager`), and `corepack enable` provides exactly that one. |
| C toolchain | platform-specific | See the platform sections below. |

**Build the web frontend before the first `cargo build`.** The interface is embedded into the
binary at compile time from `web/dist`, so without it the build of `rd-api` fails:

```bash
pnpm --dir web install --frozen-lockfile
pnpm --dir web run build
```

Release builds use `--locked`, so exactly the versions from `Cargo.lock` are used. The release
profile uses thin LTO, `codegen-units = 1` and symbol stripping. Results land under
`target/release/`, or `target/<TARGET>/release/` when `--target` is passed.

A second profile, `release-test`, inherits `release` but builds in 16 code units without LTO: the
same optimisation level, much faster to build, slightly larger and slower binaries. It is for test
packages — `scripts/package-linux.sh --profile release-test`, `scripts/package-windows.sh
--profile release-test`, or `RD_PACKAGE_PROFILE=release-test` for both — and for the packager
`rd-pack`. A package's `VERSION.txt` names the profile it was built with; a release is always
built with `release`. Results land under `target/release-test/`.

## Running from source

```bash
pnpm --dir web install --frozen-lockfile
pnpm --dir web run build
cargo run -p rdownloader -- serve \
  --database data/rdownloader.sqlite3 \
  --downloads downloads \
  --listen 127.0.0.1:8710
```

The interface is then at `http://localhost:8710`; the first visit sets up the administrator
password (see [First run](first-run)). Under WSL2 on Windows 11 the same address works from the
Windows browser.

Plugin-related switches of `serve`:

- `--trusted-plugin-key KEY_ID=BASE64_PUBLIC_KEY` (repeatable) trusts an additional release key.
- `--plugin-development-mode` accepts unsigned packages. It is for local development only and
  relaxes nothing else.
- `--plugin-allow-local-targets` lets installed transfer backends dial loopback and private-network
  addresses — a second, separate switch, likewise for local development only.

On startup the installed signatures are verified again and the components are preloaded with
their manifest domain checks and their fuel, time, memory and response limits. See
[Installing and trust](installing-and-trust).

## Linux

Needs a C compiler and linker, for example `build-essential` on Debian and Ubuntu. No further
system libraries: TLS uses `rustls`, and SQLite is bundled.

```bash
pnpm --dir web install --frozen-lockfile && pnpm --dir web run build
cargo build --locked --release -p rdownloader -p rd-capture
./target/release/rdownloader --version
```

The official Linux release is built for `x86_64-unknown-linux-gnu` on `ubuntu-24.04` and for
`aarch64-unknown-linux-gnu` on GitHub's native `ubuntu-24.04-arm` runner, and linked against the
glibc of the build system (2.39). A binary you build runs only on a glibc at least as new as the
one of the system that built it.

## macOS

Needs the Xcode Command Line Tools (`xcode-select --install`). The release artefacts are built
separately for Intel (`x86_64-apple-darwin`) and Apple Silicon (`aarch64-apple-darwin`); locally
the host target is enough:

```bash
pnpm --dir web install --frozen-lockfile && pnpm --dir web run build
cargo build --locked --release -p rdownloader -p rd-capture
```

For the other target: `rustup target add <TARGET>`, then
`cargo build --locked --release --target <TARGET> -p rdownloader -p rd-capture`.

## Windows

Needs the Visual Studio Build Tools with the *Desktop development with C++* workload (MSVC
compiler, Windows SDK including `rc.exe`) and Rust through `rustup` with the
`stable-x86_64-pc-windows-msvc` toolchain.

```powershell
pnpm --dir web install --frozen-lockfile
pnpm --dir web run build
cargo build --locked --release --target x86_64-pc-windows-msvc -p rdownloader -p rd-capture
& target/x86_64-pc-windows-msvc/release/rdownloader.exe --version
& target/x86_64-pc-windows-msvc/release/rdownloader-capture.exe --version
```

`.cargo/config.toml` sets `+crt-static` for this target, so the MSVC runtime is linked statically
and the portable executables need no separate Visual C++ redistributable. Both binaries receive a
`longPathAware` manifest as a native resource, so the Windows SDK resource compiler must be on the
`PATH`.

### Cross-building for Windows from Linux or WSL2

Needs `cargo-xwin`, LLVM/Clang, LLD, NASM, CMake and Ninja. `cargo-xwin` downloads the MSVC CRT
and the Windows SDK itself on its first run.

```bash
sudo apt-get install -y clang cmake lld llvm nasm ninja-build
cargo install cargo-xwin --version 0.23.1 --locked
rustup target add x86_64-pc-windows-msvc
pnpm --dir web install --frozen-lockfile && pnpm --dir web run build
cargo xwin build --locked --release --target x86_64-pc-windows-msvc \
  -p rdownloader -p rd-capture
```

`rdownloader doctor` names missing cross-build tools concretely, `clang-cl` and `lld-link` among
them. `scripts/package-windows.sh` puts the executables into the (ignored) folder
`artifacts/windows/`; from Windows they are reachable via
`\\wsl.localhost\<Distro>\home\<user>\projects\rDownloader\artifacts\windows`. Exporting to the
Windows drive does not work when it is mounted read-only in WSL.

## The container image

`docker/Dockerfile` is a multi-stage build with two targets over one runtime stage in
`debian:trixie-slim` (glibc 2.41):

| Target | Binary | Used by |
| --- | --- | --- |
| `runtime` (default) | compiled in the image: the frontend in `node:24-bookworm-slim`, the binary in `rust:1.98-bookworm` | `scripts/docker.sh build`, a plain `docker build` |
| `prebuilt` | copied from `dist/docker/linux-<arch>/rdownloader` in the build context | CI and the release workflow |

Beside `rdownloader` the runtime carries the external tools the service calls — ffmpeg, yt-dlp,
streamlink, gallery-dl, apprise, 7-Zip with its RAR codec and par2. The desktop capture agent is
not included.

```bash
scripts/build-plugins.sh     # otherwise the image ships no bundled plugins
scripts/docker.sh build      # caps cargo, works around the Docker Desktop credential helper
```

To use the `prebuilt` target yourself, put a Linux binary built on a system with glibc 2.41 or
older where it expects one. The target runs `rdownloader --version` as its last step, so a
missing binary, one for the wrong architecture or one linked against a newer glibc fails the
image build rather than the first start:

```bash
mkdir -p dist/docker/linux-amd64
cp target/release/rdownloader dist/docker/linux-amd64/
docker build --file docker/Dockerfile --target prebuilt --tag rdownloader:local .
scripts/docker-smoke.sh rdownloader:local
```

Running the image is described in [Docker and NAS](docker-and-nas).

## Plugin components

The plugins are built with `cargo-component` as WebAssembly components **without WASI**.
`cargo-component` also needs the `wasm32-wasip1` target for its own componentisation; the finished
plugin nevertheless imports only the host contract.

```bash
cargo install cargo-component --version 0.21.1 --locked
cargo component build --release --target wasm32-unknown-unknown -p rd-plugin-ddownload
```

The results are under `target/wasm32-unknown-unknown/release/*.wasm`. A plugin must import nothing
outside `rdownloader:plugin`, above all no `wasi:` interface. `scripts/check-plugin-imports.sh`
enforces that by reading the component's import section with
[`wasm-tools`](https://github.com/bytecodealliance/wasm-tools) (`cargo install wasm-tools --locked`);
CI runs the same script. Without `wasm-tools` it falls back to a byte scan and says so.

`scripts/build-plugins.sh --components-only` builds every bundled component that is missing or
stale, unsigned, which is what the tests need; `--development` packages them unsigned into
`dist/dev-plugins` for a service started with `--plugin-development-mode`. Signed packages need the
project's release key.

Packaging, verifying and signing do not need the service. The publishing commands —
`plugin package|verify|conformance|new|index` and `site-rules sign|verify` — come in the small
`rd-pack` binary (`cargo build --profile release-test -p rd-pack`) with the same arguments as
`rdownloader`'s; `scripts/build-plugins.sh`, CI and the release workflow use it, so no web build
and no build of the whole service is needed to sign plugins. The three example plugins are built
and checked in CI but not bundled. Writing a plugin of your own starts at
[Developing a plugin](developing-a-plugin).

## Checks

`scripts/check.sh` runs the checks that matter for a change and only those — it prints what it
skipped and why — and `scripts/check.sh --full` runs everything. The individual commands:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo nextest run --workspace
SQLX_OFFLINE=true cargo sqlx prepare --check --workspace
pnpm --dir web run typecheck          # incremental; typecheck:full is the CI one
pnpm --dir web run test
pnpm --dir web run build              # no longer type-checks; see typecheck:full
scripts/build-extension.sh
```

What they need:

- `cargo sqlx prepare --check`: the SQLx CLI,
  `cargo install sqlx-cli --version 0.9.0 --locked --no-default-features --features sqlite-unbundled`.
- `cargo nextest`: the Nextest CLI. The supply-chain check is `cargo deny check` against `deny.toml`.
- `scripts/build-extension.sh`: `zip` and `unzip`, because the two archives are the extension's
  release artefact.
- `cargo nextest run --workspace` needs the bundled plugin components to exist, since `cargo test`
  never builds for the wasm target: build them with `scripts/build-plugins.sh --components-only`.
  A contract test whose component is missing fails and names the command.
  `scripts/build-plugins.sh --list-missing` names the missing ones. A checkout without the wasm
  toolchain leaves those tests out on purpose with `cargo nextest run -P no-components --workspace`,
  which counts them as *skipped*, not passed. CI runs the `ci` profile, which inherits that
  selection and adds a JUnit report (`target/nextest/ci/junit.xml`), one retry that reports a test
  passing on it as flaky, and a closing list of slow and flaky tests.

Legal test files for manual download checks are listed in
[`testfile/README.md`](https://github.com/degoya/rDownloader/blob/main/testfile/README.md).
How a pull request reaches the project is in
[`CONTRIBUTING.md`](https://github.com/degoya/rDownloader/blob/main/CONTRIBUTING.md).

## How the release artefacts are built

A tag of the form `v*.*.*` runs `.github/workflows/release.yml`. It builds `rdownloader` and
`rdownloader-capture` for Linux x86-64 and aarch64, Windows x86-64 and macOS x86-64 and aarch64,
packs them with the portable launchers, `LICENSE` and `README.md`, and adds the NZB helper app to
the macOS archives. It also produces an SPDX SBOM and `SHA256SUMS`, signs the checksums with
Sigstore and publishes a GitHub release, with the signed plugin packages and the plugin repository
index `rdownloader-plugin-index.json` beside them. The multi-arch container image is built from
the two Linux binaries (target `prebuilt`), smoke-tested on amd64 before anything is pushed, and
pushed to `ghcr.io/degoya/rdownloader` with the tag's own name, `v<version>`, and — for the newest
`vX.Y.Z` tag only — `latest`, with provenance and SBOM, signed with `cosign`.

## Related pages

- [Installation](installation) — release archives, the container, autostart
- [Developing a plugin](developing-a-plugin)
- [Troubleshooting](troubleshooting)
