<h1 align="center">Lanchat</h1>
<h3 align="center">Chat and share files between your PC and phone. Over your own Wi-Fi, nothing else.</h3>

<p align="center">
  <a href="https://github.com/Digvijay05/lanchat/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/Digvijay05/lanchat?label=latest&style=for-the-badge&cacheSeconds=3600"></a>
  <a href="https://github.com/Digvijay05/lanchat/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/Digvijay05/lanchat/total?style=for-the-badge&cacheSeconds=3600"></a>
</p>

A private message channel between your Windows PC and your Android phone. The two devices talk directly over your local network: no account, no server, and no internet needed. Your history stays on your own devices.

## ✨ Features

### 💬 Chat
- Messages, replies, reactions and edits, delivered again automatically when the other device comes back
- Voice notes, photos and videos
- Export a whole chat or a range of messages

### 📁 Share
- Send any file, with download progress
- Android: share from any app, and a quick-settings tile to send your clipboard
- Windows: right-click files → **Send to → Lanchat**, or drag them into the window

### 🔒 Private
- Pair once with a QR code or short code; no sign-up
- App lock with your fingerprint (Windows Hello on the PC)
- No ads, no tracking, no cloud

## 📥 Download

Get both files from **[Releases](https://github.com/Digvijay05/lanchat/releases/latest)**.

### Windows
1. Download `Lanchat-v<version>.msi` and open it.
2. If SmartScreen says it protected your PC, choose **More info → Run anyway**.
3. Open **Lanchat** from the Start menu.

To update, run the new `.msi`. It replaces the old version and keeps your history.

To uninstall, use **Start → Uninstall Lanchat** or **Settings → Apps**. Your chat history is kept in `%APPDATA%\com.example\local_dm`; delete that folder to remove it too.

### Android
1. Download `Lanchat-v<version>.apk` on your phone.
2. Open it from the Files app. The first time, Android asks to allow installs from that app: allow it.
3. If Play Protect warns that the app is unknown, choose **Install anyway**.

To update, install the new APK **over** the existing app. **Never uninstall to update**: uninstalling deletes your chat history.

### Pair
Open Lanchat on both devices, connected to the same Wi-Fi, and scan the QR code shown on the PC with the phone.

### Verify the download
Every release lists each file's SHA-256 in a `.sha256` file. On a PC:

```powershell
Get-FileHash .\Lanchat-v1.0.0.msi -Algorithm SHA256
```

## 📝 Changelog

What changed in each version is in the notes of each [release](https://github.com/Digvijay05/lanchat/releases).

---

<p align="center">© 2026 Thundercrown. All rights reserved. Source code is not public.</p>
