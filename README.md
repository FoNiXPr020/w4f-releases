# W4F for Windows

Watch videos, live streams, movies and series together, in sync, with chat, voice and camera.

This page holds the installers. W4F itself is at [w4f.live](https://w4f.live).

## Install

1. Open [Releases](https://github.com/FoNiXPr020/w4f-releases/releases) and download `W4F-Setup-<version>.exe` from the newest one.
2. Open the file. W4F installs for your Windows account only and starts by itself.

Needs 64-bit Windows 10 or 11. After that, W4F keeps itself up to date.

Only download W4F from here or from w4f.live.

## Check your download

Every release has a `SHA256SUMS.txt`. In PowerShell, this must print the same code:

```powershell
(Get-FileHash .\W4F-Setup-<version>.exe -Algorithm SHA256).Hash.ToLower()
```

Updates are also signed. An installed W4F refuses any update that doesn't carry our signature.

## Report a security problem

Please don't open a public issue. Use [Report a vulnerability](https://github.com/FoNiXPr020/w4f-releases/security/advisories/new).
