# 安装场景指南 — 选择你的情况

适用于 **骁龙 8 Gen 5 / 8 Elite Gen 5** 设备的假回锁 + Superfastboot BDS。

📦 [Releases 下载](https://github.com/1vivy/gbl_root_canoe/releases)
- `magisk_module.zip` → 模块路径（场景 4）
- `toolkit_linux.zip` / `toolkit_windows.zip` → 电脑端路径（场景 1、2、3、5、6）

**各路径的 ABL 配对来源：** 全新独立安装 → 你提供的镜像 · chainload 迁移 → 你提供的镜像 · 刷机包 → 固件包目录 · KSU 模块 → 设备端（OTA 后写入非活动槽位） · 第三方 ROM → 设备端非活动槽位（`--slot inactive`）

🧩 带漏洞 ABL 获取：[roms.danielspringer.at](https://roms.danielspringer.at/) → 你的机型 → 选择 16.0.5.7xx 或更低版本 → 下载镜像并取其中的 `abl`（这些版本通常带漏洞）。

## 硬性要求（所有路径）

- 仅限骁龙 8 Gen 5（SM8845）/ 8 Elite Gen 5（SM8850）
- 内核允许写入 `abl` 与 `efisp` — Baseband Guard 会拦截（据称 WildKernel 现在不再拦截）
- `abl` 分区必须是带 GBL 漏洞的版本（每个场景会说明）

## 警告

- ⚠️ **模式 1（假锁定）**：init 校验的分区必须保持 AVB 开启；硬件回锁状态下绝不要修改 `dtbo`。
- ⚠️ 凡指南要求**格式化 data** 都不是可选项：锁定/解锁 TEE 视图一旦发生切换，现有数据将无法读取。
- ⚠️ 每次 OTA 或刷固件后，通过模块 WebUI 重新刷写，让修补后的 ABL 跟上新固件：槽位上的带漏洞 ABL 会链式加载修补过的**最新** ABL，两者必须保持一致。
- ⚠️ 不得用于开挂。TEE 仍会暴露设备真实身份 — 滥用会导致设备被拉黑。
- ❌ 绝不要在这些设备上使用 `fastboot boot <镜像>`（临时启动）— 会变砖。

> ℹ️ 电脑端安装时可直接指定启动模式：`canoe_stage --mode 0|1|2`。不指定时记录默认为模式 1（假锁定）。

---

## 1. 全新安装（独立路径，镜像由你提供）

不用固件包，不用模块。所有镜像都由你提供，绝不会用到意外的镜像。

需要准备（全部来自 [roms.danielspringer.at](https://roms.danielspringer.at/) → 你的机型）：
- **当前固件**的原厂 `abl.img` + `vbmeta.img`（从它的 OTA 包中提取 — 必须来自**同一个**版本）
- 带 GBL 漏洞的 `abl.img` — 从 16.0.5.7xx 或更低版本中提取

步骤（电脑 + 任意带 ADB 的第三方 Recovery，如 [OrangeFox](https://orangefox.download/)）：

1. 解压 `toolkit_linux.zip` / `toolkit_windows.zip`。
2. 进入第三方 Recovery，开启 ADB。
3. 运行：
   ```bash
   ./canoe_prep_device.sh --abl stock_abl.img --vbmeta stock_vbmeta.img
   ```
   （Windows 用 `canoe_prep_device.bat` — 两个参数必须**同时**给出。）
4. 运行：
   ```bash
   ./canoe_stage.sh
   ```
   先快照全部内容，备份 efisp，写入 BDS，逐字节校验，任何失败都会回滚。可选 `--mode 0|1|2`。
5. 仅当 prep 报告源 ABL 不带 GBL 漏洞时（较新固件），在 fastbootd 下执行：
   ```bash
   fastboot flash abl <带漏洞>.img
   ```
6. 最后一步在 Recovery 里格式化 data（默认模式 1 需要；如果你用 `--mode 0` 安装则可跳过），然后重启。开机出现白色警告文字时按**音量上**进入 BDS 菜单。

> ⚠️ 原厂配对必须来自**同一个**版本 — 拿带漏洞的旧版 `abl.img` 配当前的 `vbmeta.img`，正是配对参数保护机制所拒绝的不匹配。

---

## 2. 从 gbl-chainload 迁移

你的槽位已经在运行**带漏洞（降级过的）ABL** — 这是 chainload 的前置条件，你的 OTA/刷机流程已经处理了 abl 分区。

唯一的坑：设备上的 `abl` 分区**已与当前固件不匹配** — 任何东西都不能从它派生启动链。所以和上面的全新安装一样，由你提供镜像。

步骤（电脑 + 任意带 ADB 的第三方 Recovery，如 [OrangeFox](https://orangefox.download/)）：

1. 从 Releases 解压 `toolkit_linux.zip` / `toolkit_windows.zip`。
2. 准备与当前固件**完全一致**的原厂 `abl.img` + `vbmeta.img`（从完整 OTA 包中提取）。
3. 进入第三方 Recovery，开启 ADB。
4. 运行：
   ```bash
   ./canoe_prep_device.sh --abl stock_abl.img --vbmeta stock_vbmeta.img
   ```
   （Windows 用 `canoe_prep_device.bat` — 两个参数必须**同时**给出。）
5. 运行：
   ```bash
   ./canoe_stage.sh
   ```
   安装 persist 目录树 + BDS（先备份 chainload 的加载器），带校验和回滚。
   之前在 chainload 用模式 0 或 2？在这里指定：`./canoe_stage.sh --mode 0`（或 `2`）。否则记录默认为模式 1。
6. 重启。开机出现白色警告文字时按**音量上**进入 BDS 菜单。永远不需要刷 ABL — 你的槽位已带漏洞。

> ⚠️ 迁移时**不要**用 KSU 模块的首次安装（音量上）：它会从设备上已降级的 ABL 派生，产生不匹配的配对。

> ℹ️ chainload 模式 1 → canoe 模式 1，TEE 视图一致：无需格式化，无变化。切换到不同模式会导致视图切换，必须格式化。

> ℹ️ 之后可以刷入模块并选音量下（否）：只安装用于 OTA 保留的 WebUI，不写启动链。

---

## 3. 使用 RegionalHybrid / Super Flasher 安装

固件包：[roms.danielspringer.at](https://roms.danielspringer.at/)（你的机型 → Super Flashers / Hybrid Flashers）。部分第三方 ROM 也是以 flasher 包形式发布的 — 同样走这条路径。

还需要：
- 第三方 Recovery 镜像（[OrangeFox](https://orangefox.download/)）
- 带 GBL 漏洞的 `abl.img`（见本页开头）

1. 电脑上解压固件包和工具包。
2. 准备固件包（无需连接设备）：
   ```bash
   ./canoe_prep.sh --pkg <固件包目录> --recovery <orangefox>.img --abl <带漏洞>.img --in-place
   ```
   （Windows 用 `canoe_prep.bat`，参数相同。）
   这会把固件包官方 recovery 的 vbmeta 移植到你的第三方 Recovery 上 — 因为刷机脚本会往**两个**槽位都写 recovery — 并替换带漏洞的 ABL。原文件保留为 `*.canoe-orig`。
3. 原样运行固件包自带的刷机脚本：
   ```bash
   Super_Flasher.sh    # Windows 用 Super_Flasher.bat
   ```
   两个阶段：bootloader fastboot 先刷 boot 镜像，然后手机重启进 fastbootd（在手机上确认后按回车继续），由它刷写 bootchain 镜像 — 包括替换进去的带漏洞 ABL，写入**两个**槽位 — 以及 HLOS 镜像。当脚本问 "Do you want to wipe data?" 时，回答 **Y** — 这个提示是照着原厂 recovery 写的；回答 Y 同时也让脚本不会把手机重启进 Android。
4. 点一下 **enable adb** — 就是 OrangeFox fastbootd 界面上的那个按钮。就停在这里；这个环境本身就有 root 的 adb shell，所以整条路径不需要多余的重启。（擦除问题误答了 N 被重启进 Android？也没关系 — BDS 只有在你 stage 之后才存在；进 Recovery 继续即可。）
5. 电脑端运行：
   ```bash
   ./canoe_stage.sh
   ```
   安装 persist 目录树 + BDS，带校验和回滚。可选 `--mode 0|1|2`。
6. 如果需要清除数据（默认模式 1 会切换 TEE 视图）：`adb reboot recovery`，在 OrangeFox 里格式化 data，然后重启。否则直接重启。白色警告文字按**音量上** = BDS 菜单。

> ⚠️ 刷机脚本会写**两个**槽位 — 先备份。

> ℹ️ 以后有新固件包时，同样的流程就是升级路径。

---

## 4. KSU 模块（webmodule）路径

要求：已解锁 BL，并安装 [KernelSU](https://github.com/tiann/KernelSU)（Magisk/APatch 也可以）。

1. 在 KernelSU 中刷入 `magisk_module.zip`（"Fake BL EFISP / 假回锁"）。音量键是唯一输入方式：
   - 语言：**音量上 中文 / 音量下 English**
   - 额外修补：**音量下 = 跳过**（推荐）。若启用"移除 super 验证"：之后**绝不能**修改 `system` / `system_dlkm` / `vendor`。
   - "是否第一次安装？" → **音量上（是）**
2. 如果提示当前 ABL 没有 GBL 漏洞：**音量上** = 自动从仓库下载带漏洞的旧版签名 ABL 并降级 `abl` 分区。
3. 重启到 Recovery → **格式化 data**（必须 — 假锁定视图读不了解锁状态下写入的数据）。首次启动可能崩溃一次 — 重试即可。
4. 再次刷入同一个模块 → **音量下（否）**（只装模块 + WebUI）。重启。

**WebUI**（KernelSU 管理器 → 模块 → WebUI）：
- **每次** OTA 后：打开 WebUI 重新刷写以保留 BL 版本（若新 ABL 仍带漏洞则跳过 BL 刷写，否则写入另一个槽位）。
- 保持 **Update efisp** 开启 — 尤其是大版本升级 — 否则可能卡在开机第一屏。
- 模式切换：`0` = 真实解锁 · `1` = 假锁定（默认） · `2` = 仅 TrustZone — 为更好的兼容性而生（基本就是给第三方 ROM 的）。

---

## 5. 全新第三方 ROM（用 ROM 自带 Recovery — 不需要 OrangeFox）

典型 ROM 流程：fastboot 刷入 boot 镜像 → 重启到 ROM 的 Recovery → `adb sideload rom.zip`。sideload 写入的是**另一个（非活动）槽位** — 该槽位现在有 ROM 的最新 ABL。直接在这里安装 canoe：

1. 按 ROM 自己的说明 sideload。**先不要**重启进系统，留在 Recovery 里。
2. 在 Recovery 里开启 ADB。
3. 电脑上在解压的工具包目录运行：
   ```bash
   ./canoe_prep_device.sh --slot inactive
   ./canoe_stage.sh
   ```
   （Windows 用 `.bat`。）可选 `--mode 0|1|2`。
4. 看 prep 输出：如果提示 ABL 不带 GBL 漏洞 → 切到 fastbootd 执行：
   ```bash
   fastboot flash abl <带漏洞>.img
   ```
   （带漏洞 ABL 来源见本页开头。）否则跳过。
5. 最后一步：在 Recovery 里格式化 data — 无论如何都需要（全新刷 ROM，或模式 1 的 TEE 视图切换）。然后重启。白色警告文字按**音量上** = BDS 菜单；默认模式 1。

> ⚠️ **此流程尚未测试**：它假定第三方 ROM 的 Recovery 提供足够的 ADB 权限并能挂载 persist。

> ❌ `--slot inactive` 在这里是**必须的**：手机重启前，刚写入的槽位仍是非活动槽位，默认拉取会读到**旧**槽位，配对错误的固件。

> ℹ️ 如果 ROM 的 Recovery 拒绝脚本运行：`fastboot flash recovery orangefox.img`，在那里运行这两条命令，重启前把 ROM 自带的 recovery 刷回。

---

## 6. 锁定 BL + 临时 root（目标：解锁）

1. 获取临时 root，并确保 `adb shell` 有 root 权限。
2. 在解压的工具包目录运行：
   ```bash
   ./canoe_prep_device.sh
   ./canoe_stage.sh --mode 1
   ```
   （Windows 用 `.bat`。配对从正在运行的原厂固件拉取，始终一致。）
3. 看 prep 输出：如果提示 ABL 不带 GBL 漏洞 → 用 root 把带漏洞的 ABL dd 到**两个**槽位（`abl_a` 与 `abl_b`）。只有 anti-rollback 版本允许时才能启动 — 不确定就先停下来问。

然后选择：

**A — 零清除福利（模式 1）** ⭐ 推荐

你已经用 `--mode 1` 装好了：重启。完事。
手机保持硬件锁定，且对外呈现的也是锁定 — 状态一致，数据原样保留。root、模块、自定义都能用；真正的解锁变得不再必要。

**B — 传统真解锁（模式 0 + 格式化）**

1. 改用 `--mode 0` 安装。
2. 进入 Superfastboot（白色警告文字按**音量上**）。
3. `fastboot flashing unlock` — Superfastboot 的解锁本身**不会**清除数据。
4. 重启到 Recovery → 格式化 data（TEE 视图真的切换了，旧数据无法读取）。

> ℹ️ 临时 root 重启后失效；canoe 安装是永久的。
