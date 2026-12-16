# Changelog

## 1.1.0 - 2026-12-16

- MTKClient 2.1.4.1 (was a September 2025 snapshot, 2.0.2).
- Much smaller: 73 MB download instead of 438 MB, about 150 MB unzipped instead of 1.1 GB. Only the libraries MTKClient uses are included, without the duplicate build folders and unused parts of Qt.
- The launchers always use the bundled Python, so another Python on the PC can't get in the way.
- The folder is now called `MTKClientPortable` (it was `MTKCliantPortable`), and the broken `mtkcliant.bat` is gone.
- UsbDk 1.0.22 from the official release.
- `START HERE.txt` in the package, with the button combo for connecting and the full bootloader unlock steps (`da seccfg unlock` and then `da vbmeta 3`), so the phone doesn't end up on "device is corrupt".
- The old ZIP is no longer stored in the repository. Download it from the releases page.

## 1.0.0 - 2026-12-16

First release with the package as a download, instead of only a file in the repository.

- `MTKClientPortable.zip` is attached to the release, so it downloads without Git LFS limits.
- MTKClient snapshot from September 2025, with its own Python 3.12 and the GUI.
- README: a download link at the top, what's inside, and fixed steps (the driver is `usbdk.msi`, not `usbdk.exe`).
