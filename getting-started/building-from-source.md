# Building from source

Most people run a release archive or the container image — see [Installation](installation). This
page is for contributors and for anyone who wants to build rDownloader themselves: the
prerequisites, a local run, the build for every platform, the plugin components and the checks a
change is expected to pass.

## Prerequisites

| Tool | Version | Notes |
| --- | --- | --- |
| Rust | 1.98 (stable), Edition 2024 | `rust-toolchain.toml` installs Rustfmt, Clippy, `llvm-tools` and the targets `wasm32-unknown-unknown`, `wasm32-wasip1`, `wasm32-wasip2` and `x86_64-pc-windows-msvc` automatically on the first `cargo` invocation. |
| Node / npm | 24 / 11 | Only needed for the web frontend. |
| C toolchain | platform-specific | See the platform sections below. |

**Build the web frontend before the first `cargo build`.** The interface is embedded into the
binary at compile time from `web/dist`, so without it the build of `rd-api` fails:

```bash
npm ci --prefix web
npm run build --prefix web
```

Release builds use `--locked`, so exactly the versions from `Cargo.lock` are used. The release
profile uses thin LTO, `codegen-units = 1` and symbol stripping. Results land under
`target/release/`, or `target/<TARGET>/release/` when `--target` is passed.

## Running from source

```bash
npm ci --prefix web
npm run build --prefix web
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
npm ci --prefix web && npm run build --prefix web
cargo build --locked --release -p rdownloader -p rd-capture
./target/release/rdownloader --version
```

The official Linux release is built for `x86_64-unknown-linux-gnu` and linked against the glibc of
the build system.

## macOS

Needs the Xcode Command Line Tools (`xcode-select --install`). The release artefacts are built
separately for Intel (`x86_64-apple-darwin`) and Apple Silicon (`aarch64-apple-darwin`); locally
the host target is enough:

```bash
npm ci --prefix web && npm run build --prefix web
cargo build --locked --release -p rdownloader -p rd-capture
```

For the other target: `rustup target add <TARGET>`, then
`cargo build --locked --release --target <TARGET> -p rdownloader -p rd-capture`.

## Windows

Needs the Visual Studio Build Tools with the *Desktop development with C++* workload (MSVC
compiler, Windows SDK including `rc.exe`) and Rust through `rustup` with the
`stable-x86_64-pc-windows-msvc` toolchain.

```powershell
npm ci --prefix web
npm run build --prefix web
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
npm ci --prefix web && npm run build --prefix web
cargo xwin build --locked --release --target x86_64-pc-windows-msvc \
  -p rdownloader -p rd-capture
```

`rdownloader doctor` names missing cross-build tools. Without `clang-cl` or `lld-link` and without
the rights to install them, the Docker build produces both executables in the (ignored) folder
`artifacts/windows/`:

```bash
docker build --file docker/Dockerfile.xwin --target artifacts \
  --output type=local,dest=artifacts/windows .
```

## The container image

`docker/Dockerfile` is a multi-stage build: the frontend in `node:24-bookworm-slim`, the Rust build
in `rust:1.98-bookworm`, the runtime in `debian:bookworm-slim`. Beside `rdownloader` the runtime
carries the external tools the service calls — ffmpeg, yt-dlp, streamlink, gallery-dl, apprise,
7-Zip and par2. The desktop capture agent is not included. Running it is described in
[Docker and NAS](docker-and-nas).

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
project's release key. Writing a plugin of your own starts at
[Developing a plugin](developing-a-plugin).

## Checks

`scripts/check.sh` runs the checks that matter for a change and only those — it prints what it
skipped and why — and `scripts/check.sh --full` runs everything. The individual commands:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo nextest run --workspace
SQLX_OFFLINE=true cargo sqlx prepare --check --workspace
npm run typecheck --prefix web          # incremental; typecheck:full is the CI one
npm run test --prefix web
npm run build --prefix web
scripts/build-extension.sh
```

What they need:

- `cargo sqlx prepare --check`: the SQLx CLI,
  `cargo install sqlx-cli --version 0.8.6 --locked --no-default-features --features sqlite-unbundled`.
- `cargo nextest`: the Nextest CLI. The supply-chain check is `cargo deny check` against `deny.toml`.
- `scripts/build-extension.sh`: `zip` and `unzip`, because the two archives are the extension's
  release artefact.
- `cargo nextest run --workspace` needs the bundled plugin components to exist, since `cargo test`
  never builds for the wasm target: build them with `scripts/build-plugins.sh --components-only`.
  A contract test whose component is missing fails and names the command.
  `scripts/build-plugins.sh --list-missing` names the missing ones. A checkout without the wasm
  toolchain leaves those tests out on purpose with `cargo nextest run -P no-components --workspace`,
  which counts them as *skipped*, not passed.

Legal test files for manual download checks are listed in
[`testfile/README.md`](https://github.com/degoya/rDownloader/blob/main/testfile/README.md).
How a pull request reaches the project is in
[`CONTRIBUTING.md`](https://github.com/degoya/rDownloader/blob/main/CONTRIBUTING.md).

## How the release artefacts are built

A tag of the form `v*.*.*` runs `.github/workflows/release.yml`. It builds `rdownloader` and
`rdownloader-capture` for Linux x86-64, Windows x86-64 and macOS x86-64 and aarch64, packs them with
the portable launchers, `LICENSE` and `README.md`, and adds the NZB helper app to the macOS
archives. It also produces an SPDX SBOM and `SHA256SUMS`, signs the checksums with Sigstore and
publishes a GitHub release. The multi-arch container image goes to `ghcr.io/degoya/rdownloader`
with the tag's own name, `v<version>`, and `latest`, with provenance and SBOM, signed with
`cosign`.

## Related pages

- [Installation](installation) — release archives, the container, autostart
- [Developing a plugin](developing-a-plugin)
- [Troubleshooting](troubleshooting)
