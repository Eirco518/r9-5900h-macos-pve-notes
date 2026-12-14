# R9 5900H 安装 macOS 完整记录

整理时间：2026-12-14。依据 2026-11-17 至 2026-11-29 的实际操作记录、排障文档和删除前文件清单汇总。没验证成功的事情会明确标注，不把推测写成结论。

## 一句话结论

在 Ryzen 9 5900H 小主机上用 PVE 虚拟机装 macOS Sonoma，**只有 1 个 vCPU 能稳定启动**；2 核以上所有拓扑和伪装方案都失败。Vega 8 核显直通试了多次，前几次失败，后来靠给 vendor-reset 打补丁才把直通配置做进 VM，但最终没有完成一套稳定可用的 macOS 桌面。2026-11-28 你决定放弃，记录全部改动文件后删除了 macOS 和 Ubuntu 虚机，VM 102 改装精简版 Win11（就是现在电视上跑的那个）。

## 硬件与环境

- 机器：AMD Ryzen 9 5900H 迷你主机，8 核 16 线程，64GB 内存，1TB SSD，核显 Vega 8（Cezanne，PCI 05:00.0，设备 ID 1002:1638），无独显，也没有加独显的插槽/空间/供电余量。
- 宿主机：Proxmox VE 9.2，内核 7.0.2-6-pve。
- 当时虚机：VM 100 iStoreOS、VM 101 飞牛 fnOS、VM 102 macOS，后来还有 VM 103 Ubuntu、VM 104 macOS 克隆测试机。
- 目标系统：macOS Sonoma，OpenCore 启动。后期恢复盘实际是 Ventura BaseSystem（Darwin 22.6.0），不是 Sonoma，这点删除前清单里核对过。

## 时间线

### 2026-11-16 ~ 11-17：接手与第一次排障

- 起点是你分享的 Gemini 对话《AMD 5900H PVE虚拟化架构设计与规划》：PVE、iStoreOS、fnOS 已跑起来，macOS 卡在排障，OpenCore 菜单能进、BaseSystem 能识别，苹果 Logo 进度条卡住。
- 接手检查发现一个怪现象：`EFI/OC/config.plist` 挂载读出来全是 0，但 OpenCore 又能正常显示菜单、打 AMD 补丁启动到 Logo。后来确认**真正生效的是 `EFI/BOOT/config.plist`**，`EFI/OC/config.plist` 是废弃的全零文件。以后改配置只改 BOOT 那份，kext 也在 `EFI/BOOT/Kexts/`。
- OpenCore 版本 REL-108（1.0.8），config 是旧版写的，日志有 5 条 Booter Quirks 的 "No schema" 警告（旧键已被新版移除），警告本身不致命，但说明这套 EFI 是新旧部件拼的。
- 第一阶段修复：`ProvideCurrentCpuInfo` 改为 True，boot-args 加 `-v keepsyms=1 debug=0x100` 拿详细日志。
- EFI 启动盘当时备份过：384M 整盘镜像，md5 核对过，后来 11-28 误抹启动盘就是靠这份备份恢复的。

### 2026-11-17：多核卡死确诊，1 核成功

同一套配置逐个核数测试，结果非常一致：

| vCPU | 结果 |
|---|---|
| 8 核 | 卡在 CPU 枚举阶段，QEMU CPU 约 682% 空转 |
| 4 核 | 卡在 ASP / 信任缓存阶段，约 310% |
| 2 核（1 插槽 × 2 核） | 到 launchd 后冻结，约 191% |
| 2 核 + MCEReporterDisabler.kext | 卡在 VirtualSMC 驱动加载，MCE 没解决问题 |
| **1 核** | **干净进入 Recovery 图形界面**，QEMU CPU 回落到 0–54% 空闲，界面响应正常 |

结论：卡死发生在多核启动路径，不是显卡显示问题。只剩 CPU#0 在转、CPU#1 停住，客户机只发了 3 个包，说明是卡在内核里，不是"启动了但没画面"。

### 2026-11-17：网卡与安装包的坑

- 安装时报"需要连接互联网"：原因是网卡型号 e1000，Sonoma 没有它的驱动，客户机在 Recovery 里根本没网。改成 **vmxnet3** 后立刻通了。
- 250G 目标盘在 Disk Utility 里抹成 APFS/GUID（盘名因键盘输入进不了虚机，留了默认名）。
- 在线安装从苹果服务器下载约 13GB，速度只有约 20 KB/s，预估从 2.5 小时涨到 5 小时；家里宽带本身没问题，是苹果 CDN 路由慢。
- 改走本地安装包路线：用 gibMacOS 下载官方 InstallAssistant.pkg（13.65GB 完整包）。但 MakeInstall.py 需要 macOS 的 hdiutil，PVE（Debian）上跑不了，ISO 转换成了单独的麻烦事。
- Apple ID 登录失败是因为黑苹果序列号是占位号，苹果服务器不认，不是网络问题；当时决定先跳过、用本地账户。

### 2026-11-17 ~ 11-23：多核的各种尝试，全部失败

- **补丁值规则**：AMD Vanilla 的 `cpuid_cores_per_package` 补丁值必须跟 macOS 实际看到的每包核心数一致（1 核 0x01、2 核 0x02、4 核 0x04），**不能**按宿主机物理 8 核填 0x08。这个错误方案被明确否决，不要再试。
- 2 插槽 × 1 核（总 2 vCPU，补丁 0x01）：到 "Early boot complete" 后失败，重启回 OpenCore 菜单，最后出现禁止符号。两种 2 核拓扑都失败，4/8 核后续测试取消。
- 已装系统在 2 核下曾到过一次登录界面（hw.ncpu=2），随后启动循环，不稳定。
- **克隆 VM 104 伪装 Intel 多核**（不碰 VM 102 本体）：Haswell-v4 + 8 核、禁用 19 个 AMD 补丁、加 CpuTscSync，结果启动循环，黑屏回菜单。
- 研究 Nick Sherlock 的 KVM-Opencore 和 Proxmox 教程后，又试了 AMD 专用 **Penryn** 伪装配方 + `ignore_msrs=Y`（宿主机当时没设），同样没跑通。他的预制 OpenCore 镜像是给 Monterey 及更早版本的，不能直接套 Sonoma。
- 结论：这台 AMD 宿主机上，AMD 补丁和 Intel 伪装两条路都实现不了多核 macOS。

### 2026-11-21 ~ 11-22：Vega 8 核显直通两次失败

背景：不用直通时 macOS 只有虚拟显卡（Standard VGA 被识别成 3MB，1280×800），全靠 1 个 vCPU 软件渲染，非常卡。加显存没用，因为根本没有硬件加速。

- 第一次：加 hostpci 直通 + NootedRed 0.8.10，禁止符号。原因：NootedRed 0.8.10 需要 Lilu 1.7.0，装的是 1.6.8；同时 vfio 报显卡卡在 D3 唤不醒。全部回滚，VM 恢复正常。
- 第二次：Lilu 更新到 1.7.2（保留至今），再试直通，更糟：QEMU 启动直接崩溃（pci_irq_handler 断言失败），虚机没起来。回滚（Lilu 1.7.2 保留）。
- 当时结论：Cezanne 核显没有正常的 vfio 复位路径，不是驱动版本或 BIOS 问题，不要重试。BIOS 里 IOMMU 本来就是开的。
- 附带确认：Stela、Strata 这类项目在这台机器上也跑不了，都需要它不支持的显卡。

### 2026-11-23：宿主机恢复核显与 USB

- 拆掉 vfio 绑定（备份在 `/root/vfio.conf.bak-20261123`），更新 initramfs，重启宿主机，4 台虚机全部恢复。核显回到 amdgpu，USB 回到 xhci_hcd，没有设备再绑 vfio-pci。

### 2026-11-27：新一轮安装 + vendor-reset 补丁

- 重建 VM 102：1 核、24GB、q35、OVMF、vmxnet3、250G 目标盘、OpenCore + Sonoma 安装盘。
- 安装盘认不出来的问题：从 pkg 转出来的安装盘 OpenCore 不认（macOS 安装盘要用苹果 createinstallmedia 做，Linux 做不出来）；`HideAuxiliary=false`、换挂载位置都没用。最后走官方恢复镜像 BaseSystem.dmg 从 OpenCore 启动在线安装的路线，OpenCore 菜单里出现 "macOS Base System" 才算认盘。
- 核显直通又试了第三、第四次（包括 BIOS 开 Above 4G Decoding、删虚拟显卡只留直通），失败在设备复位，还把宿主机挂死过一次要强制断电。
- 转机是查到同设备 ID（1002:1638，5600G 核显）的经验：必须给 **gnif/vendor-reset** 打补丁——在 `src/device-db.h` 加 `{PCI_VENDOR_ID_ATI, 0x1638, op, DEVICE_INFO(AMD_NAVI10)}`，再加 udev 规则把 reset_method 设为 device_specific。不打这个补丁，QEMU 在复位这步就失败。
- vendor-reset 已在宿主机上装好并生效：DKMS 模块、udev 规则、开机加载都配了，源码在 `/usr/src/vendor-reset-0.1.1/`（删除 mac 时按要求保留，现在还在）。Vega 8 的 VBIOS 在 `/usr/share/kvm/vega8-1638.rom`（同样保留）。
- 之后 VM 102 的最终配置里带上了 GPU 直通（hostpci0 05:00.0 + vega8-1638.rom）、USB 直通（蓝牙接收器、有线键盘）、NootedRed 0.8.10 + Lilu 1.7.2，WhateverGreen 禁用。

### 2026-11-28 ~ 11-29：放弃，删除，改装 Win11

- 11-28 你决定：把改过的文件全部记下，删除 macOS 和 Ubuntu，在 PVE 上装精简版 Win11，之后你自己下载别人的黑苹果包来测这台机器。
- 删除前状态核对：VM 102 是 1 核 / 24GB，启动盘 384M（OpenCore + NootedRed），恢复盘 3.19G（Ventura BaseSystem），**250G 目标盘是空的、未装系统**。也就是说最后一轮并没有把 macOS 真正装进目标盘。
- macOS VM 102 和 Ubuntu VM 103 删除，释放 450GB 以上；Sonoma 安装文件（pkg 12.7G、img 13.4G）、Ubuntu ISO、LongQT/OpenCore ISO 从 PVE 删除腾空间（约 32GB），fnOS ISO 保留。
- VM 102 重建为 win11-tiny（Tiny11），后来升级到现在电视上用的 Win11（GPU 直通、32GB、8 核，剪映用）。
- Win11 的显卡等驱动后来备份到了 9T 盘 `PVE_Setup/07 QudonGR9_5900H`（205 个文件，1.46GB，核对过）。

## 能用的配置要点（以后重装照这个）

1. **只给 1 个 vCPU**，补丁值 0x01。多核在这台机器上已被反复证明走不通，不要再逐个试。
2. 生效配置是 `EFI/BOOT/config.plist`，kext 在 `EFI/BOOT/Kexts/`；`EFI/OC/` 那份是废的。
3. `ProvideCurrentCpuInfo=True`；boot-args `-v keepsyms=1 debug=0x100` 方便看卡在哪。
4. 网卡 **vmxnet3**，不要 e1000。
5. 机型 q35、OVMF、CPU 参数 `-cpu host,+invtsc,-la57,host-phys-bits=on`，加 isa-applesmc 和 smbios type=2。
6. 核显直通的前提是宿主机先有打过 0x1638 补丁的 vendor-reset + VBIOS romfile；NootedRed 0.8.10 需要 Lilu ≥ 1.7.0（用 1.7.2），WhateverGreen 要禁用。
7. 安装盘用官方 BaseSystem 恢复镜像从 OpenCore 启动；Linux 上转的 pkg 安装盘 OpenCore 不认。在线下载很慢，提前把安装文件备好。
8. Apple ID 用占位序列号登不上，先用本地账户。
9. 改配置前先备份整盘 EFI 和 102.conf；已知可用配置备份当时在 PVE 的 `/root/config-boot-1core-backup.plist` 和 `/root/oc_vm102_backup.raw`（删除虚机后这些备份是否还在 PVE 上，未再核对）。

## 备份与记录都在哪

- 9T 盘 `PVE_Setup/` 下：`04_macOS_Base`、`05_OpenCore_and_Kexts`、`06_Host_Patches`、`07 QudonGR9_5900H`（Win11 驱动），还有 macOS ALL IN ONE dmg。
- 宿主机保留：`/usr/share/kvm/vega8-1638.rom`（VBIOS）、`/usr/src/vendor-reset-0.1.1/`（打过补丁的 vendor-reset）。
- 我这边的文档：问题汇总、CPU 排障交接、删除前文件清单（`mac-vm102-changed-files.md`，含每个备份文件的路径/大小/作用）、10 份 followup 记录、宿主机配置记录。

## 没解决 / 没验证的

- 多核 macOS：所有方案失败，原因定位在多核启动路径的同步问题，但没有最终实锤到具体机制（IPI/APIC 只是推测）。
- macOS 桌面长期稳定使用：没有达成。1 核能进 Recovery 和安装流程，但软件渲染很卡；最后一轮目标盘没装完系统就放弃了。
- 核显直通 + NootedRed 的图形加速效果：配置做进去了，但没有完成装好系统后验证加速是否正常这一步。
- PVE 控制台当时经公网 HTTP 访问的外部入口是否关闭，未确认（后来网络拓扑已大改，这条大概率已不适用）。
