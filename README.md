# ChemFoam

### What is this?
ChemFoam is a high-performance, zero-UI remote desktop application that streams your Mac screen to any device with near-zero latency. It allows you to view and remotely operate your macOS desktop from any phone, tablet, or PC without installing any client software. Everything runs directly in full-screen through any modern web browser with instant touch, mouse, and keyboard synchronization.

---

### How it works
1. **Screen Capture**: The native macOS host captures your display at up to 60 FPS with Apple's `ScreenCaptureKit`.
2. **Hardware Video Encoding**: Frames are encoded to H.264 on the Mac's hardware encoder (VideoToolbox, low-latency mode) and decoded in the browser with WebCodecs, using ~10x less bandwidth than JPEG. Browsers without WebCodecs (or plain-`http` LAN links, which aren't a secure context) automatically fall back to JPEG.
3. **Adaptive Streaming**: If a viewer's network can't keep up, the server skips ahead to a fresh keyframe instead of building up lag and lowers the bitrate (1–10 Mbps), then probes back up when the network recovers.
4. **Low-Latency Path**: The encoder emits every frame immediately (no frame delay or reordering). The browser draws each frame the moment it's decoded on a low-latency canvas. Input is sent the instant it happens. Add `&stats=1` to any link to see live latency, decode time, network round trip, FPS and bitrate.
5. **Adaptive Transport (WebRTC / UDP)**: The viewer picks the best path automatically:
   - **Same Wi-Fi, with hardware decoding:** a WebSocket with WebCodecs. This is the lowest latency (about 14 ms) on a clean LAN.
   - **Over the internet, or a plain-`http` LAN page:** **WebRTC over UDP, peer-to-peer.** Lost packets are re-sent individually (NACK) instead of freezing the stream like TCP does. Mouse and keyboard input also travel over the peer-to-peer data channel. The browser is told to play frames immediately (jitter buffer target 0).
   - **If no UDP path can be found within 8 s** (for example strict corporate firewalls or symmetric NAT), it falls back to the WebSocket stream automatically.

   You can force a mode with `&transport=webrtc` or `&transport=ws`. STUN servers (`CHEMFOAM_STUN`, default Google + Cloudflare) are used only to discover your public address; no video passes through them.
6. **Instant Cursor**: The cursor isn't baked into the video. The viewer draws it locally the moment you move, and the Mac streams its real cursor position at 120 Hz, so movement made directly on the Mac shows up smoothly on the viewer too.
7. **Remote Input**: Taps, clicks, double-clicks, drags, scrolls and keystrokes are injected into macOS via CoreGraphics (`CGEvent`).

---

### How to Set Up & Run

#### 1. Prerequisites
- **macOS:** macOS 13.0 (Ventura) or newer
- **Node.js:** v18 or newer
- **macOS System Permissions** (required by macOS security):
  - **Screen Recording:** Go to `System Settings` → `Privacy & Security` → `Screen & System Audio Recording` and ensure your Terminal / IDE is enabled.
  - **Accessibility:** Go to `System Settings` → `Privacy & Security` → `Accessibility` and ensure your Terminal / IDE is enabled (allows remote mouse and keyboard control).

#### 2. Install & Build (One-Time Setup)
In the project directory, run:
```bash
# Install server dependencies
cd server && npm install && cd ..

# Compile the native macOS host
npm run build:host
```

#### 3. Start ChemFoam (1-Click)
Start the background daemon:
```bash
./start.sh
```
*(Or run `npm start`)*

> **Note:** Once started, you can safely close your terminal window. ChemFoam runs independently in the background.

#### 4. Connect From Any Device
`./start.sh` (and `./status.sh`) print your links. Each contains a private **access key** (`?k=...`, stored in `.chemfoam-token`); without it, connections are refused. **Anyone with the link can control your Mac, so keep it private.** Delete `.chemfoam-token` and restart to rotate the key.

- **This Mac:** `http://localhost:3000/?k=<key>`
- **Same Wi-Fi, fast (recommended):** `https://<your-mac-ip>:3443/?k=<key>`. This link uses hardware H.264, with about 14 ms from capture to display. The certificate is self-signed and generated on your Mac (in `.chemfoam-tls/`), so on the first visit tap *Advanced / Show details* → *Proceed / Visit website*.
- **Same Wi-Fi, basic:** `http://<your-mac-ip>:3000/?k=<key>` (JPEG fallback, for browsers that refuse the certificate)
- **Any network (mobile data, other Wi-Fi, anywhere):** install Cloudflare's tunnel client once with `brew install cloudflared`. `./start.sh` then also prints an `https://<random>.trycloudflare.com/?k=<key>` link. It uses H.264, so it is the best-quality link even on your own Wi-Fi. The address changes every time ChemFoam restarts. Set `CHEMFOAM_TUNNEL=0` to disable it.

---

### Keyboard Shortcuts
Install once with `./install-shortcuts.sh`. The helper starts automatically at login.

| Shortcut | Action |
|---|---|
| **⌃⌥⌘R** (Control+Option+Command+R) | Start / restart ChemFoam. The any-network link is copied to your clipboard and a notification says when it's live |
| **⌃⌥⌘S** | Stop ChemFoam |
| **⌃⌥⌘L** | Copy the current link to the clipboard |

**One-time setup:** ChemFoam started from a shortcut runs under the **"ChemFoam Hotkeys"** app, so turn it on in *System Settings → Privacy & Security* under both **Screen & System Audio Recording** and **Accessibility**. The first ⌃⌥⌘R opens the right pane for you. Re-running `./install-shortcuts.sh` may require approving it again. To remove the shortcuts, run `./uninstall-shortcuts.sh`.

### Useful Commands

| Task | Command |
|---|---|
| **Check Status & Links** | `./status.sh` *(or `npm run status`)* |
| **Stop ChemFoam** | `./stop.sh` *(or `npm stop`)* |
| **Start in Foreground** | `./run.sh` *(stops automatically when pressing `Ctrl+C`)* |
