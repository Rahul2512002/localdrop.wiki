# How It Works

LocalDrop has three small parts, all in one file.

## 1. Web server (TCP, default port 8000)
Each host runs a tiny HTTP server. The page you see in the browser is served from it, which is why phones need nothing installed.

| Path | Purpose |
|---|---|
| `/` | Web page (or PIN screen) |
| `/up` | Receive a file (raw upload, streamed to disk in 1 MB chunks) |
| `/files` | List files |
| `/dl/<name>` | Download a file |
| `/del/<name>` | Delete a file |
| `/peers` | Nearby devices |

Files are streamed, so large videos do not need to fit in memory.

## 2. Discovery (UDP, port 48765)
Every few seconds each running copy broadcasts a small message: its name, web port and whether it uses a PIN. Other copies listen and keep a list of devices seen in the last 10 seconds. Nothing leaves your local network.

## 3. PIN check
- The PIN is checked in the browser login form. A correct PIN sets a random session cookie.
- The command-line sender sends the PIN in a request header.
- After 5 wrong tries from one address, that address is blocked for one minute.

## Why a shared network is required
Browsers cannot use AirDrop, Quick Share or Wi-Fi Direct. LocalDrop therefore uses ordinary local-network traffic. See [[Sharing Without Wi-Fi]] for ways to create a network with no router or internet.
