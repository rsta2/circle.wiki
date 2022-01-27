## Not compatible devices

It is known, that the following devices do not work or not work without issues with Circle.

### USB devices

| Device | Known issue(s) | Link |
| --- | --- | --- |
| Apple Aluminum Mini Keyboard (ISO) | Requires the setting "usbignore=int3-0-0" in cmdline.txt to work | [Issue minisynth#18](https://github.com/rsta2/minisynth/issues/18) |
| Cherry G84-4100 USB Keyboard | Reports "Transaction failed" error, when directly connected (without USB hub) to Raspberry Pi Zero and does not work | [Issue #255](https://github.com/rsta2/circle/issues/255) |
| HP 1000dpi Laser Mouse | Requires the setting "usbignore=int3-1-1" in cmdline.txt to work | [Issue #273](https://github.com/rsta2/circle/issues/273) |
| Kiwitata gamepad | sample/27-usbgamepad crashes on Raspberry Pi Zero | [Issue #115](https://github.com/rsta2/circle/issues/115) |
| Logitech G403 Gaming Mouse | Continuously reports "Transaction failed" errors on Raspberry Pi Zero W | [Issue #149](https://github.com/rsta2/circle/issues/149) |
| Xbox 360 wired gamepad clone | Stalls, when connected to Raspberry Pi 4B, not useable | [Link](https://github.com/rsta2/circle/blob/master/doc/issues.txt#L22) |
