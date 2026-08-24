# Install Paths — pick your scenario

Fake-locked bootloader + Superfastboot BDS for **Snapdragon 8 Gen 5 / 8 Elite Gen 5** devices.

📦 [Releases](https://github.com/1vivy/gbl_root_canoe/releases)
- `magisk_module.zip` → the module path (scenario 4)
- `toolkit_linux.zip` / `toolkit_windows.zip` → the PC paths (scenarios 1, 2, 3, 5 & 6)

**How each path sources its ABL pair:** fresh standalone → images you provide · chainload switch → images you provide · flasher packages → the package dir · KSU module → on-device (inactive slot after OTA) · custom ROM → on-device inactive slot (`--slot inactive`)

🧩 Vulnerable ABLs: [roms.danielspringer.at](https://roms.danielspringer.at/) → your device → a 16.0.5.7xx-or-below version → download the image, take its `abl` (those builds are typically vulnerable).

## Hard requirements (every path)

- Snapdragon 8 Gen 5 (SM8845) / 8 Elite Gen 5 (SM8850) **only**
- A kernel that permits writes to `abl` and `efisp` — Baseband Guard blocks them (WildKernel reportedly no longer does)
- A GBL-vulnerable ABL on the `abl` partition (each scenario says how)

## Warnings

- ⚠️ **Mode 1 (fake locked):** keep AVB enabled on init-verified partitions, and never modify `dtbo` while hardware-relocked.
- ⚠️ Whenever a guide says **format data** it is NOT optional: a flip between the locked and unlocked TEE view makes existing data unreadable.
- ⚠️ After every OTA or firmware flash, re-flash via the module WebUI so the patched ABL tracks the new firmware: the on-slot vulnerable ABL chainloads the patched **latest** ABL, and the two must stay consistent.
- ⚠️ Not for cheating. The TEE still exposes the real device identity — abuse gets the device blacklisted.
- ❌ NEVER `fastboot boot <image>` (temp-booting) on these devices — it bricks them.

> ℹ️ PC installs can set the boot mode at install time: `canoe_stage --mode 0|1|2`. Without it the record defaults to Mode 1 (fake locked).

---

## 1. Fresh install (standalone, images you provide)

No firmware package, no module. You supply every image, so nothing unexpected is ever used.

You need (all from [roms.danielspringer.at](https://roms.danielspringer.at/) → your device):
- STOCK `abl.img` + `vbmeta.img` of your CURRENT firmware (from its OTA package — both from the SAME build)
- a GBL-vulnerable `abl.img` — from a 16.0.5.7xx-or-below version

Steps (PC + any custom recovery with ADB, e.g. [OrangeFox](https://orangefox.download/)):

1. Extract `toolkit_linux.zip` / `toolkit_windows.zip`.
2. Boot the custom recovery, enable ADB.
3. Run:
   ```bash
   ./canoe_prep_device.sh --abl stock_abl.img --vbmeta stock_vbmeta.img
   ```
   (Windows: `canoe_prep_device.bat` — BOTH flags together, never just one.)
4. Run:
   ```bash
   ./canoe_stage.sh
   ```
   Snapshots everything, backs up efisp, writes the BDS, verifies byte-for-byte, rolls back on any failure. Optional: `--mode 0|1|2`.
5. Only if prep reported the source ABL lacks the GBL vulnerability (newer firmware), from fastbootd:
   ```bash
   fastboot flash abl <vulnerable>.img
   ```
6. Last step in the recovery: format data (required for the default Mode 1; skip it if you installed with `--mode 0`), then reboot. Press **Vol+** at the white warning text to enter the BDS menu.

> ⚠️ The stock pair must come from the SAME build — a vulnerable older `abl.img` plus your current `vbmeta.img` is exactly the mismatch the paired-flags guard rejects.

---

## 2. Switching over from gbl-chainload

Your slots already carry **GBL-vulnerable (downgraded) ABLs** — that was a chainload prerequisite, and your OTA/flash flow already accounts for the `abl` partition.

The one trap: your on-device `abl` partition **no longer matches** your installed firmware — nothing may derive the boot chain from it. So you provide the images, exactly like the fresh install above.

Steps (PC + any custom recovery with ADB, e.g. [OrangeFox](https://orangefox.download/)):

1. Extract `toolkit_linux.zip` / `toolkit_windows.zip` from Releases.
2. Get the STOCK `abl.img` + `vbmeta.img` of the EXACT firmware currently installed (from its full OTA package).
3. Boot the custom recovery, enable ADB.
4. Run:
   ```bash
   ./canoe_prep_device.sh --abl stock_abl.img --vbmeta stock_vbmeta.img
   ```
   (Windows: `canoe_prep_device.bat` — BOTH flags together, always, never just one.)
5. Run:
   ```bash
   ./canoe_stage.sh
   ```
   Installs the persist tree + BDS (backing up chainload's loader first), verified, with rollback.
   Ran chainload in mode 0 or 2? Say so: `./canoe_stage.sh --mode 0` (or `2`). Otherwise the record defaults to Mode 1.
6. Reboot. Press **Vol+** at the white warning text to enter the BDS menu. No ABL flash is ever needed — your slots are already vulnerable.

> ⚠️ Do NOT use the KSU module's first-time (Vol+) install to switch: it derives from the on-device downgraded ABL and produces a mismatched pair.

> ℹ️ Chainload mode 1 → canoe Mode 1 keeps the same locked TEE view: no wipe, nothing changes. Switching to a different mode flips the view and forces a format.

> ℹ️ Afterwards you may flash the module and choose Vol- (NO): that adds only the WebUI for OTA retention — no boot-chain writes.

---

## 3. Install with a RegionalHybrid / Super Flasher package

Packages: [roms.danielspringer.at](https://roms.danielspringer.at/) (your device → Super Flashers / Hybrid Flashers). Some custom ROMs ship as flasher packages too — same path.

You also need:
- a custom recovery image ([OrangeFox](https://orangefox.download/))
- a GBL-vulnerable `abl.img` (see the header of this page)

1. Extract the firmware package and the toolkit on the PC.
2. Prepare the package (no device needed):
   ```bash
   ./canoe_prep.sh --pkg <package_dir> --recovery <orangefox>.img --abl <vulnerable>.img --in-place
   ```
   (Windows: `canoe_prep.bat`, same options.)
   This grafts the package's official recovery-vbmeta onto your custom recovery — because the flasher writes recovery to BOTH slots — and substitutes the vulnerable ABL. Originals are kept as `*.canoe-orig`.
3. Run the package's OWN flasher, unchanged:
   ```bash
   Super_Flasher.sh    # or Super_Flasher.bat on Windows
   ```
   Two stages: bootloader fastboot writes the boot images, then the phone reboots into fastbootd (confirm on the phone, press Enter) which writes the bootchain images — including the substituted vulnerable ABL, to BOTH slots — and the HLOS images. When it asks "Do you want to wipe data?", answer **Y** — that prompt was written for the stock recovery, and Y also stops the script rebooting the phone into Android.
4. Tap **enable adb** — the button right there in OrangeFox's fastbootd screen. Stay there; that environment already has a root adb shell, which is why this whole path needs no extra reboot. (Answered N by mistake at the wipe prompt and it rebooted into Android? No harm — the BDS only exists once you stage it; boot the recovery and continue.)
5. From the PC:
   ```bash
   ./canoe_stage.sh
   ```
   Installs the persist tree + BDS, verified, with rollback. Optional: `--mode 0|1|2`.
6. If a wipe is needed (the default Mode 1 flips the TEE view): `adb reboot recovery`, format data in OrangeFox, then reboot. Otherwise just reboot. **Vol+** at the white warning text = BDS menu.

> ⚠️ The package flasher writes BOTH slots — back up first.

> ℹ️ The same flow is the update path when a newer firmware package drops.

---

## 4. KSU module (webmodule)

Needs: unlocked bootloader and [KernelSU](https://github.com/tiann/KernelSU) (Magisk/APatch also work).

1. Flash `magisk_module.zip` ("Fake BL EFISP / 假回锁") in KernelSU. The volume keys are the only input:
   - Language: **Vol+ 中文 / Vol- English**
   - Extra patches: **Vol- = skip** (recommended). If you enable "remove super verification": NEVER modify `system` / `system_dlkm` / `vendor` afterwards.
   - "First time?" → **Vol+ YES**
2. If it reports your ABL lacks the GBL vulnerability: **Vol+** = download a signed older ABL from the repo and downgrade the `abl` partition automatically.
3. Reboot to recovery → **FORMAT DATA** (mandatory — the fake-locked view cannot read data written while unlocked). The first boot may crash once — just retry.
4. Flash the SAME module again → **Vol- NO** (module + WebUI only). Reboot.

**WebUI** (KernelSU manager → module → WebUI):
- After **every** OTA: open the WebUI and flash again to retain the BL version (skips the BL flash if the new ABL is still vulnerable; otherwise writes it to the other slot).
- Keep **Update efisp** ON — especially for major upgrades — or the phone can hang on the first boot screen.
- Mode switch: `0` = honest unlocked · `1` = fake locked (default) · `2` = TrustZone-only — made for greater compatibility (basically custom ROMs).

---

## 5. Fresh custom ROM (ROM's own recovery — no OrangeFox needed)

Typical ROM flow: fastboot-flash the boot images → reboot to the ROM's recovery → `adb sideload rom.zip`. The sideload writes the OTHER (inactive) slot — so that slot now carries the ROM's latest ABL. Install canoe right there:

1. Sideload the ROM per its own instructions. Stay in the recovery — do **not** reboot to system yet.
2. In the recovery, enable ADB.
3. From the extracted toolkit on the PC:
   ```bash
   ./canoe_prep_device.sh --slot inactive
   ./canoe_stage.sh
   ```
   (Windows: the `.bat` files.) Optional: `--mode 0|1|2`.
4. Read the prep output: if it says the ABL lacks the GBL vulnerability → switch to fastbootd and:
   ```bash
   fastboot flash abl <vulnerable>.img
   ```
   (vulnerable ABL source: see the header of this page). Otherwise skip this step.
5. Last step: format data in the recovery — you need it either way (fresh ROM flash, or the Mode 1 TEE switch). Then reboot. **Vol+** at the white warning text = BDS menu; default Mode 1.

> ⚠️ **This workflow is NOT tested yet**: it presumes the custom ROM's recovery grants sufficient ADB access and mounts persist.

> ❌ `--slot inactive` is **mandatory** here: until the phone reboots, the freshly written slot is still the inactive one, and the default pull would read the OLD slot and pair the wrong firmware.

> ℹ️ If the ROM's recovery refuses the scripts: `fastboot flash recovery orangefox.img`, run the two commands there, then flash the ROM's own recovery back before rebooting.

---

## 6. Locked bootloader + temporary root (goal: unlock)

1. Gain temp root and make sure `adb shell` has root.
2. From the extracted toolkit:
   ```bash
   ./canoe_prep_device.sh
   ./canoe_stage.sh --mode 1
   ```
   (Windows: the `.bat` files. The pair is pulled from the running stock firmware, so it is always consistent.)
3. Read the prep output: if it reports the ABL lacks the GBL vulnerability → dd your vulnerable ABL to BOTH slots with root (`abl_a` and `abl_b`). It only boots if the anti-rollback floor still allows it — if you are unsure, **stop and ask first**.

Then choose:

**A — zero-wipe bonus (Mode 1)** ⭐ recommended

You already installed with `--mode 1`: reboot. Done.
The phone stays hardware-locked AND projects locked everywhere — a consistent state, so your data survives untouched. Root, modules and customization all work; the real unlock becomes unnecessary.

**B — traditional real unlock (Mode 0 + wipe)**

1. Install with `--mode 0` instead.
2. Enter Superfastboot (**Vol+** at the white warning text).
3. `fastboot flashing unlock` — Superfastboot's unlock does NOT wipe by itself.
4. Reboot to recovery → format data (the TEE view really flipped now; the old data is unreadable).

> ℹ️ Temp root expires on reboot; the canoe install is permanent.
