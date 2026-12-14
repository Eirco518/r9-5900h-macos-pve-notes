# 重装配置清单（R9 5900H + PVE + macOS）

依据 2026-11 的实测。背景和失败记录见 [FULL-RECORD.md](FULL-RECORD.md)。

## 虚机

- 机型 q35，BIOS OVMF，ostype other。
- **1 个 vCPU**（1 插槽 × 1 核）。多核已反复证明走不通，不要再逐个试。
- 内存 24GB（当时配置，可按需调整）。
- CPU 参数：`-cpu host,+invtsc,-la57,host-phys-bits=on`，加 isa-applesmc 与 `-smbios type=2`。
- 网卡 **vmxnet3**（e1000 在 Sonoma 里没有驱动）。
- 目标盘 virtio；OpenCore 启动盘单独一块小盘，启动顺序先 OpenCore 盘。
- 改任何配置前先备份整盘 EFI 和虚机 conf，并记录 md5。

## OpenCore

- 生效配置是 **`EFI/BOOT/config.plist`**，kext 在 `EFI/BOOT/Kexts/`。如果 `EFI/OC/config.plist` 是全零文件，它不参与启动，别改错文件。
- `ProvideCurrentCpuInfo=True`。
- boot-args：`-v keepsyms=1 debug=0x100`，方便看卡在哪一行。
- AMD Vanilla `cpuid_cores_per_package` 补丁值 = macOS 看到的每包核心数（1 核填 0x01）。**不要**按宿主机物理核心数填。
- config 版本要跟 OpenCore 版本对齐；旧 config 跑新版 OC 会有一串 "No schema" 警告，说明 EFI 是拼的，长期用建议按当前 OC 版本重做一份干净的。
- `HideAuxiliary=false`，否则安装盘可能在菜单里被隐藏。

## 核显直通（可选，没验证完）

- 前提：宿主机先装打过补丁的 vendor-reset——`src/device-db.h` 加 `{PCI_VENDOR_ID_ATI, 0x1638, op, DEVICE_INFO(AMD_NAVI10)}`，udev 规则把 0x1638 的 reset_method 设为 device_specific，DKMS 安装并开机加载。
- 准备 Vega 8 VBIOS romfile，直通时 `hostpci0: 0000:05:00.0,romfile=<vega8 rom>`。
- NootedRed 0.8.10 需要 Lilu ≥ 1.7.0（实测用 1.7.2）；用 NootedRed 时禁用 WhateverGreen。
- 不打 vendor-reset 补丁时不要试直通：会失败在设备复位，还可能挂死宿主机。
- 注意：直通后宿主机失去显示输出；音频/USB 同属一个 IOMMU 组，规划好哪些设备一起直通、哪些不能复位。
- 图形加速是否真正正常，当时没有验证完，不要当成已确认可用。

## 安装流程

- 安装盘用官方 BaseSystem 恢复镜像从 OpenCore 启动在线安装；Linux 上从 pkg 转出来的安装盘 OpenCore 不认。
- 在线下载完整系统约 13GB，苹果 CDN 在当时网络下极慢（约 20 KB/s），提前备好安装文件和耐心。
- 目标盘在 Disk Utility 抹 APFS / GUID。
- Apple ID 用占位序列号登不上，先跳过、用本地账户进桌面。
- 键盘/鼠标输入进虚机不可靠时，用宿主机控制台操作，截图核对每一步。
