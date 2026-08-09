# Argus Releases

Official software releases for **Argus** — a self-hosted network monitoring system.

This repository contains **compiled release binaries only**. It has no application source code
and no build configuration — the product itself is developed and maintained in a private
repository.

## Download

Grab the latest installer from the [Releases](../../releases) page, or use the direct link (always
resolves to the newest version):

```
https://github.com/zoffecinfotechpvtltd/argus-releases/releases/latest/download/Argus-Setup.exe
```

Each release also publishes:

- `Argus-Setup.exe` — Windows installer (recommended)
- `Argus.exe` — portable executable, no installer
- `SHA256SUMS.txt` — checksums for every asset in that release

## Installation

1. Download `Argus-Setup.exe`.
2. Run it and follow the wizard (installs as a background Windows service).
3. Once installed, open the dashboard from the Start Menu or desktop shortcut.

## Verifying a download

```powershell
Get-FileHash Argus-Setup.exe -Algorithm SHA256
```

Compare the output against the matching line in `SHA256SUMS.txt` from the same release.

## Links

- Website: https://argus.ztplsolutions.com
- Company: ZTPL
- Support / sales: sales@ztplsolutions.com

---

Source code for Argus is proprietary and maintained privately. This repository exists solely to
distribute compiled releases.
