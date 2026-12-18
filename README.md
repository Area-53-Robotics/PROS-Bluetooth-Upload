# PROS-Bluetooth-Upload
A standalone, hardware-locked Bluetooth Low Energy (BLE) uploader for PROS V5 projects (not VEXcode).

Drop the executable for your operating system into any PROS project root to build and upload wirelessly directly to a V5 Brain without a controller cable.

---

## Included Binaries

- **`pros-bt-windows-x64.exe`** — Windows (`x86_64`) standalone executable
- **`pros-bt-macos`** — macOS Universal executable (supports both Apple Silicon `arm64` and Intel `x86_64`)
- **`pros-bt-linux-x64`** — Linux (`x86_64`) standalone executable

---

## Requirements

- [PROS CLI](https://pros.cs.purdue.edu/v5/getting-started/index.html) or the **VS Code PROS Extension** (auto-detected even outside the PROS Integrated Terminal; no separate Python install needed)
- A VEX V5 Brain with `Settings -> Radio -> Bluetooth` enabled
- One-time USB cable connection directly to the Brain to register it with your computer

---

## Quick Start

Copy the binary for your OS into your PROS project folder (optionally rename it to `pros-bt` or `pros-bt.exe`):

### Windows (PowerShell / Command Prompt)
```powershell
# 1. One-time USB registration (Brain on, Bluetooth ON)
.\pros-bt-windows-x64.exe --save "MyBot"

# 2. Unplug USB and upload wirelessly over Bluetooth (builds + uploads to Slot 1)
.\pros-bt-windows-x64.exe

# Update to the latest version anytime:
.\pros-bt-windows-x64.exe --update
```

### macOS
```bash
chmod +x pros-bt-macos
# If downloaded from a browser and macOS blocks execution:
xattr -d com.apple.quarantine pros-bt-macos 2>/dev/null || true

# 1. One-time USB registration (Brain on, Bluetooth ON)
./pros-bt-macos --save "MyBot"

# 2. Unplug USB and upload wirelessly over Bluetooth (builds + uploads to Slot 1)
./pros-bt-macos

# Update to the latest version anytime:
./pros-bt-macos --update
```

### Linux
```bash
chmod +x pros-bt-linux-x64

# 1. One-time USB registration (Brain on, Bluetooth ON)
./pros-bt-linux-x64 --save "MyBot"

# 2. Unplug USB and upload wirelessly over Bluetooth (builds + uploads to Slot 1)
./pros-bt-linux-x64

# Update to the latest version anytime:
./pros-bt-linux-x64 --update
```

---

## Commands & Options

```text
Usage: pros-bt [OPTIONS] [PROJECT]

Arguments:
  [PROJECT]  PROS project directory (default: current directory)

Options:
      --update              Update this pros-bt executable directly from GitHub
      --save [<BOT_NAME>]   Register V5 Brain over direct USB and link Bluetooth
  -l, --list                List registered bots on this computer
  -u, --use <BOT>           Set the active default registered bot
  -b, --bot <BOT>           Upload to a specific registered bot (becomes default unless --once)
      --once                With --bot, upload once without changing the default bot
      --remove <BOT>        Remove a saved bot registration
      --forget-pin [<BOT>]  Clear any stored PIN so future uploads prompt interactively
      --save-pin [<PIN>]    Save a 4-digit PIN (pass a PIN like `--save-pin 0000`, or use during upload)
      --no-save-pin         Do not save the entered PIN to disk for this upload
  -p, --pin <PIN>           Provide the 4-digit Brain pairing PIN
  -s, --slot <SLOT>         Brain program slot (1-8; defaults to project.pros or 1)
      --after <AFTER>       Post-upload action: run | screen | none (defaults to project.pros or screen)
      --name <NAME>         Override program name on Brain
      --no-build            Skip `pros make` and upload existing binaries
  -h, --help                Print help
  -V, --version             Print version
```

---

## Security Notes

- **Direct USB Registration Required:** You must physically plug a USB cable into your V5 Brain (`--save`) before Bluetooth uploads are allowed.
- **Hardware & Flash Ownership Lock:** Each registered Brain is verified by its hardware System ID and a USB-provisioned ownership key before any upload starts.
- **Home Directory Bot Store (`~/.pros_bt_bots.json`):** Saved bot profiles and PINs are stored outside any project directory in your home folder (`~/.pros_bt_bots.json`).
- **Automatic PIN Saving:** Once a Brain PIN is accepted (during `--save`, `--pin`, or prompt), it is saved automatically for future uploads unless `--no-save-pin` or `--forget-pin` is used. You can also set it anytime with `--save-pin 0000`. Keep your Brain PIN private and turn off Bluetooth in Brain Settings when not uploading.

---

All Rights Reserved
