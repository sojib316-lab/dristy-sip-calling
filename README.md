<div align="center">

# 📞 Dristy SIP Calling

### Simple. Fast. Connected.

**A lightweight, native Android SIP softphone** with real VoIP calling, multi-account management, contacts and call history — built with Kotlin, Jetpack Compose and the Linphone SDK.

<br />

[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#download)
[![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](#tech-stack)
[![SIP](https://img.shields.io/badge/SIP-Linphone%20SDK-0ea5e9?style=for-the-badge)](#features)
[![Build APK](https://img.shields.io/github/actions/workflow/status/sojib316-lab/dristy-sip-calling/build-apk.yml?style=for-the-badge&label=APK%20Build)](https://github.com/sojib316-lab/dristy-sip-calling/actions/workflows/build-apk.yml)
[![Latest Release](https://img.shields.io/github/v/release/sojib316-lab/dristy-sip-calling?style=for-the-badge&color=22c55e)](https://github.com/sojib316-lab/dristy-sip-calling/releases/latest)
[![GitHub stars](https://img.shields.io/github/stars/sojib316-lab/dristy-sip-calling?style=for-the-badge&color=f59e0b)](https://github.com/sojib316-lab/dristy-sip-calling/stargazers)

### [⬇️ Download the APK](https://github.com/sojib316-lab/dristy-sip-calling/releases/latest)

**[Features](#features) · [Download](#download) · [Getting Started](#getting-started) · [Build It Yourself](#build-it-yourself) · [Tech Stack](#tech-stack)**

</div>

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| 📞 | **Real SIP voice calling** | Native SIP signaling & audio powered by the Linphone SDK (`5.3.77`) |
| 👥 | **Multi-account support** | Register and manage multiple SIP accounts in one app |
| 🔀 | **UDP / TCP / TLS transports** | Optional proxy & outbound proxy, STUN/ICE NAT traversal |
| 🔄 | **Auto re-registration** | Reconnects automatically when your network changes (Wi-Fi ⇄ mobile data) |
| 🔐 | **Encrypted credentials** | SIP passwords encrypted at rest with Android Keystore AES-256-GCM |
| 🛡️ | **Secure media** | Strict TLS certificate verification, configurable SRTP / DTLS encryption |
| 🎧 | **Full in-call controls** | Mute, hold/resume, DTMF keypad, earpiece / speaker / headset / Bluetooth routing |
| 📇 | **Contacts & favourites** | Android contacts integration plus manual in-app SIP contacts |
| 🕘 | **Searchable call history** | Incoming, outgoing, missed, rejected and failed calls |
| 🔔 | **Background incoming calls** | Optional foreground SIP service keeps you reachable, with full-screen incoming call alerts |
| 🎨 | **Modern Material 3 UI** | Dialer, recents, contacts, favourites, accounts and settings — all in Jetpack Compose |

---

## 📥 Download

1. Go to the **[latest release](https://github.com/sojib316-lab/dristy-sip-calling/releases/latest)**.
2. Download **`Dristy-SIP-Calling.apk`**.
3. Install it on your Android phone (**Android 8.0 / API 26 or newer**). Android may ask you to allow installs from your browser or file manager the first time.

> This is a **debug build** signed with a debug keystore — ideal for testing and personal use.

Every push automatically builds a fresh APK with GitHub Actions and publishes it as a new release, so the download above is always the latest version. ✅

---

## 🚀 Getting Started

1. Launch **Dristy SIP Calling** and tap **Add SIP Account** (or **Settings → SIP Accounts → +**).
2. Enter your SIP **username**, **password**, **domain/server** (e.g. Asterisk, FreeSWITCH, Kamailio, or a `sip.linphone.org` account), **port** (`5060` for UDP/TCP, `5061` for TLS) and **transport**.
3. Tap **Save & Register** — the status pill on the Dialer turns green (**Registered**) when you're connected.
4. Dial an extension (e.g. `1002`) or a full SIP URI (e.g. `sip:echo@example.com`) and tap the green **Call** button. 🎉

---

## 🛠️ Build It Yourself

You will need **JDK 17** and the **Android SDK**. The app source is packaged in `dristy-sip-calling.zip`:

```bash
# 1. Clone the repository
git clone https://github.com/sojib316-lab/dristy-sip-calling.git
cd dristy-sip-calling

# 2. Extract the app source
mkdir -p source
unzip -o dristy-sip-calling.zip -d source

# 3. Build the debug APK
cd source
chmod +x gradlew
./gradlew :app:assembleDebug
```

Output APK: `source/app/build/outputs/apk/debug/app-debug.apk`

Run the tests with:

```bash
./gradlew :app:testDebugUnitTest
```

> The Linphone Android SDK (`org.linphone:linphone-sdk-android:5.3.77`) is resolved from Belledonne Communications' Maven repository, already configured in `settings.gradle.kts`. Internet access is needed on the first Gradle sync.

---

## 🧰 Tech Stack

- **Language & UI:** Kotlin, Jetpack Compose, Material 3
- **SIP engine:** Liblinphone (`org.linphone:linphone-sdk-android:5.3.77`)
- **Telecom:** Jetpack Core-Telecom (`androidx.core:core-telecom`)
- **Storage:** Room database (accounts, call history, contacts, settings)
- **Security:** Android Keystore AES-256-GCM password encryption
- **CI/CD:** GitHub Actions — automatic APK build & release on every push
- **Minimum Android:** 8.0 (API 26) · **Target SDK:** 36 · **Version:** 1.0.0

---

## ⚠️ Known Limitations

- If you **force-stop** the app from Android Settings, incoming SIP calls cannot wake it — this is an Android platform limitation. Server-side push (FCM + a SIP push gateway such as Flexisip) would be required to change that.
- Keep **Keep Background SIP Service Active** enabled in Settings for reliable incoming calls while the app is backgrounded.

---

## 🤝 Contributing

Issues and suggestions are welcome. If you try the app and like it, a ⭐ on the repository helps others discover it!

<div align="center">

Made with ❤️ for Android SIP calling

**[⬆ Back to top](#-dristy-sip-calling)**

</div>
