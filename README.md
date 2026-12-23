<div align="center">

# Momentum

**A 100% offline Android focus timer, app blocker, and distraction shield.**

Zero `INTERNET` permission. Zero ads. Zero accounts. Zero tracking. Everything stays strictly on your device.

[**⬇️ Download v1.0.2**](https://github.com/YadneshMane/Momentum/releases/latest) · [**🛡️ VirusTotal Report**](https://www.virustotal.com/gui/file/fbed16af39354625094a8a9a51f59c2d0f6ffe072635382361d636261f0c3092) · [**📋 All Releases**](https://github.com/YadneshMane/Momentum/releases)

</div>

---

## ✨ Features

| Feature | What It Does |
| :--- | :--- |
| ⏱️ **Focus Timer** | Clean, customizable focus & break sessions with a live ring, daily goal tracking, and optional **Keep screen on** |
| 🔔 **Live Notification Card** | Always-on control card synced to your theme — shows daily progress, streak, live countdown, rotating micro-quotes, quick buttons (**Start Focus**, **Study ON/OFF**, **Pause/Resume**, **End**), swipe-to-restore, and an **Accessibility watchdog** |
| 🛡️ **App Blocking** | Blocks distracting apps you pick while Blocking is active, plus daily app limits |
| ⚡ **Shorts & Feeds Blocker** | Stops endless scrolling in **YouTube Shorts**, **Instagram Reels**, and **Snapchat Spotlight** |
| 📺 **YouTube Study Mode** | Keep YouTube focused on your chosen study channels inside the real YouTube app — keeps Home, Search, speed, captions & fullscreen while blocking Shorts and non-allowed videos (zero PiP kick-out!) |
| 🌐 **Block Websites** | Offline protection against **211+ adult domains**, harmful/phishing patterns, and your custom blocklist across major Android browsers |
| 📊 **Insights & History** | 7-day focus rhythm, daily goal progress, and local session history |
| 🧭 **3D Stacked Menu** | Tap the Momentum logo on **Home** for a smooth 3D side menu with focused pages for **Permissions**, **Advanced protection**, **Appearance**, **Data & privacy**, and **About** |
| 🎨 **7 Live Themes** | **Dark / Light / System** modes with 7 gradient palettes + **Lite, Standard, and Ultra** visual effects (auto-recommends the best tier for your phone) |

---

## 📥 Download & Install

1. Go to [**Releases**](https://github.com/YadneshMane/Momentum/releases/latest).
2. Download **`Momentum-release.apk`** (~2.5 MB).
3. Install it on your Android device (**Android 8.0+ / API 26+**).

- **Updating from `v1.0.0` or `v1.0.1`?** Install **`Momentum-release.apk`** straight over your existing app — same `CN=Momentum` signing key, **zero data loss**.

<details>
<summary><b>⚠️ Seeing a Google Play Protect warning in India? (Read this)</b></summary>

Because Momentum uses Android's **Accessibility API** to block apps, Shorts, YouTube distractions, and websites (**with zero `INTERNET` permission**), APKs downloaded through Chrome in India trigger Google Play Protect's **Enhanced Fraud Protection** — even for 100% legitimate offline apps.

**Safe ways to install:**
- Use **[Obtainium](https://obtainium.imranr.dev/)**, **Shizuku**, or **`adb install -r Momentum-release.apk`** (skips the browser download flag), **or**
- Open **Play Store → Profile → Play Protect → ⚙️ →** temporarily turn **OFF** *Scan apps with Play Protect* → install **`Momentum-release.apk`** → **immediately turn it back ON**.

You can verify the exact APK independently via the [**VirusTotal Scan Report**](https://www.virustotal.com/gui/file/fbed16af39354625094a8a9a51f59c2d0f6ffe072635382361d636261f0c3092) and checksums below.

</details>

<details>
<summary><b>🔔 Get notified when new updates drop</b></summary>

Since Momentum is **100% offline**, it never checks the internet for updates in the background. To get notified automatically:
- **On GitHub:** Tap **Watch → Custom → Releases** at the top of this repo.
- **On Android:** Add `https://github.com/YadneshMane/Momentum` to **[Obtainium](https://obtainium.imranr.dev/)** for one-tap update alerts and installs.

</details>

---

## 🛡️ Privacy & Security

Momentum is built to be **100% offline by design**:
- **No `INTERNET` permission** — the app cannot send any data off your phone.
- **No ads, trackers, analytics, or accounts.**
- **No SMS, call, contact, location, camera, or microphone permissions.**
- All sessions, blocked lists, themes, and preferences stay strictly in local device storage — and you can wipe everything anytime via **Settings → Data & privacy → Delete All Local Data**.

### Verification (`v1.0.2`)

| Check | Value |
| :--- | :--- |
| **Package Name** | `com.momentum.app` |
| **VirusTotal Report** | [View Scan Report](https://www.virustotal.com/gui/file/fbed16af39354625094a8a9a51f59c2d0f6ffe072635382361d636261f0c3092) |
| **APK SHA-256 (`v1.0.2`)** | `fbed16af39354625094a8a9a51f59c2d0f6ffe072635382361d636261f0c3092` |
| **Signing Certificate** | `CN=Momentum` |
| **Cert SHA-256** | `5b4edd8412ff3bf2be9c5c168fad3488eafdf8db737171f08b663eceebf604b0` |

---

## Permissions

<details>
<summary><b>Click to view every permission Momentum uses</b></summary>

| Permission | Purpose |
| :--- | :--- |
| `Accessibility Service` *(user opt-in)* | Detects selected blocked apps, Shorts/Reels/Spotlight, non-allowed YouTube videos in Study Mode, and blocked websites — strictly on-device |
| `Usage Access` *(user opt-in)* | Shows daily screen-time stats & app limits |
| `POST_NOTIFICATIONS` | Live focus countdown & interactive Momentum notification card |
| `FOREGROUND_SERVICE` / `DATA_SYNC` | Keeps active focus sessions running reliably |
| `RECEIVE_BOOT_COMPLETED` | Restores active timer alarms after a device reboot |
| `WAKE_LOCK` | Ensures focus timer completion fires accurately |

**Not requested:** `INTERNET`, `ACCESS_NETWORK_STATE`, `SYSTEM_ALERT_WINDOW`, `READ_SMS`, `READ_CALL_LOG`, `READ_CONTACTS`, `CAMERA`, `RECORD_AUDIO`, or `LOCATION`.

</details>

---

## 💡 Tips for Best Reliability

- Set **Battery optimization → Unrestricted** for Momentum in App info.
- Turn **Pause app activity if unused → OFF**.
- Lock Momentum in your **Recents** screen (prevents aggressive OEM battery killers from turning Accessibility off).
- On **Android 13+**, enable **Allow restricted settings** once in `App info → ⋮` before turning on Accessibility.

---

## 🔮 Roadmap

- **v1.0.3:** **Strict Mode** *(currently locked on the Blocking tab)* — lock active focus sessions so you can't exit early.
