<div align="center">

<img src="assets/banner.jpg" alt="QueueMic — Sing Together. In Perfect Sync." width="100%" />

<br />
<br />

<img src="assets/icon.png" alt="QueueMic App Icon" width="88" />

# QueueMic

**Offline-first collaborative karaoke for Android — sing together in perfect sync over local Wi-Fi or mobile hotspot, no internet required after setup.**

[![Latest Release](https://img.shields.io/github/v/release/ZentreLinkCore/QueueMic?label=Release&color=8B5CF6)](https://github.com/ZentreLinkCore/QueueMic/releases/latest)
[![Platform](<https://img.shields.io/badge/Platform-Android%20(arm64)-06B6D4>)](https://github.com/ZentreLinkCore/QueueMic/releases/latest)
[![Mode](https://img.shields.io/badge/Mode-Offline%20Standalone-10B981)](#features)

[Download Latest APK](https://github.com/ZentreLinkCore/QueueMic/releases/latest) · [How to Install](#how-to-install-android) · [How to Use](#how-to-use) · [FAQ & Troubleshooting](#faq--troubleshooting)

</div>

> **Note:** This repository hosts official **QueueMic** releases, changelogs, and user documentation. The application source code is maintained privately.

---

## Download

| Version           | File                  | Platform                   | Release Notes                                                                    |
| ----------------- | --------------------- | -------------------------- | -------------------------------------------------------------------------------- |
| **v1.0.0** (Beta) | `QueueMic-v1.0.0.apk` | Android 8.0+ (`arm64-v8a`) | [View Release Notes](https://github.com/ZentreLinkCore/QueueMic/releases/latest) |

> **Always download from [GitHub Releases](https://github.com/ZentreLinkCore/QueueMic/releases)** to make sure you get the official build.

---

## Features

- **100% Offline Karaoke Party** — Search, queue, sync, and play songs with zero internet connection after your song library is prepared.
- **Phone-to-Phone Local Hosting** — One Android phone acts as the Host TV/player; guests join directly over the same Wi-Fi or mobile hotspot by scanning a QR code.
- **Automatic Song Playback** — First song starts automatically on an empty queue, newly added songs wait in the queue without interrupting playback, and **Next** / song completion auto-plays the next track.
- **Built-in Song Library Setup** — Download the complete song library once from the cloud (48 packs / 47,997 songs) with resume & retry support, or import directly from local/USB storage.
- **Background Videos & PiP** — Looping muted background videos behind synced lyrics, plus Android Picture-in-Picture (PiP) that automatically closes open modals when minimized.
- **Persistent Nickname & Library** — Your singer nickname and downloaded/imported songs stay saved after closing rooms or restarting the app.

---

## How to Install (Android)

1. Open the [**Latest Release**](https://github.com/ZentreLinkCore/QueueMic/releases/latest) page on your Android phone.
2. Under **Assets**, tap **`QueueMic-v1.0.0.apk`** to download.
3. Tap the downloaded APK file.
4. If prompted by Android, enable **Allow from this source** (Install unknown apps) for your browser or Files app.
5. Tap **Install**, then open **QueueMic**.

---

## How to Use

### Step 1 — Prepare the Offline Song Library (One-Time Setup)

When you tap **Host a Party Room** or **Join as Singer** for the first time, QueueMic asks you to prepare the offline song library using **either** option:

#### Option A: Download All Songs (Cloud — Recommended)

1. Connect to Wi-Fi (recommended; allow ~2.3 GB free space).
2. Tap **Download All Songs**.
3. Keep the app open while progress tracks **total, completed, and remaining songs**.
4. If your connection drops, completed packs stay saved — simply tap **Resume Download** or **Retry Download** when back online.

#### Option B: Direct Song Import (Optional — USB / Local Storage)

If you already have an offline QueueMic song library package on your device:

1. Copy and extract the song library archive onto your phone storage.
2. In **Song Library Setup**, tap the **Direct Song Import (Optional)** label to expand it, then tap **Choose Library Folder**.
3. Select the extracted library folder (any folder name is supported) and tap **Import Song Library**.
4. Review the **Import Validation Results** (imported, duplicates skipped, invalid, and missing). If any files are missing, tap **Download Missing Files**.

> Once your song library is ready (via Cloud Download or Direct Import), QueueMic skips setup automatically on future visits. You can tap **Manage** anytime to **Verify & Update Library** without re-downloading existing packs.

---

### Step 2 — Set Your Singer Nickname (One-Time Setup)

After the song library is ready:

1. If you have not set a nickname yet, the **Set Your Singer Nickname** modal appears automatically.
2. Enter a nickname (2–30 characters) and pick your avatar color — or tap randomize.
3. Your nickname is saved locally on your phone, so you will not need to enter it again.

---

### Step 3 — Host a Party Room

1. Connect your Host phone to a Wi-Fi network **or** turn on your phone's **Mobile Hotspot** (no internet required).
2. Tap **Host a Party Room** → enter a room name → tap **Start Standalone Host**.
3. Tap the **QR** button in the top bar so guests can scan and join.
4. _(Optional)_ Connect your Host phone to a speaker or TV for louder audio.

---

### Step 4 — Join as a Singer (Guest)

1. Connect your phone to the **same Wi-Fi or Host's Mobile Hotspot**.
2. Open **QueueMic** → tap **Join as Singer**.
3. Pick your avatar color, then tap **Open QR Camera Scanner** to scan the Host's QR code (or enter the 6-character room code when available).
4. Search songs and tap to add them to the queue!

---

### Step 5 — Queue & Playback Controls

- **Adding the first song** on an empty queue starts playback automatically.
- **Adding more songs** while a song is playing keeps them queued in order.
- **Clicking Next** or **finishing a song** automatically plays the next song in the queue.
- **When the queue is empty**, the player returns to the **STAGE IS READY** standby screen.
- **Ending a room** cleans up playback and session state completely so starting a new room works immediately with zero delays.

---

## Updating to a New Version

1. Download the newest `QueueMic-vX.Y.Z.apk` from [Releases](https://github.com/ZentreLinkCore/QueueMic/releases/latest).
2. Tap the APK and choose **Update** (do **not** uninstall first — updating keeps your downloaded songs and saved nickname).

---

## FAQ & Troubleshooting

<details>
<summary><b>"App not installed" or signature conflict error</b></summary>
If you previously installed a test build signed with a different key, uninstall the old QueueMic app first, then install the official APK. (Note: uninstalling clears locally saved songs and nickname.)
</details>

<details>
<summary><b>Guest phone cannot connect to Host room</b></summary>
Make sure both phones are on the **exact same Wi-Fi network** or connected to the **Host phone's Mobile Hotspot**, and re-scan a fresh QR code from the Host screen.
</details>

<details>
<summary><b>Download stopped mid-way or ran out of space</b></summary>
Completed packs are saved automatically. Free up storage if needed and tap **Resume Download** — verified packs are skipped and never downloaded twice.
</details>

<details>
<summary><b>Songs are not available after restarting the app</b></summary>
Open **Song Library Setup** to check validation results. If files were moved or deleted outside the app, tap **Download Missing Files** or re-import your folder.
</details>

---

## Release History

### [v1.0.0] — 2026-12-24 (Initial Beta Release)

- Focused on a stable **Offline Standalone Mode** by default.
- Fixed automatic playback on first song added, **Next**, natural song end, and empty-queue idle return.
- Added required **Song Library Setup** with total/completed/remaining song counts, pause/resume/retry, and file validation.
- Added optional **Direct Song Import** for offline QueueMic song library packages with automatic validation and missing-file recovery.
- Improved **Nickname Setup** flow to trigger after Song Library Setup and persist across room exits and app restarts.
- Fixed Guest **Picture-in-Picture (PiP)** clipping and auto-closed open modals when entering PiP on both Host and Guest.
