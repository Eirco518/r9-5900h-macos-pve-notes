# r9-5900h-macos-pve-notes（R9 5900H 在 PVE 上装 macOS 的完整记录）

一台 AMD Ryzen 9 5900H 迷你主机在 Proxmox VE 虚拟机里装 macOS Sonoma 的完整实测记录：多核为什么起不来、Vega 8 核显直通为什么前几次失败、vendor-reset 补丁怎么做、哪些配置是真正能用的、最后为什么放弃。写给以后重装的自己，也给其他 AI 助手和同硬件的人参考，少走弯路。

**English summary:** Complete field notes from running macOS Sonoma in a Proxmox VE VM on an AMD Ryzen 9 5900H mini PC (8C/16T, 64GB, Vega 8 iGPU). Key findings: only **1 vCPU** boots reliably — 2/4/8 vCPU, both 2-vCPU topologies, and Intel CPU spoofing (Haswell-v4 and Penryn) all fail; the AMD Vanilla `cpuid_cores_per_package` patch value must match the core count macOS sees, not the host's physical cores; the NIC must be vmxnet3 (e1000 has no Sonoma driver); Vega 8 (1002:1638) passthrough fails at device reset unless gnif/vendor-reset is patched for that device ID; the effective OpenCore config was `EFI/BOOT/config.plist`, not `EFI/OC/config.plist`. The project was eventually abandoned and the VM repurposed for Windows 11. Full timeline, test tables, working configuration checklist, and honest unverified items are in [docs/FULL-RECORD.md](docs/FULL-RECORD.md) (Chinese).

> ⚠️ 本仓库只有文字记录和配置要点，不包含 macOS 安装镜像、EFI 文件、kext 二进制或任何凭据。macOS 是 Apple 的商标与软件，请遵守其许可条款；本记录仅供学习研究。

## 核心结论速览

| 问题 | 结论 |
|---|---|
| 多核能跑吗 | 不能。8/4/2 核全部卡死或启动循环，只有 1 核稳定进 Recovery |
| 伪装 Intel 多核 | Haswell-v4、Penryn 两种配方都在克隆机上试过，失败 |
| AMD 补丁值怎么填 | 跟 macOS 看到的每包核心数一致（1 核 0x01），不要按宿主机 8 核填 0x08 |
| 网卡选什么 | vmxnet3。e1000 在 Sonoma 里没驱动，安装会报没网 |
| Vega 8 直通 | 不打 vendor-reset 的 0x1638 补丁必失败在复位；打了补丁配置能做进去，但加速效果没验证完 |
| 哪份 config 生效 | `EFI/BOOT/config.plist`；`EFI/OC/config.plist` 是全零废文件 |
| 最后结果 | 放弃 macOS，VM 改装 Win11；记录与备份位置见完整记录 |

## 文档

- [docs/FULL-RECORD.md](docs/FULL-RECORD.md) — 完整时间线、测试表、失败记录、备份位置、未验证事项
- [docs/CONFIG-CHECKLIST.md](docs/CONFIG-CHECKLIST.md) — 以后重装照着配的清单
- [docs/ATTRIBUTION.md](docs/ATTRIBUTION.md) — 用了谁的项目、借鉴了谁
- [AGENTS.md](AGENTS.md) — 给 AI 助手的操作须知（哪些坑不要再踩）
