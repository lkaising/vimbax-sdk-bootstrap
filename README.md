# vimbax-sdk-bootstrap

A bash tool that registers (and unregisters) the Allied Vision Vimba X SDK's GenTL transport-layer path system-wide, replacing the vendor's `Install_GenTL_Path.sh` / `Uninstall_GenTL_Path.sh` with something idempotent and inspectable.

The entire system footprint is two root-owned files, functionally identical to what the vendor scripts write — same filenames, so the vendor uninstaller still works:

- `/etc/profile.d/VimbaX_GenTL_Path_64bit.sh` — exports `GENICAM_GENTL64_PATH` pointing at the SDK's `cti/` directory, which is how all Vimba tools and APIs (VmbC, VmbCPP, VmbPy) find the transport layers.
- `/etc/udev/rules.d/99-AVTUSBTL.rules` — USB permissions for Allied Vision cameras (vendor ID `1ab2`).

## Quick start

```bash
cd ~/workspace/tools/vimbax-sdk-bootstrap
./bootstrap-vimbax-sdk status                 # what is registered right now?
./bootstrap-vimbax-sdk install --dry-run      # preview: exact file contents, no sudo
./bootstrap-vimbax-sdk install                # asks for confirmation, then sudo
./bootstrap-vimbax-sdk verify                 # smoke-test via the camera simulator
```

The SDK location defaults to `~/workspace/upstream/vimbax-sdk`; override with `--sdk-dir PATH` or the `VIMBAX_SDK_DIR` environment variable (the flag wins).

## Commands

**`install`** (the default) validates the SDK, shows exactly what it will write, confirms, then writes the two files with sudo. It refuses up front if the SDK binaries' ELF architecture does not match the host, catching e.g. an ARM64 download on an x86_64 machine before it fails later with confusing loader errors. If already registered it says so and exits 0; replacing a *different* (or unparsable) existing registration always requires interactive confirmation, even with `--yes`.

**`uninstall`** removes exactly the two files above, nothing else. It warns that the udev rule goes too (the vendor script deletes it silently) — USB cameras lose their permissions until you reinstall.

**`status`** reports what is registered, whether your live `GENICAM_GENTL64_PATH` matches it, and whether the SDK directory looks sane.

**`verify`** runs `ListCameras_VmbC` against the registered path and passes if at least one transport layer and one camera are found; the SDK's Camera Simulator provides cameras with no hardware attached, so this works anywhere.

`status`, `--help`, and anything with `--dry-run` are strictly read-only: no sudo, nothing created, nothing removed. Beyond the two `/etc` files (plus an optional `~/.local/bin` symlink to itself, never overwriting anything), the tool writes nothing — it never edits shell startup files, never modifies the SDK directory, never downloads or installs anything.

## Log out/in vs. current shell

`profile.d` scripts are read at login, so after `install` (or `uninstall`) new login sessions pick the change up automatically — no reboot needed, despite what the vendor script says. Already-open shells keep their old `GENICAM_GENTL64_PATH`; either log out and back in, or for the current shell only:

```bash
export GENICAM_GENTL64_PATH=:$HOME/workspace/upstream/vimbax-sdk/cti
```
