# Hackintosh EFI: MSI B460M Wi-Fi + i5-10400F + RX 6900 XT

<!-- no-claude-badge:start -->
[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-dc2626.svg)](./LICENSE) [![Anthropic Claude: Prohibited](https://img.shields.io/badge/Anthropic_Claude-Prohibited-111827.svg)](./CLAUDE.md)
<!-- no-claude-badge:end -->

这是一个基于 OpenCore 引导的黑苹果 (Hackintosh) EFI 配置文件仓库，适用于 **MSI B460M Wi-Fi** 主板，搭配 **Intel Core i5-10400F** 和 **AMD Radeon RX 6900 XT**。

## 💻 硬件配置 (Hardware Specifications)

| 硬件 (Component) | 型号 (Model) | 状态 (Status) |
| :--- | :--- | :--- |
| **处理器 (CPU)** | Intel Core i5-10400F (Comet Lake) | ✅ 原生支持 (使用 SSDT-PLUG 进行电源管理) |
| **主板 (Motherboard)**| MSI B460M Wi-Fi (如 MAG B460M MORTAR WIFI) | ✅ 支持 |
| **显卡 (GPU)** | AMD Radeon RX 6900 XT 16GB | ✅ 免驱 (已添加 `agdpmod=pikera` 引导参数) |
| **有线网卡 (Ethernet)**| Realtek RTL8125B 2.5GbE | ✅ 正常工作 (LucyRTL8125Ethernet.kext) |
| **声卡 (Audio)** | Realtek ALC1200 | ✅ 正常工作 (AppleALC, `layout-id=1`) |
| **无线网卡 (Wi-Fi)** | Intel AX200 / 博通免驱卡 (可替换) | ✅ 已兼容 Sonoma+ (见下文说明) |
| **引导工具 (Bootloader)**| OpenCore | ✅ 正常引导 |

## ⚙️ BIOS 设置推荐 (Recommended BIOS Settings)

**禁用 (Disable):**
*   Fast Boot (快速启动)
*   Secure Boot (安全启动)
*   CFG Lock (必须关闭，否则无法启动)
*   VT-d (如果开启，需在 `config.plist` 中开启 `DisableIoMapper`)
*   CSM (必须关闭，仅使用 UEFI 引导)

**启用 (Enable):**
*   VT-x
*   Above 4G decoding (大于 4G 地址空间解码)
*   Hyper-Threading (超线程)
*   XHCI Hand-off (XHCI 唤醒)
*   OS type: Windows 10 UEFI Mode

## 🛠️ 关于 config.plist 的特殊说明

### 1. 启动参数 (Boot Args)
当前配置文件包含以下重要的启动参数：
*   `agdpmod=pikera`: 必须保留，用于修复 RX 6000 系列 (Navi) 显卡在启动过程中黑屏的问题。
*   `-nvme_no_apst_mode`: 修复部分 NVMe 固态硬盘的电源管理/内核崩溃问题。
*   `amfi=0x80 amfi_get_out_of_my_way=1 ipc_control_port_options=0`: 降低 macOS 14+ (Sonoma/Sequoia) 的 AMFI 安全级别，主要用于支持 OCLP (OpenCore Legacy Patcher) 根补丁（如修复旧版博通无线网卡）。

### 2. 机型设置 (SMBIOS)
当前配置使用的 SMBIOS 机型为 **`iMac20,2`**。这非常适合 10 代无核显 (F结尾) 搭配独立显卡的配置。
⚠️ **警告**: 请务必在使用前，使用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 生成属于你自己的三码（`SystemSerialNumber`, `MLB`, `SystemUUID`），以确保 iCloud、iMessage 和 FaceTime 正常工作。

### 3. Wi-Fi 和蓝牙驱动说明
该 EFI 的 `config.plist` 中同时注入了两套网卡驱动：
*   **Intel 网卡套件**: `AirportItlwm.kext`, `IntelBluetoothFirmware.kext`, `IntelBTPatcher.kext`, `BlueToolFixup.kext`。
*   **博通 (Broadcom) 网卡 OCLP 恢复套件 (macOS 14+)**: `IOSkywalkFamily.kext`, `IO80211FamilyLegacy.kext`, `AirPortBrcmNIC.kext`。

💡 **操作建议**: 
如果你使用的是主板自带的 Intel 网卡，请保持现状或禁用博通相关 kexts。
如果你更换了免驱的博通网卡 (如 BCM94360 配合 OCLP 打补丁)，请在 `config.plist` 的 `Kernel -> Add` 中**禁用**所有 Intel 相关的 kexts，以免引起内核冲突。

### 4. USB 接口定制
本 EFI 包含 `USBToolBox.kext` 和由它生成的 `UTBMap.kext`。由于各主板机箱的前置/后置接口连接情况可能不同，建议你在 Windows 或 macOS 下使用 [USBToolBox](https://github.com/USBToolBox/tool) 重新定制适合自己机箱的 `UTBMap.kext`，并替换 EFI 文件夹中的同名文件。

## 📦 包含的补丁 (Kexts & SSDTs)

### ACPI (SSDTs)
*   `SSDT-PLUG.aml` (注入 X86 CPU 电源管理)
*   `SSDT-EC-USBX-DESKTOP.aml` (修复嵌入式控制器和 USB 供电)
*   `SSDT-RTCAWAC.aml` (修复系统时钟 RTC 唤醒/AWAC 问题)
*   `SSDT-GPRW.aml` (搭配 ACPI Patch，修复 USB 设备导致的秒醒问题)

### Kexts (驱动)
*   `Lilu.kext` (全局核心依赖)
*   `VirtualSMC.kext` (传感器核心)
    *   `SMCProcessor.kext`
    *   `SMCSuperIO.kext`
*   `WhateverGreen.kext` (显卡修复)
*   `AppleALC.kext` (声卡修复)
*   `LucyRTL8125Ethernet.kext` (Realtek 2.5G 有线网卡)
*   `NVMeFix.kext` (NVMe 电源管理与兼容性修复)
*   `RestrictEvents.kext` (屏蔽内存警告和异常事件)
*   `HibernationFixup.kext` (修复休眠问题)
*   `XHCI-unsupported.kext` (非原生 USB 主控支持)

---
