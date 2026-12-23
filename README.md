# dell-g3-3950-co1.09
# Dell G3 3590 黑苹果（OpenCore）驱动指南

> 本指南基于一台实机运行中的配置整理（macOS 15.8.1 / OpenCore 1.0.6），
> 记录每个 kext 和 ACPI 补丁是干什么的、config 里改了哪些键、以及哪些功能已可用、哪些是坑。
> 整理日期：2026-12-23

---

## 1. 机器与系统概览

| 项目 | 规格 |
|---|---|
| 机型 | Dell G3 15 3590（9 代） |
| CPU | Intel Core i7-9750H（6 核 12 线程，2.6–4.5 GHz） |
| 核显 | Intel UHD Graphics 630（内屏 1920×1080 @144Hz，走核显） |
| 独显 | NVIDIA GeForce GTX 1660 Ti with Max-Q（Optimus，靠 NullMoth 驱动，接外屏） |
| 内存 | 16 GB DDR4 2666（2×8GB） |
| 存储 | Samsung SSD 870 EVO 250GB（SATA） |
| 有线网卡 | Realtek RTL8111/8168（10ec:8168，en0） |
| 无线网卡 | Intel AC 9462（**非原装**，后换的 Intel 卡） |
| 蓝牙 | Intel 蓝牙（USB 内建，HS14） |
| 声卡 | Realtek ALC295（HDEF = PciRoot(0x0)/Pci(0x1f,0x3)，CodecID 0x10EC0295） |
| 触摸板 | I2C HID（TPD0，VoodooI2C + VoodooI2CHID） |
| BIOS | 2.1.0（推荐版本） |
| macOS | 15.8.1 (24H32) Sequoia |
| 引导 | OpenCore 1.0.6（rel 版），SMBIOS **MacBookPro16,1** |
| 原始参考 | GitHub `Amin-0-1/hackintosh-Dell-g3-15-3590-`（OpCore-Simplify 生成后手工修改） |

---

## 2. EFI 目录结构

```
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── OpenCore.efi
    ├── config.plist
    ├── ACPI/        11 个 SSDT
    ├── Drivers/     HfsPlus.efi / OpenCanopy.efi / OpenRuntime.efi / ResetNvramEntry.efi
    ├── Kexts/       26 个 kext（Kernel.Add 共 32 条，含 PlugIns 子项）
    └── Resources/   字体 / 图片 / 标签（OpenCanopy 图形引导界面）
```

> 本机的引导 EFI **不在系统盘上**：Samsung 870 EVO 的 GPT 只有 APFS 分区，没有 EFI 分区，
> EFI 放在一个启动 U 盘上（MBR + FAT32，卷名 `1401`，路径 `/Volumes/1401/EFI`）。
> Dell 固件从非 ESP 的 FAT32 分区也能引导 `\EFI\BOOT\BOOTX64.EFI`，但**开机必须插着这个 U 盘**。
> 如果你的机器系统盘有正常 EFI 分区，把 `EFI/` 整个拷到 EFI 分区即可，不用 U 盘。

---

## 3. 驱动（kext）清单

全部 kext 都放在 `EFI/OC/Kexts/`，在 `Kernel → Add` 中登记，顺序即为加载顺序。
`Lilu.kext` 必须第一个，依赖 Lilu 的插件排在它后面。

### 3.1 核心 / 基础

| Kext | 版本 | 作用 |
|---|---|---|
| Lilu.kext | 1.7.3 | 内核 patch 基础框架，AppleALC / WhateverGreen / BrightnessKeys / SMCLightSensor 等都要靠它 |
| VirtualSMC.kext | 1.3.9 | 模拟 SMC 芯片，黑苹果必需（不用 FakeSMC 的新方案） |
| WhateverGreen.kext | 1.7.2 | 核显帧缓冲 / 背光 / 显示相关补丁（配合 ig-platform-id 与 `-igfxblt`） |
| AppleALC.kext | 1.9.9 | 声卡驱动，注入 layout-id 匹配 ALC295 |
| VerbStub.kext | 1.0.3 | ALC295 的 verb 补丁（layout 21 配套，`com.XPS.VerbStub`） |
| AMFIPass.kext | 1.4.1 | 部分绕过 AMFI，配合 `amfi=0x80` 让未签名 kext（NullMoth 显卡驱动）能加载 |
| RestrictEvents.kext | 1.1.7 | 屏蔽机型相关的限制 / 弹窗 / 更新提示 |
| ECEnabler.kext | 1.0.6 | 让电池驱动读取超长 EC 字段（大于 8 位的电池寄存器） |
| BrightnessKeys.kext | 1.0.4 | 让 F11/F12 亮度键可用 |

### 3.2 SMC 传感器（VirtualSMC 插件）

| Kext | 版本 | 作用 |
|---|---|---|
| SMCProcessor.kext | 1.3.9 | CPU 温度传感器 |
| SMCSuperIO.kext | 1.3.9 | 主板传感器（风扇 / 电压） |
| SMCBatteryManager.kext | 1.3.9 | 电池电量、循环次数、状态 |
| SMCDellSensors.kext | 1.3.9 | Dell 专用传感器（风扇转速） |
| SMCLightSensor.kext | 1.3.9 | 环境光传感器 |

### 3.3 网络 / 无线 / 蓝牙

| Kext | 版本 | 作用 |
|---|---|---|
| ForbiddenItlwm.kext | 0.8.0 | Intel 无线网卡（AC 9462）驱动，itlwm 分支。**需要配合 HeliPort 客户端手动连接/每次开机打开** |
| IntelBluetoothFirmware.kext | 2.5.4 | Intel 蓝牙固件上传 |
| BlueToolFixup.kext | 2.7.3 | 修复蓝牙在 macOS 12+ 的协议问题（必需） |
| BTLEAdvFixup.kext | 0.9.14 | BLE 广播修复（boot-arg `-btleadv`） |
| RealtekRTL8111.kext | 2.4.2 | 有线网卡（千兆，en0） |

### 3.4 输入 / 触摸板

| Kext | 版本 | 作用 |
|---|---|---|
| VoodooPS2Controller.kext | 2.3.8 | 自带 PS2 键盘 / 鼠标 / 触摸板插件（本机主要给内建键盘用；其 VoodooInput 子项禁用） |
| VoodooI2C.kext | 2.9.1 | I2C 总线（含 PlugIns：VoodooI2CServices、VoodooGPIO、VoodooInput） |
| VoodooI2CHID.kext | 1 | I2C HID 触摸板协议 |

> boot-arg `-vi2c-force-polling`：强制轮询模式，解决触摸板中断不触发的问题。

### 3.5 存储 / USB

| Kext | 版本 | 作用 |
|---|---|---|
| CtlnaAHCIPort.kext | 341.0.2 | SATA 控制器补丁 —— **本机 BIOS SATA 设为 RAID 模式时需要它**；改成 AHCI 就不需要 |
| USBToolBox.kext | 1.2.0 | USB 端口映射框架 |
| UTBDefault.kext | 1.0 | 端口映射注入（默认全开映射，未按本机裁剪） |
| XHCI-unsupported.kext | 0.9.2 | 让 AppleUSBXHCI 识别非原生 xHCI 控制器 |

### 3.6 不在 EFI 里的驱动：NVIDIA 独显（NullMoth）

GTX 1660 Ti 用的是第三方 **NullMoth 3.4.1**（`nvidia-macos-driver`），它不是 OC kext，而是直接安装到系统：

- `/Library/Extensions/`：`NVRM.kext`、`NVAccel.kext`、`NVRMFB.kext`、`NVRMAGDC.kext`、`NMTrustList.kext`
- `/Library/GPUBundles/NVMTLDriver.bundle`（Metal 驱动）
- 配套 boot-args：`nvfb=1 nvaccel=1 nvfbheads=4 gfxrst=4 -nvkmsnosmooth amfi=0x80 amfi_get_out_of_my_way=0x1`
- 安装方式：下载 `nullmoth-nvidia-3.4.1.tar.gz` 解包后跑官方 `install.sh`，然后重建 AuxKC 并重启。
- **重装系统后要重新安装**；升级 macOS 大版本前先确认驱动支持新系统。

> 内屏仍然由 UHD 630 驱动（Metal 3，144Hz）；独显负责 Metal 加速与外接显示器（HDMI / DP / Type-C）。
> 本机实测可在外屏（1920×1080）出画面。

---

## 4. ACPI 补丁（`EFI/OC/ACPI/`）

| SSDT | 作用 |
|---|---|
| SSDT-PLUG.aml | 开启原生 CPU 电源管理（XCPM，`plugin-type=1`） |
| SSDT-PNLF.aml | 背光设备 PNLF，配合 WhateverGreen 做亮度调节（含 F11/F12） |
| SSDT-EC.aml | 修正嵌入式控制器（EC）设备名，供 AppleACPIEC / 电池读取 |
| SSDT-USBX.aml | USB 供电属性（充电电流上限等） |
| SSDT-XOSI.aml | 伪装成 Windows：配合 `_OSI → XOSI` 重命名，让固件走 Windows 分支 |
| SSDT-GPI0.aml | I2C 触摸板的 GPIO 中断引脚（需配 `_STA → XSTA` 重命名） |
| SSDT-ALSD.aml | 环境光传感器相关 |
| SSDT-MCHC.aml | 补 MCHC 内存控制器设备 |
| SSDT-PMC.aml | 补 PMC（AppleIntelPCHPMC），NVRAM / 休眠相关 |
| SSDT-RTCAWAC.aml | RTC 唤醒修复 |
| SSDT-BUS0.aml | I2C 触摸板 / 总线相关修复 |

`ACPI → Patch` 里有 5 条重命名，**顺序不能乱**：

| 重命名 | 说明 |
|---|---|
| `_STA → XSTA`（ALSD 附近，`00 14 14 _STA`） | 给 SSDT-ALSD 让位，阻止原 ACPI 的 ALSD 生效 |
| `_STA → XSTA`（GPI0 附近，`_STA 00 A0 0A 93 47`） | 同上，给 SSDT-GPI0 让位 |
| `PNLF → XNLF` | 避免与 SSDT-PNLF 的 PNLF 冲突 |
| `OSID → XSID` | 必须放在 `_OSI → XOSI` 之前 |
| `_OSI → XOSI` | 配合 SSDT-XOSI（Windows 判定） |

---

## 5. config.plist 关键配置

### 5.1 DeviceProperties（设备属性）

```text
PciRoot(0x0)/Pci(0x1f,0x3)      ← 声卡 HDEF
  layout-id       = <data>15000000</data>   (十六进制 0x15 = 21)
  alc-delay       = 1000

PciRoot(0x0)/Pci(0x2,0x0)       ← 核显 iGPU
  AAPL,ig-platform-id      = 0900a53e   (0x3EA50009)
  framebuffer-fbmem        = 00009000   (9 MB)
  framebuffer-stolenmem    = 00003001   (19 MB)
  framebuffer-patch-enable = 01000000
```

要点 / 踩过的坑：

- **值必须是 `<data>`（4 字节小端）**，写成 `<integer>21</integer>` OpenCore 会静默忽略，
  `plutil -lint` 和 `ocvalidate` 都不会报错，表现就是「改了 config、重启了、还是没声」。
- 不要同时写 `alc-layout-id`：它的优先级高于 `layout-id`，会把你设的 layout 覆盖掉。
- **ALC295 可用 layout（AppleALC 1.9.9）**：1 / 3 / 11 / 13 / 14 / 15 / **21** / 22 / 23 / 24 / 28 / 33 / 69 / 75 / 77。
  本机实测 **21**（+ `VerbStub.kext` + `alc-delay=1000` + `alc-verbs=1`）出声；
  若无声按 **13 → 75 → 77** 依次换（Dell 系布局），只改一个数字。
- layout 14 是 Asus UX430UA 的引脚布局，设备都在、音量正常、`afplay` 也返回 0，但就是没声 —— 别在这上面浪费时间。

### 5.2 NVRAM boot-args

```text
-v debug=0x100 keepsyms=1 -igfxblt -btleadv -vi2c-force-polling \
nvfb=1 nvaccel=1 nvfbheads=4 -nvkmsnosmooth \
amfi_get_out_of_my_way=0x1 amfi=0x80 ipc_control_port_options=0 \
gfxrst=4 alc-verbs=1
```

| 参数 | 作用 |
|---|---|
| `-v` | 啰嗦模式（能看到引导日志；调好后可去掉） |
| `debug=0x100 keepsyms=1` | panic 时不自动重启 + 保留内核符号，方便排查 |
| `-igfxblt` | 核显内屏背光修复（内屏亮度相关） |
| `-btleadv` | BLE 广播修复，对应 BTLEAdvFixup |
| `-vi2c-force-polling` | VoodooI2C 强制轮询（触摸板） |
| `nvfb=1 nvaccel=1 nvfbheads=4 gfxrst=4 -nvkmsnosmooth` | NullMoth 独显：帧缓冲 / 加速 / 4 个显示头 / 显卡复位 / 关闭平滑显示 |
| `amfi=0x80` + `amfi_get_out_of_my_way=0x1` | 放行未签名 kext（NullMoth 必需） |
| `ipc_control_port_options=0` | 兼容旧版 IPC 控制（Boost / 权限相关问题） |
| `alc-verbs=1` | 让 VerbStub 生效（ALC295 verb 补丁） |

`csr-active-config = <data>430a0000</data>`（0x0A43）：部分关闭 SIP（允许未签名 kext 加载）。

### 5.3 PlatformInfo（SMBIOS）

```
SystemProductName = MacBookPro16,1
SystemSerialNumber / MLB / SystemUUID / ROM = 本机生成的值
Automatic = True, UpdateSMBIOSMode = Custom
```

> ⚠️ **把 EFI 分享给别人的时候，一定要让对方用 GenSMBIOS / OpenCore Configurator 重新生成一套
> Serial / MLB / UUID / ROM**，不要直接用本机的值 —— 同一个序列号在多台机器上会互相冲突
> （iCloud / Apple ID / 激活都有问题）。本指南已隐去本机序列号，config.plist 里请自备。

### 5.4 Quirks / Misc 关键项

```text
Kernel → Quirks:  AppleXcpmCfgLock, CustomSMBIOSGuid, DisableIoMapper,
                  DisableLinkeditJettison, PanicNoKextDump, PowerTimeoutKernelPanic,
                  SetApfsTrimTimeout = -1
Booter → Quirks:  AvoidRuntimeDefrag, DevirtualiseMmio, EnableSafeModeSlide,
                  EnableWriteUnprotector, FixupAppleEfiImages, ProtectUefiServices,
                  ProvideCustomSlide, ResizeAppleGpuBars = -1, SetupVirtualMap,
                  SyncRuntimePermissions
UEFI   → Quirks:  EnableVectorAcceleration, ReleaseUsbOwnership,
                  RequestBootVarRouting, ResizeGpuBars = -1
UEFI   → Drivers: HfsPlus.efi, OpenCanopy.efi, OpenRuntime.efi, ResetNvramEntry.efi
Misc → Security:  SecureBootModel = Disabled, DmgLoading = Signed, Vault = Optional
Misc → Boot:      Timeout = 5, ShowPicker = True, PickerMode = External,
                  PickerAttributes = 17, HideAuxiliary = True
```

---

## 6. 功能状态

### ✅ 可用（实测）

- 核显 UHD 630 加速（Metal 3）+ 内屏 1920×1080 @144Hz
- 亮度调节 + F11/F12 亮度键
- 声卡：内建扬声器 + 耳机（layout 21 + VerbStub）
- 触摸板（I2C，多点手势）、内建键盘
- 有线上网（RTL8111）、Wi-Fi（ForbiddenItlwm + HeliPort）、蓝牙
- 电池电量 / 循环次数、CPU 温度与电源管理
- 重启、关机
- NVIDIA GTX 1660 Ti 独显 Metal 加速 + 外接显示器（NullMoth）

### ⚠️ 有局限 / 未完全可用

- **内建麦克风**：原仓库说明 Dell Smart Sound 架构下不支持；系统里能看到「内建输入」，
  但没验证过录音是否真的正常 —— 需要麦克风请外接 USB 声卡/耳机。
- **睡眠 / 休眠**：不可用（`HibernateMode = None`），合盖/睡眠可能黑屏不醒，建议在
  「系统设置 → 电池/显示器」里关掉自动睡眠，手动不休眠。
- **USB 3.0（SS 端口）**：当前只有 15 个 USB2 端口（HS），没有超速端口映射，
  U 盘/移动硬盘最高只跑到 480 Mb/s；要修需用 USBToolBox 按本机重新做端口映射。
- **无线网卡**：Intel 卡靠 itlwm 而不是原生 Airport，每次开机要在 HeliPort 里手动连接。
- **系统更新**：**不要直接 OTA 升级大版本**（原仓库明确提醒升完会无限重启）。
  小版本更新前也先备份 EFI 并确认 OC / kext / NullMoth 支持。
- **独显驱动不在 EFI 里**：重装系统、抹盘后要重新装 NullMoth，否则独显和外接显示器不可用。
- 本机引导依赖 U 盘（见 §2）；如果 U 盘丢了开不了机，EFI 记得备份一份到云盘。

---

## 7. 给想装同款的朋友：大致步骤

1. **BIOS（2.1.0）**：Secure Boot 关（Secure Boot Mode 设 Disabled/Audit）、VT-x 开、VT-d 关、
   CFG Lock 关（或靠 `AppleXcpmCfgLock` 绕过）、Fast Boot 关。
   SATA Operation：设 **AHCI** 最省事；若保持 Dell 默认的 **RAID**，必须带 `CtlnaAHCIPort.kext`。
   具体界面参考原仓库的 BIOS 设置视频。
2. **安装 macOS**：用同款 EFI 制作安装 U 盘（或先装到移动硬盘），装完把 EFI 放到能引导的地方
   （优先硬盘 EFI 分区；本机是放在启动 U 盘上）。
3. **换 SMBIOS**：装好后第一件事是生成自己的一套 Serial / MLB / UUID / ROM。
4. **装 NullMoth 独显驱动**（需要独显/外接屏时）：`install.sh` → 重建 AuxKC → 重启，
   并在「隐私与安全性」里允许扩展（如提示）。
5. **Wi-Fi**：装 HeliPort（OpenIntelWireless/HeliPort releases），打开后在菜单栏连接。
6. **声卡无声**：按 §5.1 检查 `layout-id` 是否写成 `<data>`、是否删了 `alc-layout-id`，
   然后换 13 / 75 / 77 试。

---

## 8. 参考链接

- 机型 EFI 来源：https://github.com/Amin-0-1/hackintosh-Dell-g3-15-3590-
- EFI 生成工具：https://github.com/lzhoang2801/OpCore-Simplify
- 声卡 / 补丁工具：https://github.com/acidanthera/AppleALC
- NullMoth NVIDIA 驱动：https://github.com/nullmoth/nvidia-macos-driver
- HeliPort（Intel 无线客户端）：https://github.com/OpenIntelWireless/HeliPort
- Smbios 生成：https://github.com/corpnewt/GenSMBIOS

---

*本指南由实机配置导出整理：EFI 位于 `~/Desktop/EFI`（与启动 U 盘 `/Volumes/1401/EFI` 内容一致），
整理时间 2026-12-23。*
