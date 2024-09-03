## Compatible devices

The following devices have been tested successfully with Circle.

### USB audio streaming devices

| Device | Configuration |
| --- | --- |
| ASUS XONAR U5 | `soundopt=24` in *cmdline.txt* (optional) |
| C-Media PD552 | none |
| RME Babyface Pro | `soundopt=24` in *cmdline.txt* |
| TASCAM Model 12 | `soundopt=24` in *cmdline.txt* |
| Unitek Y-247A | none |
| ZOOM R8 | `soundopt=24` in *cmdline.txt* |

## Not compatible devices

It is known, that the following devices do not work or not work without issues with Circle.

### USB devices

| Device | Known issue(s) | Link |
| --- | --- | --- |
| Cherry G84-4100 USB Keyboard | Reports "Transaction failed" error, when directly connected (without USB hub) to Raspberry Pi Zero and does not work | [Issue #255](https://github.com/rsta2/circle/issues/255) |
| Kiwitata gamepad | sample/27-usbgamepad crashes on Raspberry Pi Zero | [Issue #115](https://github.com/rsta2/circle/issues/115) |
| Logitech G403 Gaming Mouse | Continuously reports "Transaction failed" errors on Raspberry Pi Zero W | [Issue #149](https://github.com/rsta2/circle/issues/149) |
| Xbox 360 wired gamepad clone | Stalls, when connected to Raspberry Pi 4B, not useable | [Link](https://github.com/rsta2/circle/blob/master/doc/issues.txt#L22) |
