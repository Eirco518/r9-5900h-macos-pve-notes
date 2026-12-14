# 出处与借鉴（Attribution）

本仓库是实测记录：原创部分是排障过程、测试数据和结论；用到的工具与方案来自下列项目。第三方代码、二进制和 Apple 软件不在本仓库分发。使用前请自行核对各项目最新许可证与条款。

| 项目 | 作者/组织 | 用途 | 本记录中的角色 |
|---|---|---|---|
| [OpenCore](https://github.com/acidanthera/OpenCorePkg) | Acidanthera | macOS 启动器，加载内核补丁与 kext | VM 102 的启动盘；版本 REL-108（1.0.8），config 为旧版所写 |
| AMD Vanilla 内核补丁 | algrey 等 | 让 macOS 内核在 AMD CPU 上运行 | `cpuid_cores_per_package` 补丁值规则是核心经验之一 |
| [Lilu](https://github.com/acidanthera/Lilu) | Acidanthera | kext 补丁平台 | 1.6.8 → 1.7.2；NootedRed 0.8.10 需要 ≥1.7.0 |
| [NootedRed](https://github.com/ChefKissInc/NootedRed) | ChefKissInc | AMD 核显（Vega）驱动 | 0.8.10，配 Vega 8 直通；加速效果未验证完 |
| WhateverGreen / VirtualSMC / AppleALC 等 | Acidanthera 等 | 显卡/ SMC/声卡等 kext | 早期 EFI 内含；用 NootedRed 时 WhateverGreen 禁用 |
| [vendor-reset](https://github.com/gnif/vendor-reset) | gnif | GPU 直通复位修复 | 关键补丁：给 0x1638 加 AMD_NAVI10 设备条目 + udev 规则（借鉴同 ID 5600G 的 Proxmox 论坛经验） |
| [KVM-Opencore](https://github.com/thenickdude/KVM-Opencore) / Nick Sherlock 的 Proxmox 教程 | Nick Sherlock | PVE 黑苹果教程与预制 OpenCore | 借鉴 Penryn 伪装配方与 `ignore_msrs=Y` 思路；预制镜像只到 Monterey，未直接使用 |
| [OSX-KVM](https://github.com/kholia/OSX-KVM) | kholia | 从苹果官方下载恢复镜像的脚本思路 | BaseSystem 恢复镜像获取路线 |
| gibMacOS | corpnewt | 下载官方 macOS 安装包 | 下载了官方 InstallAssistant.pkg；ISO 转换受限于需要 macOS 工具 |
| CpuTscSync | Acidanthera | TSC 同步 kext | Intel 伪装多核测试时使用，未解决问题 |
| MCEReporterDisabler | 社区 | 禁用 MCE 报告 | 2 核测试时使用，未解决问题 |

说明：Stela、Strata 等项目在该硬件上评估过，均因显卡不支持而不可行，记录在完整记录中。macOS、Sonoma 是 Apple 的商标与软件，本仓库不包含其任何文件。
