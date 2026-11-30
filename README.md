# Resonance Print Studio — 30-day demo

Turn a song, voice memo or podcast clip into gallery-grade print art.
Native programs for Windows and Linux. Audio never leaves your computer.

**The demo builds are released as [v1.1.4](https://github.com/shelbycountyfc-rgb/resonance-print-studio/releases/tag/v1.1.4).** This repository holds this
page, the licence and the checksums; the source code is private. Everything below
is the download and activation guide.

## Download

| System | Recommended (installer) | Portable (no install) |
| --- | --- | --- |
| Windows 10/11 (x64) | [`ResonancePrintStudio-1.1.4-windows-x64-setup.exe`](https://github.com/shelbycountyfc-rgb/resonance-print-studio/releases/download/v1.1.4/ResonancePrintStudio-1.1.4-windows-x64-setup.exe) | [`ResonancePrintStudio-1.1.4-windows-x64.exe`](https://github.com/shelbycountyfc-rgb/resonance-print-studio/releases/download/v1.1.4/ResonancePrintStudio-1.1.4-windows-x64.exe) |
| Debian / Ubuntu (x64) | [`resonance-print-studio_1.1.4_amd64.deb`](https://github.com/shelbycountyfc-rgb/resonance-print-studio/releases/download/v1.1.4/resonance-print-studio_1.1.4_amd64.deb) | |
| Any other Linux (x64) | [`resonance-print-studio-1.1.4-x64.AppImage`](https://github.com/shelbycountyfc-rgb/resonance-print-studio/releases/download/v1.1.4/resonance-print-studio-1.1.4-x64.AppImage) | [`resonance-print-studio-1.1.4-linux-x64`](https://github.com/shelbycountyfc-rgb/resonance-print-studio/releases/download/v1.1.4/resonance-print-studio-1.1.4-linux-x64) |
| Checksums (SHA-256) | [`SHA256SUMS.txt`](https://github.com/shelbycountyfc-rgb/resonance-print-studio/raw/main/SHA256SUMS.txt) | |

The installers give you a menu entry, an icon and an uninstaller. The portable
files are the same program as a single self-contained executable, for people who
do not want anything installed. Every file above is an asset of the same release,
and [all releases](https://github.com/shelbycountyfc-rgb/resonance-print-studio/releases) stay available.

## Verify what you downloaded

`SHA256SUMS.txt` lists the SHA-256 of every release asset above. It is regenerated every
time the demo is published, so it always matches the current download.

**Linux / macOS:**

```bash
sha256sum -c SHA256SUMS.txt      # macOS: shasum -a 256 -c SHA256SUMS.txt
```

**Windows (PowerShell):**

```powershell
Get-FileHash .\ResonancePrintStudio-1.1.4-windows-x64-setup.exe -Algorithm SHA256
```

Compare the printed hash with the line for that file in `SHA256SUMS.txt`. If the
two differ, the download was corrupted or tampered with — delete it and fetch it
again.

## Install

**Windows — installer:** run `ResonancePrintStudio-1.1.4-windows-x64-setup.exe`. It installs for the current user
only, so there is no administrator prompt, adds *Resonance Print Studio* to the
Start menu and to *Settings → Apps → Installed apps* (there is also an opt-in
desktop shortcut task) and registers an uninstaller.

The build is not code-signed yet, so SmartScreen may warn about an unrecognised
app: choose *More info → Run anyway*. Installing and uninstalling again never
clears your demo record.

**Debian / Ubuntu:**

```bash
sudo apt install ./resonance-print-studio_1.1.4_amd64.deb
resonance-print-studio
```

`apt` pulls in the X11 and GL libraries automatically; `sudo dpkg -i` works too.
This puts `resonance-print-studio` on your PATH and its entry in the applications
menu. Remove it with `sudo apt remove resonance-print-studio`.

**Any Linux distribution — AppImage:**

```bash
chmod +x resonance-print-studio-1.1.4-x64.AppImage
./resonance-print-studio-1.1.4-x64.AppImage
```

One file, nothing installed, nothing written outside your home directory.

**Portable binaries (no install at all):** download the file from the release
and mark it executable:

```bash
chmod +x resonance-print-studio-1.1.4-linux-x64
./resonance-print-studio-1.1.4-linux-x64
```

Needs the usual desktop libraries: `libx11-6`, `libxcursor1`, `libxrandr2`,
`libxi6`, `libxkbcommon-x11-0`, `libGL`/`libEGL` (present on normal desktops).

## Price

**$14.99 one-time (USD)** for an unlock key: commercial print licence, Windows and Linux on the
same key, no subscription, no per-export fees, no expiry. The 30-day demo is free.

## The demo

- Everything works for **30 days**, including 300 DPI PNG export.
- On every launch the app opens a short welcome screen with the days left and the price.
- After 30 days the preview and controls keep working; a **$14.99** licence key
  unlocks export. Nothing on your disk is touched.
- The demo record is stored in several places on your computer, so reinstalling
  does not restart the 30 days.

## Activating

1. Your license key arrives with the purchase confirmation — one long line starting with `RPS1.`.
2. In the app open **03 Print file → Enter a license key…**.
3. Paste the key and press **Activate**. The sidebar shows `✓ Licensed to <your name>`.

Keys are checked on your computer: no account, no internet connection, no
telemetry. Windows and Linux use the same key, and it survives reinstalls.

## Requirements

- Windows 10/11 x64, or a 64-bit Linux desktop with X11 or Wayland.
- That is all: no browser, no Electron, no runtime to download.

## Support

Lost your key? Reply to your order email and it will be re-sent.

## Copyright

Copyright (c) 2026 Johnson Script Design. All rights reserved.
Resonance Print Studio is commercial software; see `LICENSE.md`.
