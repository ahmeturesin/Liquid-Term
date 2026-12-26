# LiquidTerm
 
A Debian terminal for Windows with a glass-style interface. No WSL required: Debian runs in a QEMU virtual machine.
 
## Requirements
 
- **Debian version:** Debian 13 "Trixie" (downloaded automatically)
- **Windows version:** Windows 10 version 2004 or later, 64-bit
- **QEMU**
- An internet connection
 
## Installation
 
1. Install QEMU, either from [qemu.org](https://www.qemu.org/download/#windows) or with:
 
   ```
   winget install SoftwareFreedomConservancy.QEMU
   ```
 
   If you install it somewhere other than `C:\Program Files\qemu`, add that folder to your `PATH`.
 
2. Download the LiquidTerm `.exe` from the [Releases](../../releases) page.
3. Run it. On first launch, Debian is downloaded (a few hundred MB).
4. When you see `login:`, type `root` and press Enter.
 
## Usage
 
Install packages with APT:
 
```
apt update && apt install <package>
```
 
Before closing the app, shut Debian down to avoid damaging its disk:
 
```
poweroff
```
 
To reset Debian, delete `%APPDATA%\liquidterm\debian.qcow2`.
 
