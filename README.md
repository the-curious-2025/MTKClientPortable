# MTKClient Portable

[MTKClient](https://github.com/bkerler/mtkclient) for Windows, ready to run. No Python, no pip, no packages to install: unzip it, install one USB driver, and go.

**[Download MTKClientPortable.zip](https://github.com/the-curious-2025/MTKClientPortable/releases/latest/download/MTKClientPortable.zip)** (73 MB, about 150 MB unzipped) · [all releases](https://github.com/the-curious-2025/MTKClientPortable/releases)

Use the link above. The green "Code > Download ZIP" button only gives you this page's files, not the tool.

## What's inside

- MTKClient 2.1.4.1
- Its own Python 3.12, with only the libraries MTKClient needs, including the GUI (PySide6)
- `UsbDk_1.0.22_x64.msi`, the USB driver MTKClient talks to the phone through (official, signed by Red Hat)
- `START HERE.txt` with the steps below

Nothing is installed on your computer except the driver. You can keep the folder on a USB stick and run it on another PC. Paths with spaces or Hebrew letters are fine.

## How to use it

1. Download `MTKClientPortable.zip` from the link above and unzip it anywhere.
2. Open the `MTKClientPortable` folder and run **`UsbDk_1.0.22_x64.msi`** once. MTKClient can't see the phone without it. (Older posts call it `usbdk.exe`, it's this file.)
3. Start MTKClient:
   - **`mtk_gui.bat`** opens the window version.
   - **`mtk.bat`** is the command line, and takes the same arguments as `mtk` in the [MTKClient docs](https://github.com/bkerler/mtkclient#usage).
4. Turn the phone fully off, hold both volume buttons and plug in the cable. If nothing happens, try only volume up, or only volume down. It differs between phones.

## Unlocking the bootloader

Unlocking erases the phone. On most phones with Android 9 or newer you also have to turn off verified boot right after, or the phone stops at "device is corrupt" / "dm-verity corruption". The "Unlock bootloader" button in the GUI only does the first part, so use the command line:

```
mtk.bat da seccfg unlock
mtk.bat da vbmeta 3
```

Already stuck on "device is corrupt"? Connect the phone the same way and run only `mtk.bat da vbmeta 3`. The "orange state" warning you'll see on every boot afterwards is normal for an unlocked phone.

## If something doesn't work

- **The folder looks empty after unzipping:** you downloaded the repository instead of the release. Use the download link at the top.
- **The phone isn't detected:** make sure the UsbDk installer finished, then try another USB port and cable. Rear ports on a desktop are usually more reliable.
- **A command keeps waiting for the phone:** unplug it, turn it off, and connect it again holding the volume buttons.
- **"fuse library not installed":** only a notice about an optional mount feature. Reading and writing the phone work without it.

Still stuck? [Open an issue](https://github.com/the-curious-2025/MTKClientPortable/issues) with what you ran and what it printed.

## Credits

- MTKClient by [bkerler](https://github.com/bkerler/mtkclient) and its contributors. All the real work is theirs.
- The portable package by [iosi poli](https://github.com/sesese1234).

If this saved you an afternoon of installing Python, a star helps other people find it.

## License

The packaging in this repository is MIT, see [LICENSE](LICENSE). MTKClient inside the ZIP is GPL-3.0, and its full source is included in the package. See the [MTKClient repository](https://github.com/bkerler/mtkclient) for its license.
