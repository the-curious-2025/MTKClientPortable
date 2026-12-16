# MTKClient Portable

[MTKClient](https://github.com/bkerler/mtkclient) for Windows, ready to run. No Python, no pip, no packages to install: unzip it, install one USB driver, and go.

**[Download MTKClientPortable.zip](https://github.com/the-curious-2025/MTKClientPortable/releases/latest/download/MTKClientPortable.zip)** (438 MB, about 1.1 GB unzipped) · [all releases](https://github.com/the-curious-2025/MTKClientPortable/releases)

## What's inside

- MTKClient, a snapshot from September 2025
- Its own Python 3.12, with every library MTKClient needs, including the GUI (PySide6)
- `usbdk.msi`, the USB driver MTKClient talks to the phone through

Nothing is installed on your computer except the driver. You can keep the folder on a USB stick and run it on another PC.

## How to use it

1. Download `MTKClientPortable.zip` from the link above and unzip it anywhere.
2. Open the `MTKCliantPortable` folder and run **`usbdk.msi`** once. MTKClient can't see the phone without it.
3. Start MTKClient:
   - **`mtk_gui.bat`** opens the window version.
   - **`mtk.bat`** is the command line, and takes the same arguments as `mtk` in the [MTKClient docs](https://github.com/bkerler/mtkclient#usage).
4. Connect the phone in BROM or preloader mode (usually: phone off, hold a volume key, plug in the cable).

## If something doesn't work

- **The phone isn't detected:** make sure `usbdk.msi` finished installing, then try another USB port and cable. Rear ports on a desktop are usually more reliable.
- **Access or driver errors:** run the `.bat` file as Administrator.
- **It worked once and then stopped:** unplug the phone, close MTKClient, and start again from step 3.

Still stuck? [Open an issue](https://github.com/the-curious-2025/MTKClientPortable/issues) with what you ran and what it printed.

## Credits

- MTKClient by [bkerler](https://github.com/bkerler/mtkclient) and its contributors. All the real work is theirs.
- The portable package by [iosi poli](https://github.com/sesese1234).

If this saved you an afternoon of installing Python, a star helps other people find it.

## License

The packaging in this repository is MIT, see [LICENSE](LICENSE). MTKClient inside the ZIP is GPL-3.0, and its full source is included in the package. See the [MTKClient repository](https://github.com/bkerler/mtkclient) for its license.
