# BlissOS 17 (Android 14) GApps build runbook

Last updated: 2026-12-06

## 1. Requirements

This runbook builds a BlissOS 17 (Android 14, branch `universe-x86`) ISO with MindTheGapps and ARM app support, on a clean Ubuntu 24.04 build VM. Every source fix found during the first build is included, so a fresh build should go straight through.

This runbook is the `README.md` of a git repo that also holds the fixes as patches, in `patches/`, one file per Android repo. The file name is the repo path with `/` turned into `__`. On the build VM the repo lives in `~/blissos-gapps-build`.

| Resource | Minimum | Why |
| --- | --- | --- |
| Disk | **400 GB+ free** (460 GB worked) | Source about 170 GB, `out/` about 200 GB, ccache, the ISO. A full disk fails mid-build with "no space left on device". |
| RAM | 24 GB, 30 GB+ in a VM | Java, R8 and LTO links. Fewer jobs (`-j`) if short. |
| CPU | Any x86_64, more cores = faster | First build took 10+ hours on 8 jobs with an HDD. |
| OS | Ubuntu 24.04 LTS, clean install | Package names below are for 24.04. |

Proxmox settings for the **build** VM: CPU type `host`, disk on `VirtIO SCSI single` with IO thread on, cache `Write back`, raw format rather than qcow2. On an HDD, give the VM as much RAM as the host can spare, since the page cache saves a lot of disk seeks.

## 2. One-time host setup

Run once on a fresh Ubuntu 24.04. The package list is the BlissOS README's, corrected for 24.04, plus four the README misses: `libncurses-dev`, `pkg-config` and `p7zip-full` (without them the build fails late) and `tmux`.

```bash
sudo apt update
sudo apt install -y git gnupg flex bison gperf build-essential zip curl zlib1g-dev \
  gcc-multilib g++-multilib libc6-dev-i386 x11proto-core-dev libx11-dev lib32z1-dev \
  ccache libgl1-mesa-dev libxml2-utils xsltproc unzip squashfs-tools python3-mako \
  libssl-dev ninja-build lunzip syslinux syslinux-utils gettext genisoimage bc \
  xorriso xmlstarlet meson glslang-tools git-lfs libelf-dev aapt zstd rdfind nasm \
  python-is-python3 repo libncurses-dev pkg-config p7zip-full tmux

# Rust toolchain via rustup (not the distro packages)
sudo apt remove -y rustc bindgen cargo
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
source "$HOME/.cargo/env"
cargo install cargo-ndk
rustup target add x86_64-linux-android i686-linux-android
cargo install --locked --version 0.69.1 bindgen-cli
cargo install cbindgen

# Git identity + LFS (repo refuses to run without them)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git lfs install

# Let the build sandbox (nsjail) work on 24.04
echo 'kernel.apparmor_restrict_unprivileged_userns=0' | sudo tee /etc/sysctl.d/60-aosp.conf

# ccache, capped so it can't fill the disk
echo 'export USE_CCACHE=1' >> ~/.bashrc
echo 'export CCACHE_EXEC=/usr/bin/ccache' >> ~/.bashrc
ccache -M 20G

# Keep tmux alive when you log out
sudo loginctl enable-linger $USER
sudo sysctl --system
```

Clone this repo, which brings the patches for section 4:

```bash
git clone https://github.com/kameleon995/blissOS-17-patches.git ~/blissos-gapps-build
```

## 3. Sync the source (in tmux)

Start or reattach a named tmux session first, so a dropped connection doesn't kill the sync.

```bash
tmux new -s bliss          # later: tmux attach -t bliss  |  detach: Ctrl-b d
mkdir -p ~/bliss && cd ~/bliss

repo init -u https://github.com/BlissOS/platform_manifest.git -b universe-x86 --git-lfs

# MindTheGapps isn't in the BlissOS manifest: add it as a local manifest
mkdir -p .repo/local_manifests
cat > .repo/local_manifests/gapps.xml << 'EOF'
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <remote name="mtg" fetch="https://gitlab.com/MindTheGapps/" />
  <project path="vendor/gapps" name="vendor_gapps" remote="mtg" revision="upsilon" clone-depth="1" />
</manifest>
EOF

repo sync -c --force-sync --no-tags --no-clone-bundle -j$(nproc --all) --optimized-fetch --prune

# ARM app translation (Android 14 uses Google's ndk_translation)
git clone https://github.com/supremegamers/vendor_google_proprietary_ndk_translation-prebuilt \
  vendor/google/proprietary/ndk_translation-prebuilt
```

Check: `ls vendor/gapps/x86_64/x86_64-vendor.mk` must exist. `upsilon` is MindTheGapps' Android 14 branch.

## 4. Source fixes (redo after every repo sync)

The `universe-x86` branch doesn't build as-is. Apply these seven fixes after each `repo sync`, because a sync resets them. Run all commands from `~/bliss`.

Fixes 2, 3, 4, 6 and 7 are already in the repo's `patches/` folder. After a sync, the reapply block at the end of this section applies them in seconds. The steps below explain each fix and how to redo it by hand if a patch stops applying.

1. **alsa-utils is newer than alsa-lib.** Roll it back to just before it started calling `snd_lib_log_set_handler`:

   ```bash
   cd external/alsa-utils
   git checkout $(git log --format=%H -1 -S snd_lib_log_set_handler -- alsactl/)~1
   cd ~/bliss
   ```
2. **Light HAL misses `libc++fs`** (undefined `std::__fs::filesystem` symbols). In `hardware/liblights/Android.bp`, inside the `cc_binary` named `android.hardware.light-service.x86`, add `static_libs: ["libc++fs"],` (or add `"libc++fs",` to its existing `static_libs` list):

   ```bash
   grep -n "android.hardware.light-service.x86" -A 25 hardware/liblights/Android.bp
   nano hardware/liblights/Android.bp
   ```
3. **Gboard swipe library fails the ELF check** (`__srefill` unresolved). Allow undefined symbols for that one prebuilt:

   ```bash
   sed -i '/name: "libjni_latinimegoogle",/a\    allow_undefined_symbols: true,' vendor/gapps/x86_64/Android.bp
   grep -n -A3 'name: "libjni_latinimegoogle"' vendor/gapps/x86_64/Android.bp   # check it landed once
   ```
4. **System image is too small for GApps + firmware** (needs about 4.8 GB, limit 5 GB). Raise it to 6 GiB:

   ```bash
   grep -rln "BOARD_SYSTEMIMAGE_PARTITION_SIZE := 5000000000" device/ vendor/bliss/ \
     | xargs -r sed -i 's/BOARD_SYSTEMIMAGE_PARTITION_SIZE := 5000000000/BOARD_SYSTEMIMAGE_PARTITION_SIZE := 6442450944/'
   grep -rn "BOARD_SYSTEMIMAGE_PARTITION_SIZE" device/ vendor/bliss/   # should show 6442450944
   ```
5. **Installer boot files (GRUB, EFI)** are downloaded, not in git. Fetch them now so they can't silently go missing (needs `p7zip-full`):

   ```bash
   (cd bootable/aaropa && ./download.sh)
   ls bootable/aaropa/iso/boot/grub/grub.cfg   # must exist
   ```
6. **Two thermal HAL APEXes break the VINTF manifest.** The build succeeds, but the installed system reboots itself about 9 s after Android starts. The serial log shows `HAL "android.hardware.thermal" has a conflict` and `NULL VINTF MANIFEST`. Disable the generic thermal APEX and keep the Intel one. In `device/generic/common/treble.mk`, delete the plain `com.android.hardware.thermal` line from `PRODUCT_PACKAGES` (keep `com.android.hardware.thermal.intel`). If it was the last item in the list, also remove the trailing `\` from the line above:

   ```bash
   grep -n "com.android.hardware.thermal" device/generic/common/treble.mk   # find the line
   sed -n '100,108p' device/generic/common/treble.mk                          # check its neighbours
   nano device/generic/common/treble.mk
   ```

   After the build, check the old APEX is gone. Removing a package doesn't always delete its installed file:

   ```bash
   ls out/target/product/x86_64/system/vendor/apex/ | grep thermal   # only the .intel one should remain
   rm -f out/target/product/x86_64/system/vendor/apex/com.android.hardware.thermal.apex
   ```

   Confirmed: with the generic APEX removed, BlissOS boots into Android. The serial log no longer contains `NULL VINTF MANIFEST`.
7. **KernelSU can't hand `ksud` its driver handle, so there is no root.** The KernelSU manager shows "Working" but also "Failed to grant root!", and `su` never works. Cause: kernel 6.6.y dispatches syscalls through `x64_sys_call()`, which calls `__se_sys_reboot` directly. KernelSU's kprobe on `__x64_sys_reboot` registers but never fires, so `ksud` can't get its driver handle. The patch adds a probe on `__se_sys_reboot`. It is `patches/kernel__x86__common__KernelSU.patch` in this repo, made against KernelSU `2c1d8158`. KernelSU is a git submodule of `kernel/x86/common`, and `repo` lists it as its own project:

   ```bash
   git -C kernel/x86/common/KernelSU apply --3way ~/blissos-gapps-build/patches/kernel__x86__common__KernelSU.patch
   ```

   If a kernel was already built in this `out/`, force a rebuild. The build only remakes the kernel when its `.config` changes, never for source edits (`device/generic/common/build/tasks/kernel.mk`), so without this the ISO quietly keeps the old kernel. Deleting the image (and the `arch/x86_64` link to it, which is what the build actually checks) makes the next `make iso_img` rebuild it incrementally, and the firmware folder has to go too, because the kernel step can't copy firmware twice:

   ```bash
   rm -f out/target/product/x86_64/obj/kernel/arch/x86*/boot/bzImage
   rm -rf out/target/product/x86_64/system/vendor/firmware
   ```

   After the build, check the fix is in the kernel (expect `1`), and after the first boot that the probe registered:

   ```bash
   strings out/target/product/x86_64/obj/kernel/vmlinux | grep -c 'registered successfully (__se_sys_reboot)'
   adb shell "dmesg | grep __se_sys_reboot"
   ```

   Use KernelSU manager v3.1.0 (32302), the release closest to this KernelSU commit. v3.2.0 and newer report the kernel as too old. In the manager's Superuser list, turn on **Shell** so `adb shell su` works.

   Confirmed on a booted VM: the manager shows "Working", `su -c id` returns `uid=0`, and `su -c 'nohup … &'` scripts keep running after adb disconnects.

   **Boot scripts (`/data/adb/service.d`, `post-fs-data.d`) and modules also need `syscall_hardening=off` on the kernel command line.** `ksud` runs them from lines KernelSU adds to `init.rc` as init reads it, using kprobes on `__x64_sys_read` and `__x64_sys_newfstat`. `x64_sys_call()` bypasses both (it calls `ksys_read` and `__se_sys_newfstat`), so the lines are never added and the scripts never run, although `su` works. `syscall_hardening=off` makes the kernel dispatch through the syscall table, which calls every `__x64_sys_*` function, so all of KernelSU's hooks fire. It turns off a Spectre-BHI hardening. To set it, tick **Disable x86 syscall hardening** in the installer, or, for one boot, press `e` on the GRUB entry and add it to the end of the `linux` line.

   On an installed system you can add it without reinstalling. Every GRUB entry takes its options from `CMDLINE` in `/boot/grub/android.cfg` (Android rewrites that file at boot but only changes the slot, so the edit stays):

   ```bash
   cat > addopt.sh <<'EOF'
   f=/boot/grub/android.cfg
   cp -p "$f" "$f.bak"
   grep -q syscall_hardening=off "$f" || sed -i "s/^\(CMDLINE='.*\) '\$/\1 syscall_hardening=off '/" "$f"
   sync; cat "$f"
   EOF
   adb push addopt.sh /data/local/tmp/ && adb shell "su -c 'sh /data/local/tmp/addopt.sh'" && adb reboot
   ```

   The `CMDLINE=` line should end with `syscall_hardening=off '`. A reinstall writes a fresh `android.cfg`, so tick the installer option then. After boot, check:

   ```bash
   adb shell "su -c 'cat /proc/cmdline'" | grep -c syscall_hardening=off   # expect 1
   adb shell "su -c 'dmesg | grep -F \"read init.rc\"'"                    # expect one line
   ```

   Confirmed on a booted VM: with it, `dmesg` shows `post-fs-data triggered` and `boot_complete triggered`, and a test script in `service.d` ran as root. `service.d` runs before boot finishes (`sys.boot_completed` is still empty), so a script that needs a booted system should wait for that property first.

### Save the fixes as patches, and reapply after a sync

Fixes 2, 3, 4, 6 and 7 are file edits, so you can save them as patches once and reapply them in seconds. Fix 1 is a `git checkout` and fix 5 a download, so after a sync you simply run those two commands again.

**Save, once, after a working build.** This writes one patch per changed repo into the repo's `patches/`. The file name is the repo path with `/` turned into `__`:

```bash
cd ~/bliss
mkdir -p ~/blissos-gapps-build/patches
repo forall -c 'git diff --quiet --ignore-submodules=dirty || git diff --ignore-submodules=dirty > ~/blissos-gapps-build/patches/$(echo "$REPO_PATH" | sed "s|/|__|g").patch'
ls ~/blissos-gapps-build/patches   # expect 4: hardware__liblights, vendor__gapps, device__generic__common (image size + thermal), kernel__x86__common__KernelSU (fix 7)
```

Review the changes with `git -C ~/blissos-gapps-build diff`, then commit and push, so the patches are safe off the build VM.

**Every time you sync:**

```bash
cd ~/bliss
# 1. Discard local edits, or repo sync refuses to update those repos (they're saved in the patches)
repo forall -c 'git reset --hard -q'

# 2. Sync
repo sync -c --force-sync --no-tags --no-clone-bundle -j$(nproc --all) --optimized-fetch --prune

# 3. Reapply fixes 2, 3, 4, 6, 7
for p in ~/blissos-gapps-build/patches/*.patch; do
  d=$(basename "$p" .patch | sed 's|__|/|g')
  git -C "$d" apply --3way "$p" && echo "OK   $d" || echo "FAIL $d"
done

# 4. Redo fix 1 (alsa-utils) and fix 5 (installer boot files)
(cd external/alsa-utils && git checkout $(git log --format=%H -1 -S snd_lib_log_set_handler -- alsactl/)~1)
(cd bootable/aaropa && ./download.sh)

# 5. Force a kernel rebuild: the sync and fix 7 change kernel sources, which the build doesn't notice
rm -f out/target/product/x86_64/obj/kernel/arch/x86*/boot/bzImage
rm -rf out/target/product/x86_64/system/vendor/firmware
```

A `FAIL` means upstream changed the lines that patch touches. Either upstream fixed the problem itself (check whether the build still needs that fix), or the patch needs redoing by hand from section 4. Then save fresh patches with the first command block.

The ndk_translation repo cloned with `git clone` in section 3 isn't managed by `repo`, so syncs leave it alone. Update it with `git -C vendor/google/proprietary/ndk_translation-prebuilt pull` if you want.

## 5. Build (in tmux)

Every new shell needs the same environment. Changing any of these variables makes Soong rebuild its build graph and recompile far more, so keep them identical between runs.

```bash
tmux attach -t bliss || tmux new -s bliss
cd ~/bliss
. build/envsetup.sh
export BLISS_BUILD_VARIANT=gapps
export ANDROID_USE_NDK_TRANSLATION=true
lunch bliss_x86_64-ap2a-userdebug
make iso_img -j$(nproc)
```

The output is `out/target/product/x86_64/Bliss-*.iso`, with a `.sha256` beside it.

**Resuming after a failure, a crash or a lost tmux session:** the build is incremental, so just set up the environment and run `make` again. Before you do:

- Make sure no old build is still running: `pgrep -af "soong_ui|ninja"`. If it is, `pkill -f soong_ui; pkill -f ninja`. Two builds in one `out/` corrupt each other.
- If the kernel step already ran once, delete the firmware folder first, because `copy-firmware.sh` can't run twice into the same folder: `rm -rf out/target/product/x86_64/system/vendor/firmware`
- If the ISO step failed, delete the half-made folder: `rm -rf out/target/product/x86_64/iso`

"ninja may be stuck" messages are only a warning: nothing has printed for 5 minutes. Kernel LTO links take a long time on an HDD.

## 6. Troubleshooting

Every error hit during the first build, and its fix. To find the real error behind a `FAILED:` line, run `zcat out/verbose.log.gz | grep -n -A20 "^FAILED:"` and ignore matches that are only command text.

| Error message | Cause | Fix |
| --- | --- | --- |
| `vendor/gapps/x86_64/x86_64-vendor.mk does not exist` / `Don't have a product spec` | MindTheGapps not synced | Local manifest, section 3 |
| `configure: error: ... ncursesw include-path ... not found` | Missing ncurses headers | `sudo apt install libncurses-dev pkg-config` |
| `call to undeclared function 'snd_lib_log_set_handler'` | alsa-utils/alsa-lib mismatch | Fix 1, section 4 |
| `ld.lld: undefined symbol: ...__fs10filesystem...` (light-service.x86) | `libc++fs` not linked | Fix 2, section 4 |
| `libjni_latinimegoogle.so: Unresolved symbol: __srefill` | Strict prebuilt ELF check | Fix 3, section 4 |
| `no space left on device` | Disk full | Grow the disk to 400 GB+, `ccache -M 20G` |
| `Could not allocate block ... Out of space? ... max image size 5000000000` | system.img limit too small | Fix 4, section 4 |
| `sed: .../iso/boot/grub/grub.cfg: No such file` | `download.sh` couldn't run `7z` | `sudo apt install p7zip-full`, fix 5 |
| `ln: ... File exists`, `Too many levels of symbolic links`, `Broken symlinks found` | Firmware copied twice | `rm -rf out/target/product/x86_64/system/vendor/firmware`, rerun |
| Installed system reboots about 9 s after `exit` at the debug shell; serial log: `thermal ... has a conflict`, `NULL VINTF MANIFEST` | Two thermal HAL APEXes | Fix 6, section 4 |
| `Build sandboxing disabled due to nsjail error` | Ubuntu 24.04 userns restriction (warning only) | sysctl line in section 2 |
| `ninja may be stuck` | Long kernel link, no output (warning only) | Wait |

## 7. Running the ISO on Proxmox

Settings for the **BlissOS** VM, on a Xeon E5-2667 v2 host. That's Ivy Bridge: it runs x86-64-v2 builds but has no AVX2.

| Setting | Value |
| --- | --- |
| CPU type | `host` (`kvm64` hides SSE4.2/POPCNT and the build won't boot) |
| Machine / BIOS | q35, OVMF (UEFI), EFI disk with "Pre-Enroll keys" **unchecked** |
| Disk | SATA (most compatible with the installer) |
| Display | VirGL GPU. First run `apt install libgl1 libegl1` on the Proxmox host. |

The E5-2667 v2 has no integrated GPU. Without a GPU in the host, VirGL renders on the host CPU through llvmpipe: usable for the UI, slow for 3D. If the screen is black or the colours are wrong over noVNC, run a VNC server inside Android, such as droidVNC-NG.
