# Usage

## Host mode (default)
```bash
python localdrop.py                      # random 4-digit PIN each run
python localdrop.py --pin 1234           # fixed PIN
python localdrop.py --pin none           # no PIN
python localdrop.py --name "My Laptop"   # name other devices will see
python localdrop.py --port 9000          # change the web port (default 8000)
python localdrop.py --dir D:\Received    # change where files are saved
```

## Send from a terminal
LocalDrop on the other computer must be running.
```bash
python localdrop.py send photo.jpg --pin 1234
python localdrop.py send a.pdf b.zip --to alice --pin 1234
```
- `--to` matches part of the device name.
- `--pin` is the **receiving** device's PIN.
- If several devices match, you choose from a numbered list.

## In the web page
- **Upload:** tap the drop area or drag files in. A progress bar shows each upload.
- **Download:** tap a file name under "Files on this device".
- **Delete:** tap Delete next to a file. This removes it from the host computer.
- **Nearby devices:** other computers running LocalDrop. Open one to send files to it.

## Options summary
| Option | Meaning | Default |
|---|---|---|
| `--pin` | PIN, or `none` | random 4 digits |
| `--port` | Web port | 8000 |
| `--dir` | Folder for received files | `localdrop_files` |
| `--name` | Device name shown to others | computer name |
