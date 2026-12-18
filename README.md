# PROS-Bluetooth-Upload
A standalone, hardware-locked Bluetooth Low Energy (BLE) uploader for PROS V5 projects (not VEXcode).

Drop the `pros-bt` binary into any PROS project root to build and upload wirelessly directly to a V5 Brain without a controller cable.

---

## Included Binaries

- `pros-bt` — Linux (`x86_64`) standalone closed-source executable

---

## Requirements

- [PROS CLI](https://pros.cs.purdue.edu/v5/getting-started/index.html) installed (`pros` on `PATH` or via the VS Code PROS extension)
- A VEX V5 Brain with `Settings -> Radio -> Bluetooth` enabled
- One-time USB cable connection to register your Brain with this computer

---

## Quick Start

Copy `pros-bt` into the root folder of your PROS project (`chmod +x pros-bt` if needed on Linux/macOS):

```bash
# 1. Register your V5 Brain once over a direct USB cable (Brain powered on, Bluetooth ON)
./pros-bt --save "MyBot"

# 2. Unplug USB and upload wirelessly over Bluetooth (builds + uploads to Slot 1)
./pros-bt
```

---

## Commands & Options

```text
Usage: pros-bt [OPTIONS] [PROJECT]

Arguments:
  [PROJECT]  PROS project directory (default: current directory)

Options:
      --save [<BOT_NAME>]   Register V5 Brain over direct USB and link Bluetooth
  -l, --list                List registered bots on this computer
  -u, --use <BOT>           Set the active default registered bot
  -b, --bot <BOT>           Upload to a specific registered bot (becomes default unless --once)
      --once                With --bot, upload once without changing the default bot
      --remove <BOT>        Remove a saved bot registration
      --forget-pin [<BOT>]  Clear any stored PIN (prompts every upload by default)
      --save-pin            Save the 4-digit pairing PIN in encrypted local storage
  -p, --pin <PIN>           Provide the 4-digit Brain pairing PIN
  -s, --slot <SLOT>         Brain program slot (1-8) [default: 1]
      --after <AFTER>       Post-upload action: run | screen | none [default: screen]
      --name <NAME>         Override program name on Brain
      --no-build            Skip `pros make` and upload existing binaries
  -h, --help                Print help
```

---

## Security Notes

- **Direct USB Registration Required:** You must physically plug a USB cable into your V5 Brain (`--save`) before Bluetooth uploads are allowed.
- **Hardware & Flash Ownership Lock:** Each registered Brain is verified by its hardware System ID and a USB-provisioned ownership key before any upload starts.
- **Encrypted Local Store:** Registered bot data is encrypted and bound to the local machine (`~/.pros_bt_store.dat`).
- **PIN Protection:** By default, `pros-bt` prompts for the 4-digit code displayed on your V5 Brain screen unless `--save-pin` is passed. Keep your Brain PIN private and turn off Bluetooth in Brain Settings when not uploading.

---

All Rights Reserved
