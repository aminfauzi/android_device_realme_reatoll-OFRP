![OFRP](https://i.ibb.co/4WgF7pR/banner-2.png "OFRP")

OrangeFox Recovery Project (OFRP) R12.x for realme 6 Pro (RMX2061/3) and realme 7 Pro (RMX2170)
======================================

Device tree for building OrangeFox Recovery for the realme `reatoll` family
(SM7125), using the **`fox_12.1`** OrangeFox build system. The `fox_12.1`
branch is the one to use for recoveries meant for Android 12 and newer ROMs.

---

## Table of contents

1. [Supported devices](#supported-devices)
2. [Requirements](#requirements)
3. [Build guide](#build-guide)
4. [Flashing and testing](#flashing-and-testing)
5. [Troubleshooting](#troubleshooting)
6. [Tree layout](#tree-layout)
7. [Copyright notice](#copyright-notice)

---

## Supported devices

The build sets `TARGET_DEVICE_ALT="RMX2061,RMX2170,RMX3081"`, so one image
and one flashable zip can target these models:

| Model   | Marketing name          |
| ------- | ----------------------- |
| RMX2061 | realme 6 Pro            |
| RMX2170 | realme 7 Pro            |
| RMX3081 | realme 8 Pro (variant)  |

The recovery reads `/proc/oppoVersion/prjName` at boot to pick the display
properties (`gui-props.sh`). Project IDs handled: `19721`, `206B1`, `20711`.

---

## Requirements

- A 64-bit Linux machine or server (Ubuntu 20.04 / 22.04 recommended), or
  WSL2 with Ubuntu. Use **bash**; do **not** build as root.
- At least **45 GB** free disk space for the `fox_12.1` sources
  (more if you use ccache), and enough RAM (16 GB recommended; add swap if
  you have less).
- A configured build environment. Follow the official guide:
  <https://wiki.orangefox.tech/dev/environment>
- `git`, `repo`, `dos2unix`, `ccache` (optional but recommended).
- An unlocked bootloader on the phone.

---

## Build guide

> Official reference: <https://wiki.orangefox.tech/dev/building>

### 1. Sync the OrangeFox sources (`fox_12.1`)

Use the OrangeFox sync script. Check the
[sync repository](https://gitlab.com/OrangeFox/sync) for the current options.

```bash
cd ~
git clone https://gitlab.com/OrangeFox/sync.git
cd sync
./orangefox_sync.sh --branch 12.1 --path ~/fox_12.1
```

Syncing can take hours depending on your connection. Do not run it as root.

### 2. Clone the device tree

The tree **must** end up in `device/realme/reatoll`: the makefiles hardcode
that path.

```bash
cd ~/fox_12.1
git clone https://github.com/aminfauzi/android_device_realme_reatoll-OFRP \
    -b fox_17.0-new device/realme/reatoll
```

### 3. Check the tree before building

```bash
cd ~/fox_12.1/device/realme/reatoll

# recovery.fstab must use Unix (LF) line endings
file recovery.fstab          # must NOT say "CRLF"
dos2unix recovery.fstab      # fix it if it does
```

If you edit files on Windows, make sure your editor saves with LF endings.

### 4. Build

Use bash, from the root of the source tree:

```bash
cd ~/fox_12.1

# optional: faster rebuilds
export USE_CCACHE=1
export CCACHE_EXEC=/usr/bin/ccache
ccache -M 50G

export ALLOW_MISSING_DEPENDENCIES=true
export FOX_BUILD_DEVICE=reatoll

source build/envsetup.sh
lunch twrp_reatoll-eng
mka adbd recoveryimage 2>&1 | tee build.log
```

The OrangeFox-specific build variables (`FOX_*`, `OF_*`) live in
`vendorsetup.sh`. Do **not** move `FOX_*` variables into any `.mk` file:
they are not processed there.

### 5. Check the build log

`ALLOW_MISSING_DEPENDENCIES=true` lets the build finish even when a module is
missing, which can produce a recovery with a black screen or broken
decryption. Always check:

```bash
grep -i "missing dependenc" build.log
grep -i "error" build.log | head
```

Anything mentioning `vendor.display.config`, `libdisplayconfig.qti`,
`qcom_decrypt` or `libdrm` means a repository is missing from your manifest.

### 6. Get the image

```
out/target/product/reatoll/OrangeFox-unofficial-reatoll.img
```

A flashable zip is generated alongside it when the build produces one.

### Useful build variables

Set these in `vendorsetup.sh` (or export them before building):

| Variable | Purpose |
| -------- | ------- |
| `OF_DEFAULT_KEYMASTER_VERSION=4.0` | Matches the `keymaster@4.0-service-qti` shipped in this tree; helps when boot hangs on the logo (decryption) |
| `FOX_VANILLA_BUILD=1` | Disables Xiaomi/MIUI-specific features (this is not a Xiaomi device) |
| `OF_FORCE_PREBUILT_KERNEL=1` | Add if you get a "NO KERNEL CONFIG" error with the prebuilt kernel |
| `OF_USE_LZMA_COMPRESSION=1` | Only if the kernel supports LZMA; reduces image size |
| `FOX_DRASTIC_SIZE_REDUCTION=1` | Last resort if the image is too big (must come after the other exports) |

If the image is still too big, you can also drop `TW_INCLUDE_PYTHON`,
`TW_INCLUDE_NTFS_3G` and `TW_EXTRA_LANGUAGES` in `BoardConfig.mk`.

---

## Flashing and testing

Always keep a known-working recovery image so you can go back.

1. Reboot to the bootloader:
   ```bash
   adb reboot bootloader
   ```
2. Flash the recovery (or try `fastboot boot <image>` first if your bootloader
   supports it):
   ```bash
   fastboot flash recovery OrangeFox-unofficial-reatoll.img
   ```
3. Reboot straight into the new recovery:
   ```bash
   fastboot reboot recovery
   ```
   (or hold the recovery key combination for your device).
4. Test the following before relying on it:
   - Screen, touch and status bar position/notch
   - Decryption: it should ask for your lock-screen credentials and mount `/data`
   - ADB and MTP
   - Flashing a zip
   - MicroSD card mount (Mount / Storage menu)
   - Settings persistence (stored in `/custom`)

### Collecting logs

```bash
adb pull /tmp/recovery.log
adb pull /tmp/logcat.log
```

---

## Troubleshooting

| Problem | What to try |
| ------- | ----------- |
| `Invalid lunch combo` | Use the lunch string for your build system. On `fox_12.1` it is `twrp_reatoll-eng`. Newer trees need the `product-release-variant` form. |
| Black screen / no touch | Check `build.log` for missing display modules (step 5). |
| Stuck on logo / cannot decrypt | Make sure `OF_DEFAULT_KEYMASTER_VERSION=4.0` is set. Add `TW_INCLUDE_CRYPTO_FBE := true` and `TW_USE_FSCRYPT_POLICY := 1` in `BoardConfig.mk`, rebuild, and compare the `/data` line in `recovery.fstab` with `/vendor/etc/fstab.qcom` of your ROM (an FBEv2 line is included, commented out). |
| `NO KERNEL CONFIG` | `export OF_FORCE_PREBUILT_KERNEL=1` |
| Image too big | See [Useful build variables](#useful-build-variables). |
| Variables from `vendorsetup.sh` ignored | Use bash, run `export FOX_BUILD_DEVICE=reatoll` before `lunch`. |
| MicroSD not mounting | Verify the block names with `adb shell ls /dev/block \| grep mmcblk` and compare with the `/sdcard1` line in `recovery/root/system/etc/twrp.flags`. |

When asking for help, provide: a link to this exact tree, the **full** build
log, every command you ran, and `recovery.log` / `logcat.log` if the recovery
boots but misbehaves.

---

## Tree layout

| Path | Description |
| ---- | ----------- |
| `BoardConfig.mk` | Board and recovery configuration |
| `device.mk`, `twrp_reatoll.mk`, `AndroidProducts.mk` | Product definition and lunch target |
| `vendorsetup.sh` | OrangeFox build variables |
| `system.prop` | Recovery system properties |
| `recovery.fstab` | Partition table (includes logical/dynamic partitions) |
| `recovery/root/` | Files copied into the recovery ramdisk (init `.rc` files, scripts, `twrp.flags`, vintf manifests, keymaster/gatekeeper/qseecomd binaries) |
| `prebuilt/` | Prebuilt kernel, DTB files and `dtbo` |
| `security/` | OTA keys |

---

## Notes

- If you publish an unofficial build and you changed any OrangeFox source,
  vendor tree or device tree to make it, the GPL requires you to release the
  patched sources publicly.
- Report build or boot problems using the guidelines above, with logs.

---

## Copyright notice
 ```
  /*
  *  Copyright (C) 2020-2021 The OrangeFox Recovery Project
  *
  * This program is free software: you can redistribute it and/or modify
  * it under the terms of the GNU General Public License as published by
  * the Free Software Foundation, either version 3 of the License, or
  * (at your option) any later version.
  *
  * This program is distributed in the hope that it will be useful,
  * but WITHOUT ANY WARRANTY; without even the implied warranty of
  * MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
  * GNU General Public License for more details.
  *
  * You should have received a copy of the GNU General Public License
  * along with this program.  If not, see <http://www.gnu.org/licenses/>.
  *
  */
  ```
