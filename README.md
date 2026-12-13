# Sheng Linux From Scratch

[中文版](README_CN.md)

A purely-for-fun, reference-only **Cross Linux From Scratch (CLFS) fork**.
Based on **12.4 Systemd** from `xry111/clfs-ng`, it adds an experimental
source-build flow for the **Xiaomi Pad 6S Pro 12.4** (codename `sheng`,
SM8550, ARM64).

The generated book is titled **Sheng Linux From Scratch — Based on Cross
Linux From Scratch (CLFS) 12.4 Systemd**.

> **Experimental notice**
>
> The sheng chapters build as a book, but the whole flow has not been
> validated end-to-end on every device and every host environment.  The
> commands come from the CLFS documentation and upstream repositories.  This
> is for fun and reference only; copying them does not guarantee a bootable
> system.
>
> Flashing can wipe data or even leave the device unbootable.  Always keep a
> TWRP or fastboot recovery path, and back up partitions such as `persist`
> and `modem` first.

## Upstream and baseline

| Item | Value |
| --- | --- |
| Upstream repository | <https://git.linuxfromscratch.org/lfs.git> |
| Upstream branch | `xry111/clfs-ng` |
| Baseline commit | `e9525058e` (2025-09-03) |
| Baseline version | CLFS / LFS **12.4 Systemd** |
| Toolchain | Binutils 2.45, GCC 15.2.0, Glibc 2.42 |
| Target architecture | `aarch64`, `LFS_TGT=aarch64-lfs-linux-gnu` |
| Kernel | [ianchb/sm8550-mainline](https://github.com/ianchb/sm8550-mainline) **7.3.4** |
| Default revision | `systemd` (`REV` default in the `Makefile`) |

The base system is still built with the CLFS flow from chapters 1–9.  The
sheng material starts at chapter 10 and does not change the basic structure
of the cross toolchain or temporary-system chapters.

## Differences from CLFS

### Chapter structure

The original "Making the LFS System Bootable" and "Finalizing" chapters were
reorganized:

- **Chapter 10 — The Sheng Platform (Experimental)**
  Platform notes, differences from CLFS, hardware overview, host and build
  environment, roadmap.
- **Chapter 11 — Sheng Device Packages**
  Device packages in dependency order.
- **Chapter 12 — Making the LFS System Bootable**
  Sheng kernel, `mkbootimg`, `boot.img`, U-Boot, rootfs, services, flashing
  and known limitations.
- **Chapter 13 — The End**
  Reboot, wrap-up and further reading.

Corresponding Part structure:

- Part V — Building the Sheng System (Experimental): chapters 10–11
- Part VI — Making the LFS System Bootable and Finalizing: chapters 12–13
- Part VII — Appendices

The GRUB package, chapters, cross references and dependency appendix entry
have all been removed.  The device has no UEFI/ESP; the boot chain is either
the Android bootloader (ABL) loading `boot.img`, or U-Boot reading
`/boot/extlinux/extlinux.conf` from the root filesystem.

### Chapter 11: sheng device packages

Install order:

1. `xiaomi-sheng-firmware` — GPU, DSP, audio topology, touchscreen, Wi-Fi,
   Bluetooth and fingerprint firmware.
2. `alsa-xiaomi-sheng` — ALSA UCM data.
3. `libssc` — userspace library for Qualcomm Sensor Core.
4. `iio-sensor-proxy` — upstream 3.9 with SSC support; built as a real
   package.
5. `sheng-sensors` — sensor JSON, udev/polkit rules and the SensorPD unit.
6. `sheng-configs` — WLAN, persist, Bluetooth MAC and suspend configuration.
7. `sheng-devauth` — keyboard cover authentication.
8. `xiaomi-mipps-auth` — MiPPS/PD fast-charging handshake.
9. `xiaomi-charger-mode` — off-mode charging screen.
10. `xiaomi-sheng-thp` — touch processor.
11. `xiaomi-sheng-keyboard-helper` — keyboard helper.
12. `xiaomi-sheng-keyboard-backlight` — keyboard backlight.
13. `xiaomi-pen-status` — stylus status utility.
14. `xiaomi-sheng-fingerprint` — fingerprint stack, including a private
    `libfprint` build and the QTEE supplicant.
15. `libva-v4l2-iris` — Qualcomm Iris VA-API driver.
16. `libcamera` — the camera stack with the sheng sensor helpers and the
    software ISP.
17. `sheng-camera` — the libcamera to v4l2loopback bridge for V4L2-only
    clients.

The out-of-tree `v4l2loopback` module is built against the kernel and is
documented with the boot chapter, not with the userspace packages.

Services and units from all packages are enabled together in the chapter 12
services section.

Dependency rules:

- External dependencies do not get their own chapter or package; they are
  only linked.
- Link to BLFS when a page exists; otherwise link to the upstream home page
  or source repository.
- Components already installed linearly by LFS (GCC, Python, systemd/udev,
  Meson, Ninja, util-linux, acl and so on) are not listed as dependencies
  again.
- Do not write notes such as "BLFS does not have this package".
- Qt 6 is not built in this book; `xiaomi-pen-status` links directly to the
  BLFS Qt 6 page.

### Chapter 12: kernel and boot

- The kernel page is titled **`Linux-7.3.4-SM8550`** and follows the
  structure of the original CLFS kernel page: package information,
  `Installation of the kernel`, `Configuring Linux Module Load Order` and
  `Contents of Linux`.
- It is built with **GCC**: `make mrproper` → `make defconfig` →
  `make menuconfig` → `make ARCH=arm64 -j$(nproc) Image Image.gz modules dtbs`.
- Four community patches are applied before configuration: three fix the
  `iris` video decoder, and one renames the sheng `s5kjn1` driver to
  `s5kjn1-sheng` so libcamera can match its gain helper (paired with the
  libcamera patch in chapter 11).
- `v4l2loopback` has its own section after the kernel: the module is built
  out of tree against the retained kernel build and installed into
  `extra/`.
- The `debian-sheng` `sm8550.config` is only a configuration hint.  Loading
  it directly may enable Rust components and require Rust from BLFS.  A
  normal `menuconfig` + GCC build does not need Rust.
- Install `vmlinuz-$KREL`, `System.map-$KREL`, `config-$KREL`, the DTB, the
  version-less copies under `/boot/sheng/` and `Image.gz-$KREL`, then run
  `depmod`.
- `mkbootimg` has its own section.  It comes from AOSP upstream and is not
  vendored; it is installed to `/usr/bin/mkbootimg`, with the `gki` helper
  module placed in Python site-packages.  The `boot.img` section calls the
  `mkbootimg` in `PATH` directly.
- `boot.img` is only for the ABL path; skip the whole section when using
  U-Boot.
- U-Boot uses the `xiaomi-sheng` branch of
  [`SushyDev/u-boot`](https://github.com/SushyDev/u-boot) with only
  `prefer-abl-memory-layout.patch`, and boots from
  `/boot/extlinux/extlinux.conf` on the root filesystem.  No ESP is used.
- No desktop environment, GNOME Mobile, GDM or Denial content.
- SELinux is not mentioned: the book installs no SELinux policy, and the
  `lsm=` list does not include `selinux`.

## Source policy

Everything is built from source except these closed binaries:

- device firmware (GPU, DSP, audio topology, touchscreen, Wi-Fi, Bluetooth,
  fingerprint and so on)
- the QTEE vendor runtime in the fingerprint package

No prebuilt kernel, prebuilt U-Boot, ready-made rootfs or device RPM is used.

Document conventions:

- Commands are written line by line in LFS style, without `&&` chains and
  without shell wrapper scripts.
- Use `install` instead of `cp` where appropriate.
- No `/path/to/` placeholders.
- All sources are downloaded once in chapter 3; later chapters do not repeat
  `Source:` lines or download instructions.

Device patches live in the repository root:

- `prefer-abl-memory-layout.patch`
  Prefer the memory layout provided by ABL, so a 16 GB device does not treat
  the firmware-reserved region as normal RAM.
- `xiaomi-sheng-keyboard-backlight-pr1.patch`
  Fix the keyboard backlight udev rules and add `kbd-backlight-udev`.
- `0001-media-iris-decode-order-output-and-64-capture-buffers.patch`,
  `0002-media-iris-deblocking-filter-controls.patch` and
  `0004-media-iris-preserve-timestamps-on-error-buffers.patch`
  Fix display order, the codec deblocking controls and error-buffer
  timestamps in the `iris` video decoder.
- `0005-media-i2c-s5kjn1-sheng-rename-sensor-model.patch`
  Rename the sheng `s5kjn1` sensor to `s5kjn1-sheng`, so libcamera can pick
  a different gain model than for the upstream driver.
- `0003-sensor-helpers-sheng.patch`
  Add the `ov32d40` and `s5kjn1-sheng` camera sensor helpers to libcamera.

## Other in-tree changes

Besides the new chapters 10–13, the CLFS flow was adapted for sheng in:

- `index.xml`: added Part V/VI; appendices moved to Part VII.
- `general.ent`: include `sheng.ent`.
- `prologue/*`: book title, subtitle, experimental warning, ARM64/sheng
  notes, GRUB entries removed.
- `chapter01/how.xml`, `chapter01/resources.xml`: boot steps changed to
  `boot.img`/U-Boot; sheng community resources added.
- `chapter02/creatingpartition.xml`: GRUB BIOS/ESP partitions removed;
  sheng `userdata`/`linux` partitioning added.
- `chapter02/hostreqs.xml`: sheng ARM64 host requirements added.
- `chapter02/stages.xml`: the temporary system boots from a sheng
  `boot.img`.
- `chapter03/packages.xml`: kernel switched to `sm8550-mainline`; GRUB
  removed; `mkbootimg` entry added.
- `chapter03/introduction.xml`: sheng source links added; `wget-list` and
  `md5sums` point to raw files in this repository.
- `chapter04/settingenviron.xml`: `LFS_TGT=aarch64-lfs-linux-gnu`.
- `chapter04/creatingminlayout.xml`, `chapter05/glibc.xml`: ARM64 does not
  use the `/lib64` compatibility directory.
- `chapter05/linux-headers.xml`: install headers from the `sm8550-mainline`
  archive with `ARCH=arm64`.
- `chapter06/kernel.xml`: temporary kernel notes changed to sheng + GCC
  cross toolchain.
- Removed `chapter06/grub*.xml`, `chapter08/grub.xml`, `chapter10/grub.xml`
  and the x86 configuration generators under `chapter10/kernel/`.
- `chapter08/glibc.xml`, `chapter08/pkgmgt.xml`, `chapter09/networkd.xml`,
  `chapter09/symlinks.xml`: GRUB references replaced with the sheng
  kernel/boot chain.
- `packages.ent`: Linux version/URL switched to `sm8550-mainline` 7.3.4;
  GRUB entities removed.
- `appendices/dependencies.xml`: GRUB dependency information removed.
- `stylesheets/wget-list.xsl`, `stylesheets/md5sum.xsl`: skip
  `role="nodump"`/`role="nomd5"` links so device sources do not pollute the
  download and checksum lists.
- `Makefile`: `wget-list` depends on `sheng.ent`; tidy output is redirected
  to `/dev/null`.
- `tidy.conf`: `write-back: no`, `indent: no`, so line breaks inside command
  blocks are preserved.
- `README`: added notes for this fork.

## Building the book

Dependencies:

- libxml2, libxslt
- DocBook 4.5 XML DTD
- DocBook XSL Stylesheets **1.79.2, non-namespace build**
- HTMLTidy
- lynx for TXT output

> **Note**
>
> Use the non-namespace DocBook XSL build.  The namespace-aware build
> triggers the `addNS` transformation, while the LFS custom stylesheets read
> titles by DocBook 4 element names, so every section title would render as a
> bare number such as `12.3.`.  On Termux this is
> `xsl-stylesheets-1.79.2-nons`; point `XML_CATALOG_FILES` at the correct
> catalog.

Build:

```bash
make BASEDIR=$HOME/cross-sheng-book              # chunked HTML, systemd by default
make BASEDIR=$HOME/cross-sheng-book nochunks     # single-page HTML
```

For TXT or PDF, use the corresponding targets in the upstream `Makefile`.
The SysV edition is not the focus of this fork, but it can still be tried:

```bash
make REV=sysv BASEDIR=$HOME/cross-sheng-book-sysv
```

After a successful build, refresh the repository copies of the download
lists:

```bash
cp "$HOME/cross-sheng-book/wget-list-systemd" ./wget-list-systemd
cp "$HOME/cross-sheng-book/md5sums" ./md5sums
```

## Building the sheng system

Suggested order:

1. Build the base ARM64 CLFS system from chapters 1–9, paying attention to
   `LFS_TGT` and `ARCH=arm64`.
2. Chapter 10 explains the sheng hardware, host requirements and the
   differences from a normal PC.
3. Chapter 11 installs the device packages; prepare external dependencies
   from the BLFS/upstream links in each section.
4. Chapter 12 builds the kernel and `v4l2loopback`, chooses the `boot.img` or
   U-Boot boot chain,
   prepares the rootfs, enables services and flashes the device.
5. Chapter 13 covers reboot and wrap-up.

Choose one boot method:

- **ABL + `boot.img`**: follow `mkbootimg` and `Packing boot.img` in chapter
  12, then flash with fastboot.
- **U-Boot + extlinux**: build U-Boot from chapter 12, put the kernel and DTB
  under `/boot/sheng/`, and let `/boot/extlinux/extlinux.conf` boot them.  No
  ESP is used.

## Syncing with upstream

```bash
git remote add upstream https://git.linuxfromscratch.org/lfs.git   # once
git fetch upstream xry111/clfs-ng
git rebase upstream/xry111/clfs-ng
```

After a rebase, check:

- whether the Part structure in `index.xml` still matches upstream;
- the kernel/GRUB differences in `chapter03/packages.xml` and `packages.ent`;
- whether `chapter12/kernel.xml` still matches the upstream kernel page
  structure;
- whether the local changes under `stylesheets/` and in the `Makefile` were
  overwritten.
