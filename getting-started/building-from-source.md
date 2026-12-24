# Building from source

This page is for contributors and for anyone who wants to build rDownloader themselves. If you only want to
use it, see [Installation](installation).

To get a running build on Linux or macOS:

1. Install Rust, Node, pnpm and a C toolchain. The versions are under [Prerequisites](#prerequisites).
2. Build the web interface **first**. It becomes part of the program:

   ```bash
   pnpm --dir web install --frozen-lockfile
   pnpm --dir web run build
   ```

3. Start the service with `cargo run -p rdownloader -- serve` and open <http://localhost:8710>.

[Running from source](#running-from-source) has the details, and each system has a section of its own.

## What you are building

One Rust binary carries the whole service:

```text
Rust server
├── Axum REST / SSE / MCP
├── Embedded Vue web app
├── SQLite persistence and a prioritized scheduler
├── HTTP / Usenet / torrent / FTP / SFTP / WebDAV and plugin-transfer runners
├── Media / gallery / stream runners
├── LinkGrabber, subscriptions, feeds and hotfolders
├── Bandwidth, power, capacity and notification services
├── Automation and compatibility adapters
├── Post-processing pipeline
├── Wasmtime plugin host
└── Encrypted secret vault
```

The desktop capture agent `rdownloader-capture` is a second, small binary; plugins are signed
WebAssembly components built separately (see *Plugin components* below).

## Prerequisites

| Tool | Version | Notes |
| --- | --- | --- |
| Rust | 1.100.1 (pinned), Edition 2024 | `rustup` installs this version, its components and targets on the first `cargo` call, as `rust-toolchain.toml` says |
| Node / pnpm | 26.15.1 or later / 12 | Only for the web interface. `corepack enable` provides exactly the pnpm version that `web/package.json` pins |
| C toolchain | depends on the system | See the sections for each system below |
| cargo-nextest | 0.9.146 | Runs the tests: `cargo install cargo-nextest --version 0.9.146 --locked` |
| sqlx-cli | 0.9.0 | Checks the stored database queries: `cargo install sqlx-cli --version 0.9.0 --locked --no-default-features --features sqlite-unbundled` |
| wasm-tools | exactly 1.261.0 | Makes the plugin components: `cargo install wasm-tools --version 1.261.0 --locked` |
| cargo-xwin | 0.23.1 | Builds for Windows on Linux, and `scripts/check.sh --windows`: `cargo install cargo-xwin --version 0.23.1 --locked` |
| shellcheck | 0.12.0 | Checks the scripts: `uv tool install shellcheck-py==0.12.0.1`, or your distribution's package |
| actionlint | 1.7.12 | Checks the workflows: put the [release](https://github.com/rhysd/actionlint/releases) binary on your `PATH` |

You need only Rust, Node with pnpm and a C toolchain to build and run rDownloader. The other tools are for the
plugin components, the cross-build and the checks.

Each version is set in one place:

- Rust: `channel` in `rust-toolchain.toml`. The file also names the targets `wasm32-unknown-unknown` for the
  plugins and `x86_64-pc-windows-msvc`.
- Node: `engines.node` in `web/package.json`
- wasm-tools: `WASM_TOOLS_VERSION` in `scripts/lib/plugin-stamp.sh`
- the others: `scripts/lib/tool-versions.sh`

`scripts/tool-versions.sh --check` makes sure that the workflows, the SDK's CI template and the Dockerfile use the
same versions. The checks run it.

**Build the web interface before the first `cargo build`.** The program takes it from `web/dist` while it is
compiled. Without it the build fails.

Release builds use `--locked`, so they use exactly the versions in `Cargo.lock`. The result is in
`target/release/`, or in `target/<TARGET>/release/` if you pass `--target`.

**A faster build for test packages** is the profile `release-test`. Its programs are slightly larger and slower.
Use `scripts/package-linux.sh --profile release-test` or `scripts/package-windows.sh --profile release-test`, or
set `RD_PACKAGE_PROFILE=release-test` for both. The result is in `target/release-test/`. `VERSION.txt` in a package
names the profile. A release is always built with `release`.

## Running from source

```bash
pnpm --dir web install --frozen-lockfile
pnpm --dir web run build
cargo run -p rdownloader -- serve \
  --database data/rdownloader.sqlite3 \
  --downloads downloads \
  --listen 127.0.0.1:8710
```

Open `http://localhost:8710`. On the first visit you set the administrator password. See [First run](first-run).
Under WSL2 on Windows 11 the same address works in the Windows browser.

`serve` has these switches for plugins:

> **`--plugin-development-mode` and `--plugin-allow-local-targets` lower the protection.** Use them only for local
> development.

| Switch | Environment variable | What it does |
| --- | --- | --- |
| `--trusted-plugin-key KEY_ID=BASE64_PUBLIC_KEY` | – | Trusts one more release key. You can repeat it |
| `--plugin-development-mode` | `RDOWNLOADER_PLUGIN_DEVELOPMENT_MODE` | Accepts unsigned packages |
| `--plugin-allow-local-targets` | `RDOWNLOADER_PLUGIN_ALLOW_LOCAL_TARGETS` | Lets transfer plugins connect to this computer and to private networks |
| `--install-all-bundled-plugins` | `RDOWNLOADER_INSTALL_ALL_BUNDLED_PLUGINS` | Installs every bundled plugin, not only the chosen ones |

The variables take `true` or `false`, `1` or `0`, `yes` or `no`, `on` or `off`. Any other value stops the start.

At every start rDownloader checks the signatures of the installed plugins again. See
[Installing and trust](installing-and-trust).

## Linux

You need a C compiler and linker, for example `build-essential` on Debian and Ubuntu. No other system libraries are
needed.

```bash
pnpm --dir web install --frozen-lockfile && pnpm --dir web run build
cargo build --locked --release -p rdownloader -p rd-capture
./target/release/rdownloader --version
```

The program runs only on systems whose glibc is at least as new as the one you built it on. The official release is
built on Ubuntu 24.04 with glibc 2.39.

## macOS

You need the Xcode Command Line Tools: `xcode-select --install`. Then build for your own Mac:

```bash
pnpm --dir web install --frozen-lockfile && pnpm --dir web run build
cargo build --locked --release -p rdownloader -p rd-capture
```

To build for the other kind of Mac, run `rustup target add <TARGET>` and then
`cargo build --locked --release --target <TARGET> -p rdownloader -p rd-capture`. The target is
`x86_64-apple-darwin` for Intel and `aarch64-apple-darwin` for Apple Silicon.

## Windows

You need:

- the Visual Studio Build Tools with the workload *Desktop development with C++*. It brings the compiler and the
  Windows SDK. Its resource compiler `rc.exe` must be on the `PATH`.
- Rust through `rustup`, with the toolchain `stable-x86_64-pc-windows-msvc`

```powershell
pnpm --dir web install --frozen-lockfile
pnpm --dir web run build
cargo build --locked --release --target x86_64-pc-windows-msvc -p rdownloader -p rd-capture
& target/x86_64-pc-windows-msvc/release/rdownloader.exe --version
& target/x86_64-pc-windows-msvc/release/rdownloader-capture.exe --version
```

The finished programs need no Visual C++ redistributable.

### Cross-building for Windows from Linux or WSL2

You need `cargo-xwin`, LLVM/Clang, LLD, NASM, CMake and Ninja. On its first run, `cargo-xwin` downloads the parts of
the Windows SDK that it needs.

```bash
sudo apt-get install -y clang cmake lld llvm nasm ninja-build
cargo install cargo-xwin --version 0.23.1 --locked
rustup target add x86_64-pc-windows-msvc
pnpm --dir web install --frozen-lockfile && pnpm --dir web run build
cargo xwin build --locked --release --target x86_64-pc-windows-msvc \
  -p rdownloader -p rd-capture
```

`scripts/package-windows.sh` puts the programs into the folder `artifacts/windows/`. Under WSL2 you reach it from
Windows through `\\wsl.localhost\<Distro>\`, followed by the path of your checkout.

## The container image

> **Build the plugins first.** Both ways take them from `dist/plugins`, and only `scripts/build-plugins.sh` fills that
> folder. Otherwise the image has no plugins. `scripts/docker.sh` warns about this, and the service logs
> `no bundled plugin packages found`.

```bash
scripts/build-plugins.sh
scripts/docker.sh build
```

`docker/Dockerfile` has two targets. Both are based on `debian:trixie-slim` with glibc 2.41:

| Target | Where the program comes from | Used by |
| --- | --- | --- |
| `runtime` (default) | Compiled in the image | `scripts/docker.sh build` |
| `prebuilt` | Copied from `dist/docker/linux-<arch>/rdownloader` | CI, the release, a `docker build` of your own |

The image also has the external tools: ffmpeg, yt-dlp, streamlink, gallery-dl, apprise, 7-Zip with its RAR codec and
par2. The capture agent is not in it.

For the target `prebuilt`, first put a Linux program into the folder, built with glibc 2.41 or older. If it is missing,
too new or for the wrong processor, the build of the image fails:

```bash
scripts/build-plugins.sh
mkdir -p dist/docker/linux-amd64
cp target/release/rdownloader dist/docker/linux-amd64/
docker build --file docker/Dockerfile --target prebuilt --tag rdownloader:local .
scripts/docker-smoke.sh rdownloader:local
```

For a multi-arch image, put the arm64 binary into `dist/docker/linux-arm64/` as well:

```bash
docker buildx build --file docker/Dockerfile --target prebuilt \
  --platform linux/amd64,linux/arm64 --tag rdownloader:local .
```

Running the image is described in [Docker and NAS](docker-and-nas).

## Plugin components

The plugins are WebAssembly components **without WASI**, the usual interface to the system. `cargo build` makes the core
module, and [`wasm-tools`](https://github.com/bytecodealliance/wasm-tools) `component new` turns it into the component.
`scripts/build-plugins.sh` does both. To build one plugin:

```bash
cargo install wasm-tools --version 1.261.0 --locked
scripts/build-plugins.sh --components-only ddownload
```

The result is `target/wasm32-unknown-unknown/release/rd_plugin_<name>.wasm`. A plugin may import only
`rdownloader:plugin` and no `wasi:` interface. The build checks this for every component with
`scripts/check-plugin-imports.sh`.

| Command | What it builds |
| --- | --- |
| `scripts/build-plugins.sh --components-only` | Every bundled component that is missing or out of date, unsigned. The tests need them |
| `scripts/build-plugins.sh --development` | Unsigned packages in `dist/dev-plugins`, for a service with `--plugin-development-mode` |
| `scripts/build-plugins.sh` | Signed packages. Needs the project's release key |

To package, check and sign plugins you do not need the service. The small program `rd-pack` has the same commands,
`plugin package|verify|conformance|new|index`, and needs no web build:
`cargo build --profile release-test -p rd-pack`.

To write a plugin of your own, start with [Developing a plugin](developing-a-plugin).

## Checks

`scripts/check.sh` runs the checks that your change needs and says what it skipped. `scripts/check.sh --full` runs
everything. The single commands:

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo nextest run --workspace
SQLX_OFFLINE=true cargo sqlx prepare --check --workspace
pnpm --dir web run typecheck          # incremental; typecheck:full is the CI one, oxlint included
pnpm --dir web run lint               # oxlint alone
pnpm --dir web run test
pnpm --dir web run build              # does not type-check; see typecheck:full
scripts/build-extension.sh
```

**oxlint** checks the web interface in `web/src` as the last step of `typecheck:full`. Any finding makes the checks and
CI fail. The rules are in `web/.oxlintrc.json`. Switch a rule off there only with a reason. For a single exception, write
`oxlint-disable-next-line <rule> -- <reason>` as a comment on the line before. The browser extension is not checked.

What they need:

- `cargo sqlx` and `cargo nextest`: the tools under [Prerequisites](#prerequisites)
- `scripts/build-extension.sh`: `zip` and `unzip`
- `cargo nextest run --workspace`: the plugin components. Build them first with
  `scripts/build-plugins.sh --components-only`. `scripts/build-plugins.sh --list-missing` names the missing ones, and a
  test without its component fails and names the command.

If you cannot build the components, `cargo nextest run -P no-components --workspace` skips those tests. They count as *skipped*, not as passed.

`cargo deny check` checks the dependencies against `deny.toml`.

Legal test files for manual download checks are listed in
[`testfile/README.md`](https://github.com/degoya/rDownloader/blob/main/testfile/README.md).
How a pull request reaches the project is in
[`CONTRIBUTING.md`](https://github.com/degoya/rDownloader/blob/main/CONTRIBUTING.md).

## How the release artefacts are built

A tag `v*.*.*` starts `.github/workflows/release.yml`. It publishes:

- **The programs** for Linux and macOS on x86-64 and aarch64, and for Windows on x86-64. The archives also have the
  launchers, `LICENSE` and `README.md`, and on macOS the helper app for NZB files.
- **`SHA256SUMS`**, signed with Sigstore, and a list of all parts as an SPDX SBOM.
- **`rdownloader-plugin-index.json`**, the index of the plugins.
- **The signed plugin packages**, as a second release `plugins-vX.Y.Z` with a signed `SHA256SUMS` of its own. It is
  never marked as the latest release.
- **The container image** `ghcr.io/degoya/rdownloader`, made from the two Linux programs. Its tag is `v<version>`, and
  for the newest version also `latest`. It has provenance and an SBOM and is signed with `cosign`.

## Related pages

- [Installation](installation) — release archives, the container, autostart
- [Developing a plugin](developing-a-plugin)
- [Troubleshooting](troubleshooting)
