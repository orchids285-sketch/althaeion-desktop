# Althaeion for Windows

Your tools run on your own computer.

**[Download the latest release](https://github.com/orchids285-sketch/althaeion-desktop/releases/latest)**

Extract the folder and double-click `Althaeion.cmd`. Windows asks once whether to run
it, because the publisher is not certified by a public authority yet — choose **Run**.
Althaeion removes that mark itself, so it never asks again, and it puts itself in your
Start menu with an uninstaller like any other application.

Nothing is installed system-wide and no administrator rights are needed. Node,
PostgreSQL and Redis all travel inside the folder; your work lives under your own
`%LOCALAPPDATA%\Althaeion\data`, so you can move or delete the program without
losing anything.

## Verify your download

```powershell
Get-FileHash .\Althaeion-Windows.zip -Algorithm SHA256
```

Compare it with the fingerprint published in the notes of the release you
downloaded — every release carries its own, on
[the releases page](https://github.com/orchids285-sketch/althaeion-desktop/releases/latest).

A single fingerprint written here would be wrong the moment a new version shipped,
and a checksum that does not match tells you the file has been tampered with. It
lived here until 2026-08-25 and was four releases out of date.

## Open source

Althaeion runs several open-source programs on your machine — Billix, Kanwas,
Avnac, Docmost, Mike and Onlook. `NOTICE.txt`, at the root of the extracted folder,
names each one, its licence, and where to get its source. For most of them the
complete source travels inside the download, under `apps/`.
