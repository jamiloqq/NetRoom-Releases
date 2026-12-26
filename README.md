# NetRoom v0.2.0 — Legacy Archive

> **This is an early build.** New installations should use the latest release from [**netr**](https://github.com/jamiloqq/netr/releases/latest) (currently v4.0.0).

[![Latest release](https://img.shields.io/github/v/release/jamiloqq/netr?style=for-the-badge&label=latest%20release&color=0f766e)](https://github.com/jamiloqq/netr/releases/latest)
[![Legacy archive](https://img.shields.io/badge/status-legacy%20archive-b45309?style=for-the-badge)](#)
[![Platform](https://img.shields.io/badge/platform-Windows%20x64-0078D4?style=for-the-badge&logo=windows11&logoColor=white)](https://github.com/jamiloqq/NetRoom-Releases/releases/tag/v2)

NetRoom is a Windows desktop application that connects remote PCs over [ZeroTier](https://www.zerotier.com/) so games can play together on a virtual local network.

## Download v0.2.0 (tag `v2`)

| Installer | Size | Published |
|-----------|------|-----------|
| [`NetRoom-Setup-x64-v0.2.0.exe`](https://github.com/jamiloqq/NetRoom-Releases/releases/download/v2/NetRoom-Setup-x64-v0.2.0.exe) | 35.4 MB | 2026-10-11 |

**SHA-256 checksum**

```text
8e794d22bb8190c2b8e4e65bdfbb21d86a1d93d06a48a3bb340287f0a23e6af5
```

Verify the download in PowerShell:

```powershell
Get-FileHash .\NetRoom-Setup-x64-v0.2.0.exe -Algorithm SHA256
```

## Installation

1. Download `NetRoom-Setup-x64-v0.2.0.exe` from the link above.
2. Run the installer and follow the setup steps.
3. Launch NetRoom and follow the ZeroTier setup instructions if prompted.
4. If Windows asks for network or firewall permissions, allow access for NetRoom and ZeroTier.

> **Note:** ZeroTier may need to be installed separately, and Windows may ask you to approve network permissions.

## Support status

This repository preserves an early release (tag `v2`). It is not the active release channel. For the latest installer, checksums, and release notes, visit [jamiloqq/netr](https://github.com/jamiloqq/netr/releases/latest).

## License

Proprietary. All rights reserved.
