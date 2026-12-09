# S23 Base Tweaks (`SM-S911*`)

**A cleaned, Galaxy S23 base-compatible port of `dtechterminal/s23-ultra-tweaks` (`v1.8.22`) for the Samsung Galaxy S23 (`SM-S911B` / `dm1q`, Android 17 / One UI 9.0, `S911BXXSAGZK4`).**

All **11 S23 Ultra-only / incompatible tweaks have been removed**, and **Mosey-only AirDrop for `qca6490`** has been ported in (leaving your stock Wi-Fi driver untouched), giving you **38 S23-compatible tweaks** you can toggle from one WebUI page or from your computer. Nothing is flashed to system partitions, your bootloader stays locked, Knox stays `0x0`, and a normal reboot returns the phone to stock.

[📖 Full guide for all 38 tweaks](docs/GUIDE.md) · [📝 Changelog](CHANGELOG.md) · [🤖 Build for another firmware](AGENTS.md)

**What's new:**
- **v1.8.22**: Galaxy S23 base (`SM-S911B`, `S911BXXSAGZK4`) port—removed 11 S23 Ultra-only/incompatible tweaks, ported **Mosey-only AirDrop** for the S23 base `qca6490` Wi-Fi chip (no Wi-Fi driver swap), added pre-built `S911BXXSAGZK4` patches (`hideksu`, `colortone`, `highlights`, `profps`), renamed the module zip to `s23-base-tweaks-v1.8.22.zip`, and updated WebUI, `install.sh`, and `docs/GUIDE.md` to match all 38 tweaks. [All changes](CHANGELOG.md)

---

## ✨ What's included (38 S23-compatible tweaks)

### 📶 Connectivity & Hotspot (4)
- **AirDrop with iPhones & Macs — Mosey-only (`airdrop`, experimental on S23 base)**: Quick Share → **Share with Apple devices** using Google's Mosey stack (`MoseyApp.apk`, `mosey_server`, `libmosey_daemon_ffi.so`, and Play services Nearby flags) layered into `/system_ext` on top of the S23 base phone's stock `qca6490` Wi-Fi driver and firmware (no Wi-Fi driver swap; downloads the 20 MB upstream payload once).
- **6 GHz Mobile Hotspot** (`hotspot6g`): Wi-Fi 6E 160 MHz hotspot without changing your region/CSC.
- **USB tethering for Macs** (`usbncm`): CDC-NCM USB tethering that works natively on macOS, Linux, and Windows 11 with no drivers.
- **iPhone-style hotspot beacon** (`applehotspot`): macOS treats your hotspot as metered (Low Data Mode) to stop heavy background downloads.

### 📷 Pro Camera Controls (11)
- **24 fps & Pro frame rates** (`profps`): 24 fps in standard Video (FHD/UHD/8K) via `SamsungCamera-24fps-S911BXXSAGZK4.patch`, plus Pro video frame rates and Slow-mo 4K120/FHD120.
- **Camera extras** (`camextras`): Director's view (front + back at once) and Super steady horizontal lock.
- **0.6× ultrawide flash/torch** (`wideflash`), **white-balance tint slider** (`prowbtint`), **video zoom rocker** (`zoomrocker`), **video softening** (`videosoftening`), **autofocus speed/sensitivity** (`afcontrol`), **auto-exposure limit** (`aelimit`), **slow-motion touch focus** (`slowmoaf`), **record directly to USB-C SSD** (`extstorage`), and **anamorphic desqueeze** (`anamorphic`).

### 🎨 Display & UI (5)
- **Adaptive color tone** (`colortone`): Screen color follows room light (`SecSettings-ead-S911BXXSAGZK4.patch`).
- **Always On Display** (`display`): Lock-screen wallpaper on AOD + auto-brightness.
- **Lock-screen weather effects** (`weather`), **Vulkan rendering** (`vulkan`), and **network speed in the status bar** (`netspeed`).

### 🤖 Galaxy AI & Smart Extras (8)
- **Galaxy AI apps** (`galaxyai`): Now Brief, Creative Studio, and Call Assist.
- **Notification highlights** (`highlights`): On-device notification priority & chat summaries (`SecSettings-nh-S911BXXSAGZK4.patch` & `SecSettings-nh-ead-S911BXXSAGZK4.patch`).
- **Audio Eraser** (`audioeraser`), **S24 Settings search** (`settingssearch`), **Call screening** (`callscreen`), **Now Brief News** (`nowbriefnews`), **Bixby barge-in** (`bargein`), and **Gboard Gemini voice typing** (`rambler`).

### 🔋 Battery, Memory & Privacy (5)
- **Battery health & cycle count** (`battery`): Unlocks Battery information in Settings.
- **HideKSU** (`hideksu`): Hides the KernelSU manager from banking/UPI apps (like CRED) without injecting anything into those apps (`hideksu-a9adf75e.tar.gz`).
- **Fewer app reloads** (`lmkfix`), **screenshots everywhere** (`nosecure`), and **louder VoIP calls** (`features`).

### 📱 SIMs & Carriers (5)
- **Call recording** (`callrec`), **Dual SIM 5G** (`dual5g`), **LTE-only / 5G-only network modes** (`nronly`), **India national roaming fix** (`natroam`), and **India CSC config** (`india`, for non-INS `SM-S911*` models).

### 🚫 Removed (11 S23 Ultra-only / incompatible tweaks)
These were removed so new S23 users cannot accidentally enable broken or Ultra-only features:
- **Wi-Fi 7 (`wifi7`, `wifi7icon`)**: S23 base uses Qualcomm `qca6490` (Wi-Fi 6E), not the S23 Ultra's WCN7850 Wi-Fi 7 chip.
- **Watch retry (`wearretry`)**: Targets the S23 Ultra `kiwi_v2.ko` stack.
- **Charging watts (`chargewatts`)**: Not built for `S911BXXSAGZK4` `SystemUI.apk` (requires Android SDK `android.jar` + `d8`).
- **7 Ultra/unverified camera HAL tweaks (`camerahdr`, `hdr2023`, `tenbit`, `autoframe`, `logvideo`, `camlab`, `uhd60lenses`)**: Target S23 Ultra camera HAL binaries/10× periscope lens or are unverified on `dm1q`.

---

## 🛡️ Safety First (Read Before Installing)

- **Bootloader stays locked & Knox stays `0x0`:** Nothing is flashed to system partitions and no data is wiped.
- **Reboot returns to stock:** Almost all tweaks run in memory via temporary mounts/overlays. One normal reboot clears them (exception: `dual5g` modifies a modem file with an automatic backup—**skip `dual5g` during your first test**).
- **Boot-loop protection:** If an apply fails partway, the next boot automatically skips auto-apply once.
- **Real risks to know:**
  1. DFRoot uses a temporary kernel method on a locked bootloader; occasional freezes or unexpected reboots can happen (a normal reboot recovers cleanly).
  2. Banking and UPI apps may detect root until `hideksu` is enabled and applied.
- **3 Golden Rules for First-Timers:**
  1. **Back up** important photos, chats, and 2FA/authenticator codes first.
  2. **Keep Auto-Start OFF while testing** (**More options → Turn features back on after a restart** = OFF). That way a simple reboot always restores a clean stock phone.
  3. **Start small:** Test `battery` and `hideksu` first before enabling larger tweaks like `airdrop` or `galaxyai`.

---

## ✅ Prerequisites

1. **Phone:** Samsung Galaxy S23 (`SM-S911B`, `dm1q`) on **One UI 9 (Android 17)**. Pre-built patches (`hideksu`, `colortone`, `highlights`, `profps`) match firmware **`S911BXXSAGZK4` (INS)**.
2. **Temporary Root (no bootloader unlock):** Install **DFRoot** (`diabl0w/DFRoot`) and its **KernelSU Manager** (`diabl0w/KernelSU`, tag `samsung-v2.2`). Open DFRoot and tap **LAUNCH ROOT**.

---

## 📦 Step-by-Step Installation & Safe Testing

### Step 1: Build or get the module zip
Download `s23-base-tweaks-v1.8.22.zip` from the latest GitHub release of `prabhatisme/s23-base-tweaks`, or build it from this repo on macOS/Linux:
```bash
bash module/build.sh
```
This validates the repo and creates `out/s23-base-tweaks-v1.8.22.zip`.

### Step 2: Prepare the `hideksu` payload (`SM-S911B` `S911BXXSAGZK4`)
Shared payloads (`airdrop`, `audioeraser`, `galaxyai`, `colortone`, `settingssearch`, `callscreen`) download automatically from upstream's `payloads-S918WVLU8GZIF` release.

Because `hideksu-a9adf75e.tar.gz` (SHA-256 `e0671cd1c7e4f4f8db4bb6d4fb5d4f28336df2ae3c046082aa951b0778e32ced`) is built specifically for `SM-S911B` `S911BXXSAGZK4`, provide it using **one** of these methods:
- **Option A (Computer ADB installer — easiest for first test):**
  ```bash
  S23T_PAYLOADS=out/ bash install.sh
  ```
- **Option B (KernelSU Module ZIP + WebUI on phone):**
  1. Copy `out/s23-base-tweaks-v1.8.22.zip` to your phone.
  2. Open **KernelSU → Modules → Install**, select the zip, and **Reboot**.
  3. After rebooting and running DFRoot again, copy `out/hideksu-a9adf75e.tar.gz` to `/data/adb/s23tweaks/dl/hideksu-a9adf75e.tar.gz` on the phone (the module always checks `/data/adb/s23tweaks/dl/` before downloading).

### Step 3: Run your first safe test
1. Open **KernelSU → Modules → S23 Base Tweaks** and tap the **WebUI** (page) icon.
2. Confirm **More options → Turn features back on after a restart** is **OFF**.
3. Turn ON only **Battery health** (`battery`) and **HideKSU** (`hideksu`), then tap **Apply**.
4. Wait ~20–30 seconds while Android restarts the framework once (screen goes black briefly).
5. Verify **Settings → Battery → Battery information** shows health/cycles, and check that your banking/UPI apps open normally.
6. Once comfortable, enable any other tweaks you want from the 38 available options (including `airdrop`). Only enable auto-start after you have verified your chosen set.

---

## 🔄 How to Undo / Revert Everything

- **Quick temporary revert:** Just **reboot your phone normally** (with auto-start OFF). Every in-memory tweak disappears and the phone boots clean stock.
- **Full removal:**
  1. If you enabled `dual5g`, `callscreen`, `nowbriefnews`, `usbncm`, `netspeed`, or `natroam`, turn them OFF in the WebUI and tap **Apply** once so their persistent settings/apps are cleanly restored.
  2. If you enabled `airdrop`, tap **More options → Remove AirDrop's Play services settings** (or run `tweaks.sh unflag`) before removing the module.
  3. Open **KernelSU → Modules**, remove the module, and **Reboot**.
  4. Uninstall DFRoot and KernelSU Manager if you no longer want temporary root.

---

## 🔑 Pre-Built `S911BXXSAGZK4` Patch Hashes

| Tweak | Target File | Stock MD5 | Patched MD5 |
| --- | --- | --- | --- |
| `hideksu` | `/system/framework/services.jar` | `a9adf75e898eacfeb043b93cdb848dda` | `53dbec4c16702be9bcb9eb3b0f2fbcb7` |
| `colortone` | `/system/priv-app/SecSettings/SecSettings.apk` | `1d8e43b23197c5acd891cead14d787ef` | `6b42a6547af203166f7d8e40f1ec4156` |
| `highlights` | `/system/priv-app/SecSettings/SecSettings.apk` | `1d8e43b23197c5acd891cead14d787ef` | `bca90c934e3634ecf22344a55258c8cd` (`e6ad4b283dc733361d992449b63730b8` with `colortone`) |
| `profps` | `/system/priv-app/SamsungCamera/SamsungCamera.apk` | `c724d08b3fa9ece5f44a3564abf6ab43` | `a18522c1748d88723d391c960aa3ce8c` |

---

## 📚 Credits & License

- Upstream project: `dtechterminal/s23-ultra-tweaks` (`v1.8.22`)
- S23 base (`qca6490`) Mosey-only AirDrop reference: `tarun0/s23-base-tweaks`
- Fork maintained at: `prabhatisme/s23-base-tweaks`

GPL-2.0. Not affiliated with Samsung, Google, Qualcomm, or Apple. [Legal details](docs/GUIDE.md#legal).
