# How to run FreeMenu in emulator
# 1. Download QEMU
## Windows
1. go to this website: [https://qemu.weilnetz.de/w64/](https://qemu.weilnetz.de/w64/)
2. download file *qemu-w64-setup-20261205.exe*
## Linux
1. press **CTRL + ALT + T** to open Terminal
2. type *sudo apt update*
3. type *sudo apt install qemu-system-i386*
## MacOS
1. press **CMD + SPACE**, thet type **Terminal**
2. type *brew install qemu*
# 2. Run it
- *qemu_system_i386 file="C:/Path/to/FreeMenu.img" format=raw*
