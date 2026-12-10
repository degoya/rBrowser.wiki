# Own CEF runtime

rBrowser's Chromium views run on CEF, the Chromium Embedded Framework. The CEF that ships with
rBrowser is the standard distribution: it plays no H.264, AAC or HEVC, so many MP4 videos stay
black. rBrowser ships, hosts and downloads no CEF with these codecs. You can build the very CEF
version rBrowser uses yourself, with the codecs switched on, and tell rBrowser to run on your
build.

Available on Windows x64, macOS and Linux x64 (see [Linux](own-cef-runtime#linux)).

> **Your build, your licences.** H.264, AAC and HEVC are covered by patents and licence pools.
> Whether you may build and use a CEF with them, and for what, is yours to check for your
> country and your use. rBrowser only offers the option to run a build you provide.

## What rBrowser needs

- **Exactly the pinned CEF version.** rBrowser's code is compiled against one CEF build. Settings
  › Engines › Chromium › Own CEF runtime shows the version under the field, for example
  `158.0.7+g8900448+chromium-158.0.8127.108`; About › Engines shows the same. Your build's
  `include/cef_version.h` must name this `CEF_VERSION` exactly. After an rBrowser update with a
  new CEF, build the new version: until then rBrowser runs its bundled CEF and says why.
- **A complete binary distribution.** The folder you pick is the root of a CEF binary
  distribution: `include/cef_version.h`, and on Windows `Release/` and `Resources/` with every
  runtime file (`libcef.dll`, `chrome_elf.dll`, the `*.pak`, `icudtl.dat`,
  `v8_context_snapshot.bin`, `locales/`, …); on macOS `Release/Chromium Embedded
  Framework.framework` with its libraries and resources.
- **On macOS, the architecture of your Mac.** An Apple silicon Mac needs an arm64 build, an Intel
  Mac an x86_64 build (a universal build fits both).

## Build the pinned CEF

CEF is built with its `automate-git.py` script, which checks out Chromium and CEF and builds a
binary distribution. The CEF project's own build instructions ("Master Build Quick Start" and
"Branches and Building" in the CEF documentation) describe the tools; the settings below are what
rBrowser needs.

**Plan for:** about 150 GB of free disk space (the Chromium checkout and one release build),
16 GB of memory or more (32 GB recommended), and several hours for the first build - three to
eight on a current desktop, longer on a laptop. Later builds of the same checkout are faster.

The version: the part before `+chromium` of the pinned version names the CEF release
(`158.0.7`), the part after `+g` its commit (`8900448`). Use the CEF branch of that Chromium
release (the CEF documentation lists the branch of each version) and check out that commit.

### Windows x64

1. Install Visual Studio 2022 with "Desktop development with C++" and the Windows 11 SDK, Python
   3 and Git.
2. In a folder with a short path below your own profile (`%USERPROFILE%\cef`, for example
   `C:\Users\you\cef`), put `automate-git.py` from the CEF repository and set, in the same
   command prompt below. Not `C:\cef`: every local user may create and change folders directly
   under `C:\`, so another account could put a library into your build before rBrowser copies
   it; your profile is yours alone.

   ```bat
   set GN_DEFINES=is_official_build=true proprietary_codecs=true ffmpeg_branding=Chrome
   set GYP_MSVS_VERSION=2022
   set CEF_ARCHIVE_FORMAT=tar.bz2
   ```

3. Build, with the branch and the commit of the pinned version:

   ```bat
   python3 automate-git.py --download-dir=%USERPROFILE%\cef\chromium_git --depot-tools-dir=%USERPROFILE%\cef\depot_tools ^
     --branch=<branch> --checkout=8900448 --x64-build --no-debug-build --minimal-distrib ^
     --force-clean
   ```

4. The distribution lies in `%USERPROFILE%\cef\chromium_git\chromium\src\cef\binary_distrib\`, a folder
   named `cef_binary_158.0.7+g8900448+chromium-158.0.8127.108_windows64_minimal` (also packed as
   an archive beside it). Pick that folder in rBrowser.

### macOS

1. Install Xcode (the version Chromium's branch asks for) and its command line tools, Python 3
   and Git.
2. In a folder without spaces (`~/cef`), put `automate-git.py` and set:

   ```sh
   export GN_DEFINES="is_official_build=true proprietary_codecs=true ffmpeg_branding=Chrome"
   export CEF_ARCHIVE_FORMAT=tar.bz2
   ```

3. Build for your Mac - `--arm64-build` on Apple silicon, `--x64-build` on Intel:

   ```sh
   python3 automate-git.py --download-dir=~/cef/chromium_git --depot-tools-dir=~/cef/depot_tools \
     --branch=<branch> --checkout=8900448 --arm64-build --no-debug-build --minimal-distrib \
     --force-clean
   ```

4. The distribution lies in `~/cef/chromium_git/chromium/src/cef/binary_distrib/`, a folder named
   `cef_binary_158.0.7+g8900448+chromium-158.0.8127.108_macosarm64_minimal` (or `macosx64`). Pick
   that folder in rBrowser.

## Use it

1. Settings › Engines › Chromium › **Own CEF runtime**: Browse to the distribution's folder (the
   one with `include/`). The setting is yours alone: a project's config cannot set it, and an
   AI agent over MCP cannot either.
2. rBrowser checks the folder at once. When something does not fit, the reason stands under the
   field: another CEF version (both versions named), a missing file, on macOS another
   architecture.
3. When the folder fits, rBrowser shows its path and the SHA-256 of its CEF library (`libcef.dll`,
   or the framework's binary on macOS). Compare the hash with your build if you like, then
   choose **Use this runtime**. The confirmation covers every file of the runtime rBrowser will
   copy, by path and SHA-256: when any of them changes later, rBrowser asks again.
4. **Restart now** (or the next start) runs rBrowser on your build. About › Folders names the
   own CEF runtime while it runs, and the diagnostics ZIP's `versions.json` says `cefRuntime`.

At the start rBrowser copies your runtime, together with its own program files that must sit
beside it, into a folder of its own - `%LOCALAPPDATA%\rBrowser\cef-runtime\` on Windows, the
`cef-runtime` folder of rBrowser's local data folder on macOS (in the portable mode under
`data\local\`) - and starts from that copy. It copies exactly the files the pinned CEF has,
never another library that lies in the folder, and on Windows it runs its own `rbrowser.exe`, not
your build's `bootstrap.exe`. The copy is made whole in a staging folder, every file checked
against what you confirmed, and only then takes its place; later starts copy nothing until your
build or rBrowser changes. On macOS the copy is a whole `rBrowser.app` with your framework,
without the quarantine mark a downloaded file carries, signed again ad hoc on this Mac. The
shell, the plugins, Node and the sidecar keep running from rBrowser's installation. Copies of
older builds are removed by themselves once no rBrowser runs from them.

A pinned taskbar or Dock icon of the copy works too: the copy checks that the setting, your
confirmation and the installation are still the same, and otherwise hands over to the
installation, which decides again.

On Windows, `rbrowser.com` (the console program) shows the copy's output, but its exit code is
always 0 for a start that opens the window: the installation's program ends as soon as the copy
runs, so an update can replace it. While a copy runs, an installer sees rBrowser as running and
waits, as for a window of the installation.

## When it does not start

rBrowser then runs its bundled CEF, and a notice names the reason and the version it needs:

- your build is another CEF version - after an rBrowser update, build the new pinned version;
- a file of the runtime is missing, or the folder is no longer there;
- a file of the runtime changed since you confirmed it - confirm again in **Settings › Engines ›
  Chromium/CEF › Own CEF runtime** (the notice's **Setting** button opens it);
- another user can change the folder of your build (macOS, Linux) - build below your home folder;
- the copy has to be renewed while another rBrowser window runs from it - close every window and
  start again;
- `rbrowser-nosandbox.exe` was started: only `rbrowser.exe` runs an own runtime;
- the copy could not be made (disk full) or did not start.

To go back to the bundled CEF, empty the setting and restart.

## Linux

### What rBrowser needs

- **Exactly the pinned CEF version.** rBrowser reads `include/cef_version.h` of your build and
  starts it only when `CEF_VERSION` is exactly the version it was built for. The notice of a
  build that does not fit names the expected version; the About page names it too.
- **A Linux x64 build.** `Release/libcef.so` must be an x86-64 library.
- **Unprivileged user namespaces.** See [The sandbox](own-cef-runtime#the-sandbox).
- **Your confirmation.** Before the first start with your build, rBrowser shows its folder and
  the SHA-256 of its `libcef.so` and asks you to confirm. The confirmation covers every file the
  copy takes, by path and SHA-256: any rebuilt file asks again.
- **A folder only you can write.** The build's folder and every folder above it up to your home
  folder must be yours (or root's) and writable by nobody else; otherwise another user could
  put a library into it. Build below your home folder, never in `/tmp` or a shared folder.

### Building the pinned CEF

The steps follow CEF's own *Automated Build Setup* for Linux. Plan for:

| What | How much |
| --- | --- |
| Disk | about 120 GB free: the Chromium checkout with its history, the build output and the distribution |
| Memory | 16 GB at least, 32 GB or more recommended (linking `libcef.so` is the peak) |
| Time | several hours on a fast 8 to 16 core machine; the first checkout alone can take an hour or more |
| System | Ubuntu 22.04 or 24.04 x64 (what Chromium's `install-build-deps.sh` supports), Python 3, git |

1. Find the version rBrowser expects (the notice, or the About page), for example
   `158.0.7+g8900448+chromium-158.0.8127.108`. The parts you need:
   - the CEF branch, the third number of the Chromium version: `8127`;
   - the CEF commit, after `+g`: `8900448`.
2. Make a working folder and fetch CEF's build script:

   ```bash
   mkdir -p ~/code/cef && cd ~/code/cef
   git clone https://bitbucket.org/chromiumembedded/cef.git automate-src
   cp automate-src/tools/automate/automate-git.py .
   ```

3. Build with the codecs and the exact commit:

   ```bash
   export GN_DEFINES="is_official_build=true use_sysroot=true symbol_level=0 proprietary_codecs=true ffmpeg_branding=Chrome"
   export CEF_ARCHIVE_FORMAT=tar.bz2
   python3 automate-git.py \
     --download-dir="$HOME/code/cef/chromium_git" \
     --depot-tools-dir="$HOME/code/cef/depot_tools" \
     --branch=8127 --checkout=8900448 \
     --x64-build --minimal-distrib --no-debug-build \
     --build-target=cefsimple
   ```

   On the first run Chromium may ask you to install its build dependencies: run
   `chromium_git/chromium/src/build/install-build-deps.sh` and start the command again.
   `--minimal-distrib` keeps `libcef.so` without its debug symbols, which saves gigabytes in the
   copy rBrowser makes of it.
4. The distribution lands in
   `chromium_git/chromium/src/cef/binary_distrib/cef_binary_<version>_linux64_minimal/`
   (also packed as `.tar.bz2` beside it). Check its version:

   ```bash
   grep '#define CEF_VERSION ' chromium_git/chromium/src/cef/binary_distrib/cef_binary_*_linux64_minimal/include/cef_version.h
   ```

5. In rBrowser, set **Own CEF runtime** to that folder (the one holding `include/`, `Release/`
   and `Resources/`), confirm its path and SHA-256, and restart.

An unpacked archive of the same build works too; its folder has the same layout.

### The sandbox

Chromium runs pages in a sandbox. The bundled runtime can use the setuid helper
`chrome-sandbox` that the deb and rpm packages install; your own runtime cannot. rBrowser runs it
from a copy in your own folder (`~/.local/state/rBrowser/cef-runtime/`), where no file can be
root's and setuid, so the only sandbox there is the kernel's **unprivileged user namespaces**.
rBrowser starts your build only when the kernel allows them, and never without the sandbox.

Check the three switches:

```bash
sysctl user.max_user_namespaces                       # must be greater than 0
sysctl kernel.unprivileged_userns_clone               # Debian and derivatives: must be 1 (absent elsewhere)
sysctl kernel.apparmor_restrict_unprivileged_userns   # Ubuntu 23.10 and later: must be 0 (absent elsewhere)
```

When one of them says no, rBrowser starts the bundled runtime, and the notice names the switch.
Ubuntu 23.10 and later restrict the namespaces with AppArmor by default; lifting that is a
system-wide decision about a hardening of your system:

```bash
echo 'kernel.apparmor_restrict_unprivileged_userns = 0' | sudo tee /etc/sysctl.d/60-userns.conf
sudo sysctl --system
```

An AppArmor profile for one program does not help here: it covers a fixed path, and the copy's
path changes with every build.

### The copy

rBrowser starts your build from a copy in `~/.local/state/rBrowser/cef-runtime/<version>-<sha>-<installation>/`
(in portable mode, inside the portable folder): exactly the runtime files of your distribution
that rBrowser expects - never any other library that lies beside them - and rBrowser's own
`rbrowser` and `crash_reporter.cfg`. Everything else - the shell, the plugins, Node, the sidecar
and the MCP bridge - comes from the installation. The copy is made whole in a staging folder,
each file checked against what you confirmed, and only then put in place; after an rBrowser
update the next start makes it again. A copy that another rBrowser window still runs from is
never replaced: that start runs the bundled runtime and asks you to close the other windows.
Copies of older builds are removed by themselves once nothing runs from them; an empty setting
runs the bundled runtime again.
