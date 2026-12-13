# Sheng Linux From Scratch

[English](README.md)

一个纯属娱乐、仅供参考的 **Cross Linux From Scratch（CLFS）fork**，在
`xry111/clfs-ng` 的 **12.4 Systemd** 基础上，为 **小米平板 6S Pro 12.4
（代号 sheng，SM8550，ARM64）** 增加了一套实验性的源码构建流程。

生成的书名是 **Sheng Linux From Scratch — Based on Cross Linux From Scratch
(CLFS) 12.4 Systemd**。

> **实验性声明**
>
> sheng 章节的文档可以构建成书，但整套流程尚未在每一台设备和每一种宿主环境上
> 做过端到端验证。命令来自 CLFS 文档和上游仓库，仅供娱乐和参考，不保证照抄就能
> 得到可启动系统。
>
> 刷机可能清空数据，甚至让设备无法启动。请始终保留 TWRP 或 fastboot 恢复手段，
> 并先备份 persist、modem 等分区。

## 上游与基线

| 项目 | 值 |
| --- | --- |
| 上游仓库 | <https://git.linuxfromscratch.org/lfs.git> |
| 上游分支 | `xry111/clfs-ng` |
| 基线提交 | `e9525058e`（2025-09-03） |
| 基线版本 | CLFS / LFS **12.4 Systemd** |
| 工具链 | Binutils 2.45、GCC 15.2.0、Glibc 2.42 |
| 目标架构 | `aarch64`，`LFS_TGT=aarch64-lfs-linux-gnu` |
| 内核 | [ianchb/sm8550-mainline](https://github.com/ianchb/sm8550-mainline) **7.3.4** |
| 默认修订 | `systemd`（`Makefile` 中 `REV` 的默认值） |

基础系统仍然按第 1–9 章的 CLFS 流程构建。sheng 相关内容从第 10 章开始，
不改动前面的交叉工具链和临时系统章节的基本结构。

## 与 CLFS 的差异

### 章节结构

原来的“Making the LFS System Bootable”和“Finalizing”被重新组织：

- **第 10 章 — The Sheng Platform (Experimental)**
  sheng 平台说明、与 CLFS 的差异、硬件概览、主机和构建环境、路线图。
- **第 11 章 — Sheng Device Packages**
  按依赖顺序构建 sheng 设备包。
- **第 12 章 — Making the LFS System Bootable**
  sheng 内核、`mkbootimg`、`boot.img`、U-Boot、rootfs、服务、刷机和已知限制。
- **第 13 章 — The End**
  重启、收尾和后续阅读。

对应的 Part 结构：

- Part V — Building the Sheng System (Experimental)：第 10–11 章
- Part VI — Making the LFS System Bootable and Finalizing：第 12–13 章
- Part VII — Appendices

GRUB 的包、章节、交叉引用和依赖附录条目已全部移除。设备没有 UEFI/ESP，
启动链是 Android bootloader（ABL）加载 `boot.img`，或者 U-Boot 读取根文件系统
里的 `/boot/extlinux/extlinux.conf`。

### 第 11 章：sheng 设备包

安装顺序：

1. `xiaomi-sheng-firmware` — GPU、DSP、音频 topology、触摸屏、Wi-Fi、蓝牙、
   指纹等固件。
2. `alsa-xiaomi-sheng` — ALSA UCM 数据。
3. `libssc` — Qualcomm Sensor Core 的用户空间库。
4. `iio-sensor-proxy` — 上游 3.9，启用 SSC 支持，是实际构建的包。
5. `sheng-sensors` — 传感器 JSON、udev/polkit 规则、SensorPD 单元。
6. `sheng-configs` — WLAN、persist、蓝牙 MAC、suspend 等系统配置。
7. `sheng-devauth` — 键盘保护套认证。
8. `xiaomi-mipps-auth` — MiPPS/PD 快充握手。
9. `xiaomi-charger-mode` — 关机充电界面。
10. `xiaomi-sheng-thp` — 触摸处理器。
11. `xiaomi-sheng-keyboard-helper` — 键盘助手。
12. `xiaomi-sheng-keyboard-backlight` — 键盘背光。
13. `xiaomi-pen-status` — 手写笔状态工具。
14. `xiaomi-sheng-fingerprint` — 指纹栈，含私有 `libfprint` 构建和 QTEE
    supplicant。
15. `libva-v4l2-iris` — Qualcomm Iris VA-API 驱动。
16. `libcamera` — 相机栈，含 sheng 的 sensor helper 和软件 ISP。
17. `sheng-camera` — libcamera 到 v4l2loopback 的桥接，给只认 V4L2
    的应用使用。

树外的 `v4l2loopback` 模块因为要针对内核构建，放在启动章节，不在设备包章节。

各包的服务和单元统一在第 12 章的系统服务小节启用。

依赖处理规则：

- 不在本书内为外部依赖单独建章或建包，只给链接。
- BLFS 有页面就链接 BLFS；没有就链接上游官网或源码仓库。
- LFS 已经线性安装的组件（GCC、Python、systemd/udev、Meson、Ninja、
  util-linux、acl 等）不再重复列为依赖。
- 不写“BLFS 没有这个包”之类的说明。
- Qt 6 不在本书构建；`xiaomi-pen-status` 直接链接 BLFS 的 Qt 6 页面。

### 第 12 章：内核与启动

- 内核页标题为 **`Linux-7.3.4-SM8550`**，结构沿用 CLFS 原版内核页：
  包信息、`Installation of the kernel`、`Configuring Linux Module Load Order`、
  `Contents of Linux`。
- 使用 **GCC** 构建，流程是 `make mrproper` → `make defconfig` →
  `make menuconfig` → `make ARCH=arm64 -j$(nproc) Image Image.gz modules dtbs`。
- 配置前应用四个社区补丁：三个修 `iris` 视频解码器，一个把 sheng 的
  `s5kjn1` 驱动改名为 `s5kjn1-sheng`，让 libcamera 能匹配对应的增益模型
  （与第 11 章的 libcamera 补丁成对使用）。
- `debian-sheng` 的 `sm8550.config` 只作为配置提示；直接加载它可能启用 Rust
  组件，需要 BLFS 的 Rust。普通的 `menuconfig` + GCC 构建不需要 Rust。
- 安装 `vmlinuz-$KREL`、`System.map-$KREL`、`config-$KREL`、DTB、
  `/boot/sheng/` 下的无版本副本和 `Image.gz-$KREL`，并运行 `depmod`。
- `mkbootimg` 单独成节，来自 AOSP 上游，不 vendored；安装到
  `/usr/bin/mkbootimg`，`gki` 辅助模块放进 Python site-packages。
  `boot.img` 章节直接调用 `PATH` 里的 `mkbootimg`。
- 内核之后单独一节构建 `v4l2loopback`：作为树外模块针对保留的内核构建树
  编译，安装到 `extra/`。
- `boot.img` 只用于 ABL 路径；使用 U-Boot 时跳过整节。
- U-Boot 使用 [`SushyDev/u-boot`](https://github.com/SushyDev/u-boot) 的
  `xiaomi-sheng` 分支，只应用 `prefer-abl-memory-layout.patch`，从根文件系统的
  `/boot/extlinux/extlinux.conf` 启动，不使用 ESP。
- 不使用桌面环境、GNOME Mobile、GDM、Denial 等内容。
- 不再提 SELinux：本书不安装 SELinux 策略，`lsm=` 列表里也不包含 `selinux`。

## 源码策略

除以下闭源二进制外，所有组件都从源码构建：

- 设备固件（GPU、DSP、音频 topology、触摸屏、Wi-Fi、蓝牙、指纹等）
- 指纹包里的 QTEE 厂商运行时

不使用预编译内核、预编译 U-Boot、现成 rootfs 或设备 RPM。

文档约定：

- 命令按 LFS 规范逐行书写，不使用 `&&` 串联，也不提供 shell 包装脚本。
- 该用 `install` 的地方不用 `cp`。
- 不使用 `/path/to/` 占位符。
- 所有源码在开头第 3 章统一下载，后续章节不再重复“Source:”或下载说明。

仓库根目录保留设备补丁：

- `prefer-abl-memory-layout.patch`
  优先使用 ABL 提供的内存布局，避免 16 GB 设备把固件保留区当成普通 RAM。
- `xiaomi-sheng-keyboard-backlight-pr1.patch`
  修复键盘背光 udev 规则并补上 `kbd-backlight-udev`。
- `0001-media-iris-decode-order-output-and-64-capture-buffers.patch`、
  `0002-media-iris-deblocking-filter-controls.patch`、
  `0004-media-iris-preserve-timestamps-on-error-buffers.patch`
  修 `iris` 视频解码器的输出顺序、去块滤波控件和错误 buffer 时间戳。
- `0005-media-i2c-s5kjn1-sheng-rename-sensor-model.patch`
  把 sheng 的 `s5kjn1` sensor 改名为 `s5kjn1-sheng`，让 libcamera 能和
  上游驱动使用不同的增益模型。
- `0003-sensor-helpers-sheng.patch`
  给 libcamera 增加 `ov32d40` 和 `s5kjn1-sheng` 的 sensor helper。

## 其他树内修改

除新增的第 10–13 章外，为了让 CLFS 流程适配 sheng，还改动了：

- `index.xml`：新增 Part V/VI，附录改为 Part VII。
- `general.ent`：引入 `sheng.ent`。
- `prologue/*`：书名、副标题、实验性警告、ARM64/sheng 说明、删除 GRUB 条目。
- `chapter01/how.xml`、`chapter01/resources.xml`：启动步骤改为 `boot.img`/
  U-Boot，增加 sheng 社区资源。
- `chapter02/creatingpartition.xml`：删除 GRUB BIOS/ESP 分区，增加 sheng 的
  `userdata`/`linux` 分区说明。
- `chapter02/hostreqs.xml`：增加 sheng 的 ARM64 主机要求。
- `chapter02/stages.xml`：临时系统通过 sheng `boot.img` 启动。
- `chapter03/packages.xml`：内核换为 `sm8550-mainline`，删除 GRUB，增加
  `mkbootimg` 条目。
- `chapter03/introduction.xml`：增加 sheng 源码链接；`wget-list`/`md5sums`
  指向本仓库的 raw 文件。
- `chapter04/settingenviron.xml`：`LFS_TGT=aarch64-lfs-linux-gnu`。
- `chapter04/creatingminlayout.xml`、`chapter05/glibc.xml`：ARM64 不使用
  `/lib64` 兼容目录。
- `chapter05/linux-headers.xml`：从 `sm8550-mainline` 归档安装头文件，
  `ARCH=arm64`。
- `chapter06/kernel.xml`：临时内核说明改为 sheng + GCC 交叉工具链。
- 删除 `chapter06/grub*.xml`、`chapter08/grub.xml`、`chapter10/grub.xml`
  和 `chapter10/kernel/` 下 x86 配置生成器。
- `chapter08/glibc.xml`、`chapter08/pkgmgt.xml`、`chapter09/networkd.xml`、
  `chapter09/symlinks.xml`：GRUB 引用改为 sheng 内核/启动链。
- `packages.ent`：Linux 版本/URL 换为 `sm8550-mainline` 7.3.4，删除 GRUB 实体。
- `appendices/dependencies.xml`：删除 GRUB 依赖信息。
- `stylesheets/wget-list.xsl`、`stylesheets/md5sum.xsl`：跳过
  `role="nodump"`/`role="nomd5"` 的链接，避免设备源码污染下载和校验列表。
- `Makefile`：`wget-list` 依赖加入 `sheng.ent`；tidy 输出重定向到
  `/dev/null`。
- `tidy.conf`：`write-back: no`、`indent: no`，避免把命令块里的换行压掉。
- `README`：增加本 fork 的说明。

## 构建文档

依赖：

- libxml2、libxslt
- DocBook 4.5 XML DTD
- DocBook XSL Stylesheets **1.79.2 的非命名空间版本**
- HTMLTidy
- 生成 TXT 时另需 lynx

> **注意**
>
> 必须使用非命名空间版 DocBook XSL。命名空间版会触发 `addNS` 转换，而 LFS
> 自定义样式表按 DocBook 4 的元素名取标题，结果是所有章节标题只剩
> `12.3.` 这样的编号。Termux 上对应
> `xsl-stylesheets-1.79.2-nons`，可通过 `XML_CATALOG_FILES` 指向正确的
> catalog。

构建：

```bash
make BASEDIR=$HOME/cross-sheng-book              # 分章节 HTML，默认 systemd
make BASEDIR=$HOME/cross-sheng-book nochunks     # 单页 HTML
```

生成 TXT 或 PDF 时使用上游 `Makefile` 的对应目标。SysV 版不是本 fork 的重点，
但仍可尝试：

```bash
make REV=sysv BASEDIR=$HOME/cross-sheng-book-sysv
```

构建完成后，仓库根目录的 `wget-list-systemd` 和 `md5sums` 可以用生成结果更新：

```bash
cp "$HOME/cross-sheng-book/wget-list-systemd" ./wget-list-systemd
cp "$HOME/cross-sheng-book/md5sums" ./md5sums
```

## 构建 sheng 系统

建议顺序：

1. 按第 1–9 章构建基础 ARM64 CLFS 系统，注意 `LFS_TGT` 和 `ARCH=arm64`。
2. 第 10 章了解 sheng 的硬件、主机要求，以及和普通 PC 的区别。
3. 第 11 章安装设备包；外部依赖按章内的 BLFS/上游链接准备。
4. 第 12 章构建内核和 `v4l2loopback`，选择 `boot.img` 或 U-Boot 启动链，生成 rootfs，
   启用服务并刷机。
5. 第 13 章重启和收尾。

启动方式二选一：

- **ABL + `boot.img`**：按第 12 章的 `mkbootimg` 和 `Packing boot.img` 操作，
  用 fastboot 刷入。
- **U-Boot + extlinux**：构建第 12 章的 U-Boot，把内核和 DTB 放在
  `/boot/sheng/`，由 `/boot/extlinux/extlinux.conf` 启动；不使用 ESP。

## 同步上游

```bash
git remote add upstream https://git.linuxfromscratch.org/lfs.git   # 只需一次
git fetch upstream xry111/clfs-ng
git rebase upstream/xry111/clfs-ng
```

rebase 后重点检查：

- `index.xml` 的 Part 结构是否仍与上游一致。
- `chapter03/packages.xml` 和 `packages.ent` 的内核/GRUB 差异。
- `chapter12/kernel.xml` 是否仍能对上上游内核页的结构。
- `stylesheets/` 和 `Makefile` 的本地修改是否被覆盖。
