# MeshChirp

[![release](https://img.shields.io/github/v/release/SUM354/MeshChirp?include_prereleases&label=release&color=22c55e&style=flat-square)](https://github.com/SUM354/MeshChirp/releases)
[![license](https://img.shields.io/github/license/SUM354/MeshChirp?color=8b5cf6&style=flat-square)](LICENSE)
[![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)](https://github.com/SUM354/MeshChirp/releases)
[![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)](https://github.com/SUM354/MeshChirp/releases)

A desktop client for the [Meshtastic](https://meshtastic.org) LoRa mesh
network — talk to your radio over serial or TCP and chat/telemetry/inspect
your mesh from a proper desktop app.

> ⬇️ [**Download MeshChirp**](https://github.com/SUM354/MeshChirp/releases)
> — Windows &amp; Linux, with SHA-256 checksums for every build.

> **Alpha status.** This is an early, daily-driver-quality build tested on
> Windows and Linux. It has no auto-update yet, so check back here for new
> releases.

## How to use

### 1. Connect to your radio

Plug in a Meshtastic-compatible radio over USB (or point MeshChirp at a
TCP gateway/WebSocket proxy) and open the app. Pick your serial port in the
connection settings and connect — MeshChirp reads your channels, device
info and the mesh around you automatically.

![Connecting to your radio over serial or TCP](screenshots/connect.png)

### 2. Chat on your channels

Your radio's real channels show up on the left. Tap one and join the
conversation — MeshChirp shows delivery confirmations on your own messages,
and every thread supports quoting, pinning, forwarding and full-text
search. Say goodbye to phone-screen meshtastic.

![Channel conversation with delivery confirmations](screenshots/chat.png)

Direct messages work node-to-node (optionally on an encrypted channel),
with live E2E/ACK status on each message you send.

![Direct message with delivery ACKs](screenshots/direct-messages.png)

### 3. Nodes, signals and routes

The **Nodes** tab is your live fleet view: signal bars, SNR, battery, hop
distance and recency at a glance. Open any node's dossier to fire
on-demand requests straight at the device — position, telemetry,
traceroute, node info.

![Node fleet list with the node dossier open](screenshots/nodes.png)

The **Signal** tab charts each node's SNR/RSSI history and can trace the
actual route a packet took across the mesh — try it with a traceroute
request.

![Per-node SNR history and route trace](screenshots/signal.png)

### 4. See your mesh on the map

Nodes that broadcast a position land on a live map with role-colored
markers, signal range rings, movement trails and rich popups.

![Live mesh map with node markers and routes](screenshots/map.png)

### 5. Watch every packet

The **Packets** tab is a live decoder for everything the radio hears —
decoded and encrypted packets alike, timestamped with SNR, hops and port
— with search and pause.

![Live packet inspector](screenshots/packets.png)

## Download

Grab the latest release from the **Releases** page of this repo:

- **Windows**: `.msi` installer or the NSIS `setup.exe`
- **Linux**: AppImage (chmod +x and run), `.deb`, or `.rpm`
- **macOS**: not built — no Mac hardware in the development environment

For each release, verify the download against the file's SHA-256 checksum
published alongside the binaries.

> **Linux system requirement.** The Linux bundles are built on Ubuntu 24.04
> and link against glibc 2.39, so they need a reasonably recent distro —
> roughly Ubuntu 24.04+ / Debian 13+ / Fedora 40+ / Arch (current). Older
> LTS releases like Ubuntu 22.04 (glibc 2.35) may fail to launch because the
> required `GLIBC_2.39` symbol isn't present. If you're on an older distro,
> upgrading, or running a newer base is required.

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