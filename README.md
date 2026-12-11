<div align="center">

# 📞 Dristy SIP Calling

### A native Android SIP calling app — built and delivered automatically with GitHub Actions.

Make SIP voice calls from your Android phone with a clean, purpose-built dialer experience, and grab a fresh APK from every build without setting up a local Android toolchain.

<br />

[![Android](https://img.shields.io/badge/Android-App-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#download-the-apk)
[![SIP](https://img.shields.io/badge/SIP-Voice%20Calling-0ea5e9?style=for-the-badge)](#features)
[![Build APK](https://img.shields.io/github/actions/workflow/status/sojib316-lab/dristy-sip-calling/build-apk.yml?style=for-the-badge&label=APK%20Build)](https://github.com/sojib316-lab/dristy-sip-calling/actions/workflows/build-apk.yml)
[![GitHub stars](https://img.shields.io/github/stars/sojib316-lab/dristy-sip-calling?style=for-the-badge&color=f59e0b)](https://github.com/sojib316-lab/dristy-sip-calling/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/sojib316-lab/dristy-sip-calling?style=for-the-badge&color=8b5cf6)](https://github.com/sojib316-lab/dristy-sip-calling/commits/main)

**[Download the APK](#download-the-apk) · [Features](#features) · [Build It Yourself](#build-it-yourself) · [How the Build Works](#how-the-build-works)**

</div>

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| 📞 | **SIP voice calling** | A native Android app built around SIP calling |
| 🤖 | **Automatic APK builds** | Every update to the source package triggers a fresh GitHub Actions build |
| 📦 | **Ready-to-install artifact** | Download the built APK straight from the Actions run — no Android Studio needed |
| ☕ | **Modern toolchain** | Built with JDK 17 (Temurin) and the latest Android SDK |
| 🔁 | **One-click rebuilds** | Trigger a new build manually any time from the Actions tab |

---

## 📥 Download the APK

No local setup required — the APK is built for you in the cloud:

1. Open the **[Actions tab](https://github.com/sojib316-lab/dristy-sip-calling/actions/workflows/build-apk.yml)** of this repository.
2. Click the latest successful **Dristy SIP APK Builder** run.
3. Download the **`Dristy-SIP-Calling-APK`** artifact.
4. Unzip it, transfer `app-debug.apk` to your phone, and install it.

> **Note:** This is a **debug build**, signed with a debug keystore — perfect for testing and personal use. Android may ask you to allow installing apps from your browser or file manager the first time.

---

## 🔄 How the Build Works

```text
Push updated source ZIP
        │
        ▼
GitHub Actions starts automatically
        │
        ▼
JDK 17 + Android SDK set up in the cloud
        │
        ▼
Gradle builds the debug APK  (./gradlew :app:assembleDebug)
        │
        ▼
APK uploaded as the "Dristy-SIP-Calling-APK" artifact  ✅
```

The workflow also runs on demand — use **Run workflow** in the Actions tab whenever you want a fresh build.

---

## 🛠️ Build It Yourself

Prefer building locally? You will need **JDK 17** and the **Android SDK**.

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

Your APK will be waiting at:

```text
source/app/build/outputs/apk/debug/app-debug.apk
```

---

## 📁 Repository Structure

```text
dristy-sip-calling/
├── dristy-sip-calling.zip        # Android app source package
├── .github/
│   └── workflows/
│       └── build-apk.yml         # Automated APK build pipeline
└── README.md
```

---

## 🤝 Contributing

Issues and suggestions are welcome. If you try the app and like it, a ⭐ on the repository helps others discover it!

<div align="center">

Made with ❤️ for Android SIP calling

**[⬆ Back to top](#-dristy-sip-calling)**

</div>
