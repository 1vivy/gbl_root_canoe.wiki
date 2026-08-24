# GBL Root Canoe

Inject custom EFI via the GBL exploit with BDS Modes 0/1/2 on Snapdragon 8 Gen 5 (SM8845) / 8 Elite Gen 5 (SM8850); hardware re-lock remains a separate, non-BDS operation.

This project requires an already unlocked bootloader or the ability to "jailbreak" for temporary root access. If you are a beginner, do not use this project yourself; find a flashing service.

This project must NOT be used for cheating. Hiding BL state is useless — TEE still exposes the real device identity, which can cause device blacklisting, and the device TEE keys cannot be replaced like TrickyStore.

本项目需要已解锁 BL，或能够"越狱"获取临时 root。小白请勿自行操作，建议找代刷。本项目不得用于开挂：TEE 依旧会提供设备真实身份，会导致设备被拉黑。

## Start here / 从这里开始

- **[Install Paths](Install-Paths)** — pick your scenario: chainload switch, Super Flasher/RegionalHybrid, KSU module, custom ROM, or locked-BL temp root
- **[安装场景指南](安装场景-Install-Paths)** — 五种安装情况的中文指南（chainload 迁移、Super Flasher、KSU 模块、第三方 ROM、锁定 BL 临时 root）

## Technical reference (English)

- **[Install](Install)** — boot flow, sidecars, install methods, staging guarantees, preferred modes, safeguards
- **[Usage](Usage)** — Superfastboot command reference
- **[OTA](OTA)** — update security warnings, anti-rollback fuse risk (中英双语)
- **[Uninstall](Uninstall)** — erase efisp, restore unlocked state
- **[Build](Build)** — build the toolkits and module from source; what `patch_abl` rewrites
- **[Contribute](Contribute)** / **[Contributors](Contributors)**

## 中文技术文档

- **[安装指南](Install-安装)** — 启动流程、sidecar、安装方式、staging 保证、首选模式、安全机制
- **[使用说明](使用说明-Usage)** — Superfastboot 命令参考
- **[卸载](卸载-Uninstall)** — 擦除 efisp，恢复解锁状态
- **[构建](构建-Build)** — 从源码构建工具包与模块
- **[贡献](贡献-Contribute)** / **[贡献者](贡献者-Contributors)**

## Use cases / 使用场景

- **Banking apps with strong detection / 银行类强检测软件** — root does not reduce device security, but unverified modules/modified ROMs absolutely will.
- **Netflix** — plays normally; dumping is impossible, all video processing stays inside the TEE.
- **Gaming / 游戏** — no 1-day bans from reports, but do NOT cheat; too many reports still blacklist the device.

## Links

[Repository](https://github.com/1vivy/gbl_root_canoe) · [Releases](https://github.com/1vivy/gbl_root_canoe/releases) · Vulnerable ABLs: [roms.danielspringer.at](https://roms.danielspringer.at/) → device → 16.0.5.7xx-or-below version

Forked from and reconciled with [superturtlee/gbl_root_canoe](https://github.com/superturtlee/gbl_root_canoe); original authors credited on the [Contributors](Contributors) page.
