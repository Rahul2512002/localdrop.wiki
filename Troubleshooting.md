# Troubleshooting

## The phone cannot open the URL
1. Make sure both devices are on the **same Wi-Fi or hotspot**.
2. Type the URL exactly, including `http://` and the port.
3. Allow Python through Windows Firewall on **private** networks. You can also run this in an Administrator terminal:
   ```bat
   netsh advfirewall firewall add rule name="LocalDrop" dir=in action=allow protocol=TCP localport=8000
   netsh advfirewall firewall add rule name="LocalDrop discovery" dir=in action=allow protocol=UDP localport=48765
   ```
4. In Windows, set your Wi-Fi network profile to **Private**.
5. Some guest or public Wi-Fi networks block devices from talking to each other (client isolation). Use a phone hotspot instead.

## The terminal shows several URLs
Pick the one that starts like your Wi-Fi's addresses (often `192.168.x.x`). Virtual adapters (VPN, Docker, WSL) can add extra ones.

## "No other devices found yet"
- Only computers running LocalDrop appear. Phones and browsers do not.
- UDP port 48765 may be blocked by a firewall or the network.
- Wait about 5 seconds after starting.

## "Cannot start on port 8000"
Another program is using the port. Run with `--port 8001`.

## Wrong PIN or locked out
Wait one minute, or restart LocalDrop to get a new PIN.

## Uploads are slow
Speed depends on Wi-Fi. Move closer to the router or hotspot and use 5 GHz if available.

## iPhone: video opens instead of downloading
Press and hold the file link and choose **Download Linked File**, or open the page in Safari and use the download prompt.
