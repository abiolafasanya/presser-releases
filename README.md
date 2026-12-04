# Presser — Downloads

**Presser** is free worship presentation software for churches: song lyrics, Bible verses, media and projection, with a phone remote and cloud backup.

This repository only holds the desktop app installers. It has no source code.

## ⬇️ Download

**👉 [presser-one.vercel.app/download](https://presser.syntaxwire.com/download)** picks the right file for your computer.

Or choose a file from the [latest release](https://github.com/abiolafasanya/presser-releases/releases/latest):

| System | File |
| --- | --- |
| Windows 10 / 11 (64-bit) | `Presser-Setup-<version>.exe` |
| macOS, Apple Silicon (M1–M4) | `Presser-<version>-arm64.dmg` |
| macOS, Intel | `Presser-<version>-x64.dmg` |
| Linux: Ubuntu, Debian, Mint | `Presser-<version>-amd64.deb` |
| Linux: any distribution | `Presser-<version>-x86_64.AppImage` |

Prefer not to install anything? [Open Presser in your browser](https://presser-one.vercel.app). It works offline too.

## 🛠️ Installing

Presser isn't code-signed yet, so your system may warn you the first time.

### Windows
1. **Windows 11: turn off Smart App Control first**, or Windows will block Presser with no way to continue:
   **Start → Windows Security → App & browser control → Smart App Control settings → Off**.
   Windows can't turn it back on later without resetting the PC. Antivirus and firewall stay on.
2. Run `Presser-Setup-<version>.exe`.
3. If you see **"Windows protected your PC"**, click **More info → Run anyway**.

### macOS
1. Open the `.dmg` and drag **Presser** to **Applications**.
2. The first time, right-click Presser → **Open** → **Open**.
3. If macOS says the app is damaged, run this in Terminal, then open it again:
   `xattr -cr /Applications/Presser.app`

Not sure which Mac you have? Apple menu → **About This Mac**: "Chip: Apple M…" means Apple Silicon, "Processor: Intel" means Intel.

### Linux
- **.deb**: open it with your software installer, or run `sudo apt install ./Presser-<version>-amd64.deb`
- **AppImage**: run `chmod +x Presser-<version>-x86_64.AppImage`, then run the file.

## 🔄 Updating

Presser tells you when a new version is out (**Settings → Check for updates**). Download the new installer and run it over the old one. You don't need to uninstall, and your songs, Bibles, services and settings are kept.

## 💡 Good to know

- On first launch, allow Presser through the firewall. The phone remote and stage display connect over your church Wi-Fi on port 4300.
- Back up your library from time to time. Songs: **Songs → ⋯ → Back up all songs**. Bibles: **Settings → Bibles → Backup**.

---

[About Presser](https://presser.syntaxwire.com/about) · [Privacy Policy](https://presser.syntaxwire.com/privacy) · [Terms of Service](https://presser.syntaxwire.com/terms)
