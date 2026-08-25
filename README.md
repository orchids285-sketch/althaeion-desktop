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

Current release: `c785a725ef53ba73baf94d08e54d620795d1c6c950a686327259d1f069693376`
