# Security

## What the PIN does
- Stops other people on the network from seeing, downloading or uploading files.
- Blocks an address for one minute after 5 wrong attempts.

## What it does not do
- **No encryption.** Files and the PIN travel over plain HTTP. Someone who can capture network traffic on the same network could read them.
- The PIN is short. Do not rely on it on a public or crowded network.
- Discovery messages are visible to everyone on the network (device name and port only).

## Recommendations
- Use it on your own hotspot or home network, not public Wi-Fi.
- Do not use `--pin none` unless you are alone on the network.
- Delete files you no longer need, because the host keeps them in `localdrop_files`.
- Do not forward port 8000 through your router to the internet.
- Stop the app (`Ctrl+C`) when you finish.
