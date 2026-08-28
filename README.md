# MeshChirp

A desktop client for the [Meshtastic](https://meshtastic.org) LoRa mesh
network — talk to your radio over serial or TCP and chat/telemetry/inspect
your mesh from a proper desktop app.

> **Alpha status.** This is an early, daily-driver-quality build tested on
> Windows and Linux. It has no auto-update yet, so check back here for new
> releases.

## Download

Grab the latest release from the **Releases** page of this repo:

- **Windows**: `.msi` installer or the NSIS `setup.exe`
- **Linux**: AppImage (chmod +x and run), `.deb`, or `.rpm`
- **macOS**: not built/tested yet

For each release, verify the download against the file's SHA-256 checksum
published alongside the binaries.

## Features

- Connect over **serial or TCP** (any Meshtastic-compatible radio), with
  auto-reconnect and persisted settings
- **Multi-channel chat** on your device's real channels + **direct messages**
  to any node — with delivery ACKs, quoting, pinning, forwarding and
  full-text history search
- **Notifications**: system toasts, per-channel/per-node mute bells, Do Not
  Disturb, unread badges, tray icon
- **Nodes**: live device list with signal bars, SNR, battery, hop distance
  and recency filters; a dossier per node with on-demand position /
  telemetry / traceroute / node-info requests (channel-aware)
- **Telemetry**: battery, voltage, channel utilization, environment sensors
- **Signal**: per-node SNR/RSSI history + on-demand route trace visualization
- **Map**: live node positions with role-colored markers, signal rings,
  movement trails and rich popups
- **Packets**: live decoded-packet inspector for every heard packet
  (encrypted included), with search/pause
- **Contacts**: share nodes via official Meshtastic `SharedContact` links,
  interoperable with the mobile apps

## Requirements

- A Meshtastic device/radio you can reach over a serial port or TCP
  (e.g. through a Meshtastic gateway/WebSocket proxy)
- No registration, cloud, or account needed — everything talks to your
  radio directly.

## Known gaps (alpha)

- Not yet: writing mesh configuration from the app, multi-device
  connections at once, in-chat image transfer
- Windows taskbar badge shows a dot (not an exact unread count)
- Remote nodes' firmware version round-trip not yet surfaced

## License

MIT — see [LICENSE](LICENSE).