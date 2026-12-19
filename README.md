# AirBridge

**Zero-account local Wi-Fi PC + Phone ecosystem with QR pairing.**

AirBridge connects your Windows PC and Android phone directly over your local Wi-Fi network — no cloud, no accounts, and no subscriptions required.

## What AirBridge Can Do

- **QR Code Pairing** — Instantly connect your phone and PC by scanning a QR code on the same Wi-Fi network.
- **Fast File & Photo Transfer** — Send files and photos between PC and phone over LAN. Received files are saved automatically to `Downloads/AirBridge` (and photos to `Downloads/AirBridge/Photos`).
- **Clipboard Sync** — Share text and clipboard contents between devices in real time over WebSocket.
- **Remote Trackpad & Control** — Use your phone screen as a wireless trackpad for your PC.
- **Phone as PC Webcam** — Stream your phone camera to your Windows PC as a virtual webcam (via the included UnityCapture virtual camera driver scripts in `native/virtualcam/`).
- **Notifications & Live Status** — Mirror phone notifications and view live transfer/connection status with the Android background service and speed graph.
- **Backup Manager** — Built-in backup management between your phone and PC (`src/backup.js`).
- **Desktop & Mobile Interfaces** — Dedicated PC dashboard (`public/pc`), mobile web app/PWA (`public/mobile`), native Windows launcher (`AirBridge.exe`), and native Android app (`android/`).

## Quick Install (For Other Users)

### 1. Download & Run on Windows PC
1. Download **`AirBridge.exe`** from this repository.
2. Double-click **`AirBridge.exe`** (or run **`Start-AirBridge.bat`** / **`AirBridge-Silent.vbs`**) to start AirBridge.
   - No Node.js or build steps required.

### 2. Download & Install on Android Phone
1. Download **`AirBridge.apk`** from this repository onto your Android phone.
2. Tap the file to install it (allow "Install unknown apps" if prompted).
3. Open **AirBridge** on your phone.

### 3. Optional: Virtual Webcam Setup (Windows)
To use your phone as a webcam in apps like Zoom, Teams, or OBS:
1. Open `native/virtualcam/`
2. Right-click **`InstallAirBridgeWebcam.bat`** and **Run as administrator**.
3. To remove it later, run **`UninstallAirBridgeWebcam.bat`** as administrator.

## How to Pair
1. Make sure your PC and phone are connected to the **same Wi-Fi network**.
2. Start AirBridge on your PC.
3. Open the AirBridge Android app (or mobile web UI) on your phone.
4. Scan the **QR code** displayed on the PC screen.
5. You're connected!

## Project Structure

```text
airbridge/
├── android/            # Native Android app source, manifest, resources & build script
├── native/             # Windows helper (C#) and virtual webcam driver scripts
├── public/
│   ├── mobile/         # Mobile web app (PWA)
│   └── pc/             # PC dashboard web UI
├── src/
│   ├── server.js       # Express + WebSocket server, QR pairing, file transfers
│   ├── launcher.js     # Desktop app launcher
│   ├── backup.js       # Backup manager
│   ├── network.js      # LAN IP detection & firewall helper
│   ├── store.js        # Local state storage
│   └── win-bridge.js   # Bridge to native Windows helper
├── test/               # Smoke tests
├── Start-AirBridge.bat # Quick launcher for Windows
├── AirBridge-Silent.vbs# Silent launcher for Windows
└── package.json        # Node.js dependencies & scripts
```

## License

MIT
