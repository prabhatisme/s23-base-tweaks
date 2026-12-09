# S23 Base & Ultra Tweaks (`SM-S911*` + `SM-S918*`)

**Port of `dtechterminal/s23-ultra-tweaks` (`v1.8.22`) for the Galaxy S23 base model (`SM-S911B` / `dm1q`, Android 17 / One UI 9.0, `S911BXXSAGZK4`), while keeping full Galaxy S23 Ultra (`SM-S918*`) support.**

6 GHz hotspot, pro camera controls, Galaxy AI extras, adaptive color tone, notification highlights, 24 fps video, HideKSU, and more. You pick them on one simple page, with a switch for each. There's nothing to flash and nothing to wipe, and a reboot puts the phone back to stock.

[📖 Everything it does, in detail](docs/GUIDE.md) · [📝 Changelog](CHANGELOG.md)

## S23 Base (`SM-S911*`) Port Notes

- **Fork**: `prabhatisme/s23-base-tweaks` (upstream: `dtechterminal/s23-ultra-tweaks`; `qca6490` AirDrop reference: `tarun0/s23-base-tweaks`).
- **Model & hardware guards**: Accepts `SM-S911*` alongside `SM-S918*`, detects the S23 base Wi-Fi driver (`qca_cld3_qca6490.ko`), sets `IN_MODEL=SM-S911B`, and blocks S23 Ultra-only Wi-Fi 7 (`wifi7`, `wifi7icon`).
- **Pre-built `S911BXXSAGZK4` (INS) patches**:
  - **`hideksu`**: `services.jar` MD5 `a9adf75e898eacfeb043b93cdb848dda` -> `53dbec4c16702be9bcb9eb3b0f2fbcb7` (`hideksu-a9adf75e.tar.gz`, SHA-256 `e0671cd1c7e4f4f8db4bb6d4fb5d4f28336df2ae3c046082aa951b0778e32ced`).
  - **`colortone`**: `device/files/SecSettings-ead-S911BXXSAGZK4.patch`.
  - **`highlights`**: `device/files/SecSettings-nh-S911BXXSAGZK4.patch` and `device/files/SecSettings-nh-ead-S911BXXSAGZK4.patch`.
  - **`profps`**: `device/files/SamsungCamera-24fps-S911BXXSAGZK4.patch`.
- **Camera HAL safety gate**: 7 unverified camera HAL tweaks (`logvideo`, `camerahdr`, `hdr2023`, `wideflash`, `zoomrocker`, `uhd60lenses`, `anamorphic`) are blocked by default on `SM-S911*`. Opt in manually only by creating `/data/adb/s23tweaks/allow-s911-camhal`.
- **Hardware & build limits on `SM-S911B`**:
  - **No Wi-Fi 7**: S23 base uses Qualcomm `qca6490` (Wi-Fi 6E), not `kiwi_v2` (Wi-Fi 7).
  - **AirDrop**: Redirected to `tarun0/s23-base-tweaks` for `qca6490` Mosey-only AirDrop.
  - **`chargewatts`**: Not yet built for `S911BXXSAGZK4` (requires Android SDK `android.jar` + `d8`).
- **Payload setup for `hideksu-a9adf75e.tar.gz`**: Shared S24 payloads download from upstream's `payloads-S918WVLU8GZIF` release. Supply `out/hideksu-a9adf75e.tar.gz` via `S23T_PAYLOADS=out/ bash install.sh`, place it at `/data/adb/s23tweaks/dl/hideksu-a9adf75e.tar.gz` on the phone, or attach it to a GitHub release on this fork.
- **Testing safety**: Keep **More options -> Turn features back on after a restart** OFF while testing, and back up important data before starting.

**What's new:**
- **v1.8.22**: HideKSU now works on the S918B's AGZK4 update (and `SM-S911B` `S911BXXSAGZK4` in this fork). [All changes](CHANGELOG.md)
- **v1.8.21**: colour tone, the notification highlights page and 24 fps for the S918U1; News in Now Brief now says when your Now Brief can't show it; better bug reports for Quick Share issues. [All changes](CHANGELOG.md)
- **v1.8.20**: fewer apps closing in the background, screenshots in apps that block them, network speed in the status bar, a lighter log recorder, and fixes for applying several times in one boot. [All changes](CHANGELOG.md)
- **v1.8.19**: applies in under 25 seconds, adds USB tethering that works on a Mac and a hotspot that Macs treat like an iPhone's, and gives the page a fresh look in your wallpaper's colours. [All changes](CHANGELOG.md)

## ✨ What you get

### 📲 AirDrop with Apple devices
Send photos and files to and from iPhones, iPads and Macs, straight from Quick Share. The S23 has the same Wi-Fi chip as the S24, so it runs the same AirDrop the S24 uses.

### 📶 Faster Wi-Fi, better hotspot
- **Wi-Fi 7** with Wi-Fi 7 routers, and the Wi-Fi 7 icon in the status bar
- **6 GHz hotspot**: a faster, less crowded band for your laptop or tablet
- **USB tethering that works on a Mac**, with no driver to install
- **Your hotspot looks like an iPhone's to Macs**, so they hold off big downloads and save your data

### 📷 A more pro camera
- **Log video**, **24 fps**, **4K120 slow motion** and many more Pro video frame rates
- **Flash on the 0.6× lens**, a video **zoom rocker**, white-balance **tint**, and autofocus and exposure controls
- **Record straight to a USB-C SSD**, desqueeze **anamorphic** lenses, keep the **horizon level**, and use **Director's view** (front and back camera at once)

### 🤖 Galaxy AI and Samsung extras
- **Now Brief**, **Creative Studio** and **Call Assist** from the S24
- **Audio Eraser**: remove wind, noise or music from your videos
- **Call screening**: let the phone answer unknown callers for you
- **Notification highlights**, the S24's **Settings search**, and the Pixel's **Gemini voice typing** in Gboard

### 🎨 A nicer screen
- **Adaptive color tone**: colours follow the room light
- **Always On Display** with your lock screen wallpaper, and brightness that follows the room
- **Weather effects** on your lock screen: rain, snow, fog or sun over your own photo
- **Network speed** in the status bar

### 🔋 Battery and everyday
- **Battery health and cycle count** in Settings
- **Charging watts** on the lock screen, plus what's slowing the charge (*phone warm*, *25 W charger*…)
- **Fewer app reloads**: apps you switch back to stay open instead of starting over
- **Screenshots everywhere**: screenshots, screen recording and Circle to Search in apps that block them
- **Watch battery fix**, and **louder VoIP calls**

### 📱 SIMs and carriers
- **Call recording** in the Phone app, in any region
- **5G on both SIMs at once**, and LTE-only and 5G-only network modes
- **India**: Jio/Airtel features, **Samsung Wallet India (UPI)**, and no false "R" roaming icon

### 🫥 Banking apps keep working
Root-checking apps such as CRED stop seeing root or the tweaks, with nothing injected into them.

## 🛡️ Is it safe?

- **Nothing is flashed.** The tweaks run in memory, and a reboot puts the phone back to stock. One exception, Dual SIM 5G, backs up the modem's original file first and puts it back when you turn it off.
- **Turn anything off at any time** from the same page, or remove the module.
- **It only offers what your phone can take.** Anything that doesn't fit your phone is greyed out with the reason.
- **A failed apply won't trap you in a boot loop.** If one ever stops partway, the next boot skips the tweaks once and tells you.
- **It never touches your phone's region (sales code)**, so there's no risk of a surprise factory reset.

## ✅ What you need

- A **Galaxy S23 (`SM-S911*`)** or **Galaxy S23 Ultra (`SM-S918*`)** on **One UI 9** (Android 17). S23 base (`SM-S911B`) includes patches for **`S911BXXSAGZK4`**; AirDrop and Wi-Fi 7 on S23 Ultra need firmware build **GZIF**.
- **Root, without unlocking the bootloader:** [DFRoot](https://github.com/diabl0w/DFRoot) plus its [KernelSU app](https://github.com/diabl0w/KernelSU/releases/tag/samsung-v2.2). Install both, open DFRoot and tap **LAUNCH ROOT**.

> Rooting has side effects and you do it at your own risk.

## 📦 Install in 4 steps

1. Download the `.zip` from the **[latest release](https://github.com/dtechterminal/s23-ultra-tweaks/releases/latest)** on your phone.
2. Open **KernelSU → Modules → Install** and pick the zip.
3. **Reboot.**
4. Open **KernelSU → Modules → S23 Ultra Tweaks** and tap the page icon. Switch on what you want and tap **Apply**. Not sure what to pick? The page has a set of recommended picks.

While it applies, Wi-Fi drops for about 30 seconds and the screen goes black once while Android restarts. To get your features back by themselves after every reboot, turn on **More options → Turn features back on after a restart**.

## 🙋 Something not working?

On the module page, tap **Make a bug report** and attach the file to a [new issue](https://github.com/dtechterminal/s23-ultra-tweaks/issues). It already holds the last few hours of logs, with personal details masked.

## 📚 Learn more

- **[The full guide](docs/GUIDE.md)**: every tweak in detail, which phones and firmware each needs, how AirDrop works on an S23, undo, and known limits
- **[Changelog](CHANGELOG.md)**: what changed in each version
- **[AGENTS.md](AGENTS.md)**: a different firmware? Hand this to an AI coding agent and it can build the modules for your phone

GPL-2.0. Not affiliated with Samsung, Google, Qualcomm or Apple. AirDrop is a trademark of Apple Inc. [Legal details](docs/GUIDE.md#legal).
