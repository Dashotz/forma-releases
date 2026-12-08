# Forma Releases

Official public release binaries and SHA-256 checksums for **Forma** — 59 offline file, PDF, Office, image, audio, video, and developer tools for Windows and Android. Zero cloud uploads, zero tracking, zero ads.

- **Website:** https://www.localforma.com/
- **Support development:** https://buymeacoffee.com/frncszxc
- **Suggestions & bug reports:** frncsgerard02@gmail.com

> This repository hosts public release downloads, changelogs, and checksum manifests only.

---

## Latest Release — `v0.1.0`

| Platform | File | Size | SHA-256 |
| --- | --- | --- | --- |
| **Windows 1-Click Full Edition** | `Forma_0.1.0_x64-full-setup.exe` *(FFmpeg + Office fallback bundled)* | `61.00 MiB` | `f76724eec5a0ea882f6c5511bec7696ecc1ddf723ebf97dcb18cc425a1674423` |
| **Windows Lite Edition** | `Forma_0.1.0_x64-setup.exe` *(untouched for Microsoft SmartScreen review)* | `4.53 MiB` | `e66faf9016c842c1581f1c5ada23aad96e471f820d2e5e0737ab299e38de41e0` |
| **Android 7.0+ (Universal, signed v2/v3)** | `Forma_0.1.0_android.apk` | `79.86 MiB` | `5d59512bd5c6092f6f1617e16cee0e7cfc92e77af57f6f93549d4e55460c8a99` |

### Verify Your Download (Windows PowerShell)

```powershell
Get-FileHash .\Forma_0.1.0_x64-setup.exe -Algorithm SHA256
```

Compare the output against [`SHA256SUMS.txt`](./SHA256SUMS.txt) or the table above.

### Install Notes

- **Windows:** Per-user installer (`currentUser`, no Administrator / UAC prompt). Optional File Explorer right-click integration (`HKCU`) can be toggled anytime in Settings and is cleanly removed on uninstall.
- **Android:** Universal signed APK (`79.62 MiB`) bundling all offline engines for every Android phone architecture so every tool works without internet. Allow **Install unknown apps** when prompted by your browser or file manager.

