# Building rBrowser

rBrowser is cross-built in WSL2 with [cargo-xwin](https://github.com/rust-cross/cargo-xwin), so no
Windows toolchain is needed.

## Pinned versions

Every tool is pinned to an exact version, the newest stable one when it was pinned:

| What | Where the pin lives |
| --- | --- |
| Rust toolchain | `rust-toolchain.toml` |
| Node (build and bundled sidecar runtime) | `.nvmrc` |
| Crates | `Cargo.lock`, shared versions in `[workspace.dependencies]` |
| Development tools (cargo-xwin, cargo-deny, cargo-nextest, shellcheck, gitleaks …) | `scripts/lib/tool-versions.sh` |
| CEF / Chromium | the `cef` crate version (CEF build in its metadata) |

`scripts/tool-versions.sh` lists the pins, `--installed` compares them with what is installed and
`--check` fails when a copy of a pin (for example in `AGENTS.md` or `.nvmrc`) disagrees.

## Updating

```bash
scripts/update-deps.sh --dry-run   # what would change
scripts/update-deps.sh             # move every dependency to its newest release, then run the gate
```

Raising the `cef` crate raises Chromium; that is how rBrowser follows Chromium releases.

## Building and checking

```bash
scripts/check.sh --full            # fmt, shellcheck, script tests, secrets, links, deny, clippy, tests, Windows clippy
scripts/package-windows.sh         # artifacts/windows/rbrowser-<version>-windows-x64.zip and SHA256SUMS
scripts/package-windows.sh --msi   # also the per-user MSI (WiX 5, on Windows only)
scripts/run-windows.sh             # copy to %LOCALAPPDATA% and start - never run from \\wsl.localhost
scripts/e2e-windows.sh --package <zip>   # the end-to-end run of K1 to K12 against a package
scripts/package-linux.sh --deb --rpm     # on Linux: the tarball, deb, rpm and SHA256SUMS into artifacts/linux/
scripts/e2e-linux.sh --package <tar.gz>  # on Linux: the same end-to-end run against the tarball
```

The ZIP is reproducible: its members are sorted and dated to the commit's time, so two builds of
one commit write the same SHA-256. The Linux tarball is reproducible the same way - its members
sorted, owned by `0:0`, dated to the commit; the deb and the rpm are nfpm's and not held to that -
and `artifacts/linux/SHA256SUMS` lists what a run wrote. Only the CEF language files `en-US`,
`de`, `es` and `fr` ship.
The MSI is built on Windows only, with WiX 5 pinned exactly (`RB_WIX_VERSION` in
`scripts/lib/tool-versions.sh`; WiX 5 because WiX 6 and later require accepting a maintenance-fee
EULA). `scripts/package-msi.sh <package ZIP or folder> <out.msi>` builds it from a package; the
public CI's Windows runner does that from the ZIP (`scripts/ci-tools.sh wix` installs WiX and its
UI extension), installs the MSI per user, runs `rbrowser.com --version` and uninstalls it again,
and the release publishes it beside the ZIP, listed in `SHA256SUMS`. In WSL,
`scripts/package-msi.sh --sources-only` writes the MSI's WiX sources without building it.

### End-to-end run

`scripts/e2e-windows.sh` checks the acceptance criteria K1 to K12, the scroll sync fixture and the
milestone smokes against a Windows package. It never builds: it unpacks the package (`--package
<zip>`, or an app folder with `--app <dir>`) into `%LOCALAPPDATA%\rbrowser-e2e` in portable mode
and drives it as a client does - MCP through `rbrowser.com mcp`, CDP through the token proxy. The
cases are TypeScript in `tests/e2e/`.

| Option | Effect |
| --- | --- |
| `--only K4,K10` | runs only these criteria (`K1`-`K12`, `SYNC`, `M7`, `M9`-`M12`) |
| `--list` | prints the plan, starts nothing |
| `--report <file>` | the report path; default `artifacts/e2e/report.json`, with `report.md` beside it |
| `--keep` | leaves the last app running for a look |
| `--allow-missing firefox` | skips the criterion of an engine that is not installed, instead of failing it |
| `--native` | runs in Git Bash on Windows, without WSL |

The report holds every criterion's value, threshold, duration and log. Exit code 0: every
criterion passed; 1: one failed; 2: the run could not start.

`scripts/e2e-linux.sh` runs the same cases on Linux against the tarball of
`scripts/package-linux.sh` (`--package <tar.gz>`, or `--app <dir>`), staged in portable mode in
`~/.cache/rbrowser-e2e` (`$XDG_CACHE_HOME` when set). Everything runs on the one machine: K6
watches the project with the app's own inotify watcher, K7 is `rbrowser mcp`. It takes the same
`--only`, `--list`, `--report`, `--keep` and `--allow-missing` (`firefox`, `webkit`), and these
of its own:

| Option | Effect |
| --- | --- |
| `--xvfb` | runs under Xvfb (`xvfb-run`) even with a display; without `DISPLAY` and `WAYLAND_DISPLAY` it does so anyway, and `--keep` is refused there |
| `--setuid-sandbox` | makes the staged `chrome-sandbox` root's and setuid with `sudo` when the user namespaces are not available |
| `--install-webkit` | installs WebKit with the package's sidecar into `$XDG_STATE_HOME/rBrowser/ms-playwright` (else `~/.local/state/...`) first, as **Update engines** does; its system libraries are the machine's (`npx playwright install-deps webkit`) |
| `--dev-plugins` | for a package with unsigned plugins: the run's settings switch `plugins.developmentMode` on |

Chromium's sandbox must be able to start, as the app checks it. Where AppArmor restricts the user
namespaces (Ubuntu 23.10 and later) and the staged helper is not setuid, the run stops before it
starts the app and names the two ways: `--setuid-sandbox`, or lifting the restriction until the
next boot with `sudo sysctl -w kernel.apparmor_restrict_unprivileged_userns=0`.

If C: is mounted read-only in WSL, run the Windows twin on the host instead:

```powershell
powershell -ExecutionPolicy Bypass -File \\wsl.localhost\<distro>\<repo>\scripts\run-windows.ps1
```

## The plugins and the JavaScript parts

The plugin crates are cargo workspaces of their own, but `scripts/build-plugins.sh` and the
plugin tests of `check.sh` build them all in **one target lane**, `target/lanes/plugins`
(`RB_PLUGIN_TARGET_DIR` overrides it), so serde, wit-bindgen and `rb-plugin-api` compile once
instead of once per plugin. The plugins' page scripts, panels and runners are **one npm
workspace**, `plugins/` (`plugins/package.json` lists `plugins/*/web`, `plugins/*/runner` and
`plugins/web-common`): one `package-lock.json`, one `node_modules`, and `npm run build` and
`npm test` there run every member. In every npm folder (`ui/`, `agent/`, `sidecar/`, `plugins/`)
`check.sh` runs `npm ci` when `node_modules/` is missing or older than the lock file.

The Windows package ships `sidecar/node_modules` without source maps, type declarations, `*.md`
and `*.txt` (every licence and notice file stays), and the release profile builds with thin LTO:
fat LTO alone measured no smaller (`rbrowser.dll` 47 MB either way), and `panic = "abort"`, which
would have saved 17 MB, stays off, so a plugin or handler panic is caught instead of ending the
browser.

**Tests and the wall clock.** No test asserts an upper bound on elapsed time ("finished within
200 ms"): such a test fails under load with the logic right. Use a poll with a deadline, the
paused tokio clock or the call order instead; the repo lint `no_wall_clock_upper_bound`
(`cargo nextest run -p rbrowser --test repo_lints`) finds a bound in a test file, and a deliberate
measurement carries `// wall-clock: allow (<reason>)` on the assertion's line or the line above.

## Continuous integration

The development repository runs no CI of its own: `scripts/check.sh --full` on a workstation is
the gate of a branch. The workflows run in the public repository
[github.com/degoya/rBrowser](https://github.com/degoya/rBrowser) on what is exported there: a
`ci/` branch before a release and the release tag. They call the same `scripts/` as a
workstation, so a runner checks nothing differently.

A release's gate is GitHub's: `scripts/public-ci.sh ci/X.Y.Z` exports the release commit, starts
`ci.yml` and `e2e.yml` on it and waits for both; the workstation runs only
`scripts/check.sh --preflight`, the export dry runs and the git steps. When GitHub cannot be the
gate, the local route `--local` of the release procedure runs `scripts/check.sh --full` and
`scripts/package-windows.sh` instead.

| Workflow | When | What it runs |
| --- | --- | --- |
| `ci.yml` | every push and pull request; by hand with `platforms` = `all`, `linux`, `windows` or `macos` | `check.sh --preflight`, `check.sh --rust` on Ubuntu and natively on Windows, `check.sh --windows` and a `release-test` package through cargo-xwin, the plugins unsigned; the Linux tarball, deb and rpm built natively, the deb installed and removed on Ubuntu, the rpm on Fedora; on a `ci/` branch or with `macos` also the macOS test bundles for Apple Silicon and Intel |
| `e2e.yml` | pushes and pull requests that touch the app, its front ends or the tests; started by `scripts/public-ci.sh` on a release candidate | `scripts/e2e-windows.sh --native` on a Windows runner with Firefox, and `scripts/e2e-linux.sh` against the natively built Linux tarball on Ubuntu under Xvfb with Firefox and WebKit's system libraries; the reports and the runners' screenshots as artifacts |
| `release.yml` | a `vX.Y.Z` tag | the signed plugins, `package-windows.sh`, `SHA256SUMS` with a Sigstore signature, the GitHub release from the version's `CHANGELOG.md` section |
| `advisories.yml` | weekly | `scripts/advisories.sh`: `cargo deny check advisories` and `npm audit --omit=dev` in every npm package |

`.github/dependabot.yml` proposes grouped weekly updates for the cargo workspace, the npm
packages (`ui`, `agent`, `sidecar`, the plugins) and the actions: one pull request for what is
compatible, one for major versions. Every proposal still has to pass `scripts/check.sh`; the
tool pins move with `scripts/update-deps.sh`, not through Dependabot.

**Pinning.** Every action is pinned to a full commit SHA with its release as a comment
(`actions/checkout@<sha> # v7.0.1`), never to a tag such as `@v4`. Every workflow starts from
`permissions: {}` and gives each job only what it needs (only the release's `publish` job may
write), has a `concurrency` group and names its runner images. A job sets up Rust, Node and the
cargo tools in one step, the composite action `.github/actions/setup-rust`, so the Node and tool
installers are pinned there once. `scripts/check.sh --preflight`
holds all of this: `scripts/check-actions-pinned.sh` (also over the plugin SDK's workflow),
actionlint at its pin and a script test over permissions, runner images and the Dependabot
directories. A new action is pinned with
`git ls-remote https://github.com/<owner>/<repo> refs/tags/<version>^{}`.

**Flags.** Two repository variables switch on the prepared release steps; unset or anything but
`true` means off:

| Variable | Switches on |
| --- | --- |
| `RB_CODESIGN` | Signing the Windows binaries in a step after the build. The signer `scripts/sign-windows.sh` does not exist yet, so with the flag on the release fails rather than publish an unsigned package as signed *(planned, 0.9)* |
| `RB_SELF_UPDATE` | The signed update manifest as a release asset *(planned, 1.1)* |
