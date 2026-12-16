# Getting Started

## Requirements
- Python 3.8 or newer on the computer that hosts files (Mac and most Linux already have it)
- Every device on the **same Wi-Fi or hotspot** (internet is not needed)

## Install
1. Download `localdrop.py` from the repository.
2. Optional: `pip install qrcode` to show a scannable QR code in the terminal.

## First transfer
1. On the host computer run:
   ```bash
   python localdrop.py
   ```
   On Mac and Linux use `python3`.
2. The terminal shows a PIN and one or more URLs such as `http://192.168.1.5:8000`.
3. On your phone or another computer, open that URL in a browser (or scan the QR code).
4. Enter the PIN.
5. Tap **Tap to choose files**, or drag files into the page. The files appear in the host's `localdrop_files` folder.
6. To get a file onto another device, open the same page and tap the file name.

## Stop the app
Press `Ctrl+C` in the terminal.
