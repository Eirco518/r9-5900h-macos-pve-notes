# AGENTS.md — 给 AI 助手的操作须知

你在处理一台 AMD Ryzen 9 5900H 迷你主机上 PVE 虚拟机装 macOS 的事情。先读 README.md、docs/FULL-RECORD.md、docs/CONFIG-CHECKLIST.md。里面全是实测过的坑，不要凭通用教程推翻实测结论。

## 不要再试的（已实测失败）

- macOS 多核：2/4/8 核、两种 2 核拓扑、Haswell-v4 伪装、Penryn 伪装，全部失败。只有 1 vCPU 稳定。
- AMD 补丁值按宿主机物理核心数填（0x08）：错误。必须跟 macOS 看到的每包核心数一致。
- e1000 网卡：Sonoma 没驱动。用 vmxnet3。
- 不打 vendor-reset 0x1638 补丁就直通 Vega 8：失败在设备复位，还可能挂死宿主机。
- 改 `EFI/OC/config.plist`：那是全零废文件。生效的是 `EFI/BOOT/config.plist`。
- 在 Linux 上把 InstallAssistant.pkg 转成安装盘指望 OpenCore 认：不认。用官方 BaseSystem 恢复镜像。

## 操作纪律

- 宿主机同时跑着网关等关键虚机时，网关稳定性优先：重活串行，改宿主机配置（vfio 绑定、内核模块、重启）前先确认影响面，备份原文件。
- 改虚机/OpenCore 配置前先备份整盘 EFI 和虚机 conf，记录 md5；一次只改一个变量，记录启动结果。
- 不碰凭据：不记录、不传输、不提交任何密码、序列号、Cookie、Token。本仓库不放 EFI 二进制、kext 二进制和 Apple 软件。
- 没验证的就说没验证：核显直通加速效果、多核卡死的确切机制，都没有最终实锤。

## 报告口径

- 结果先行、证据随后；区分实测、推测和引用他人的经验。
- 发布到 GitHub 前扫一遍：无凭据、无个人 IP/路径、描述中英文都有。
