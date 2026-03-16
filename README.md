# BrickBlast 3D v14 — iOS + Android Build Guide

## 📁 Files
```
index.html          ← Game (v14: touch controls, pause, fixed mobile rendering)
package.json        ← Capacitor deps (iOS + Android)
capacitor.config.json
manifest.json
sw.js
codemagic.yaml      ← Two workflows: iOS IPA + Android APK
icons/              ← App icons
```

---

## 🚀 GitHub → Codemagic → Your Device

### STEP 1 — Push to GitHub
Create a new repo (e.g. `brickblast3d`) and upload ALL files flat at the root.
Make sure `codemagic.yaml` is at the root.

### STEP 2 — Codemagic
1. [codemagic.io](https://codemagic.io) → Add application → GitHub → select repo
2. Select **"codemagic.yaml"** as config type
3. Two workflows available:
   - `brickblast-ios` → builds **BrickBlast3D-iOS.ipa**
   - `brickblast-android` → builds **BrickBlast3D-Android.apk**

---

## 📱 Install on iPhone (iOS 15+)

Download `BrickBlast3D-iOS.ipa` from Codemagic artifacts, then:

### Sideloadly (Recommended — Windows/Mac)
1. [sideloadly.io](https://sideloadly.io) → download and install
2. Connect iPhone via USB → Trust computer
3. Drag IPA into Sideloadly
4. Enter your free Apple ID → click **Start**
5. iPhone: **Settings → General → VPN & Device Management → Trust your Apple ID**
6. Open BrickBlast 3D ✓

---

## 🤖 Install on Android

Download `BrickBlast3D-Android.apk` from Codemagic artifacts, then:

### Direct install (easiest)
1. Transfer APK to your Android phone (email / Google Drive / USB)
2. Open APK on phone → tap **Install**
3. If blocked: **Settings → Security → Unknown Sources → Allow**

### Android Studio (for testing/development)
1. Open Android Studio → **Run → Profile or Debug APK**
2. Select the APK → connect device → Run

---

## 🎮 Controls
| Platform | Move paddle | Launch ball | Pause |
|---|---|---|---|
| Desktop | ← → Arrow keys | Space | Esc |
| Mobile | Drag finger OR tap ◀ ▶ buttons | Tap screen | ⏸ button (top-right) |

## ⚙️ Orientation
Game runs in **landscape** mode. Turn off rotation lock on your device.

## 📧 Email notification
Edit `codemagic.yaml` — replace `your@email.com` with your email (appears in both workflows).
