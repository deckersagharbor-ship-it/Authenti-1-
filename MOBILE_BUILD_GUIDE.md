# 📱 Authenti Mobile App - Build & Deploy Guide

## Prerequisites

### Required Software
- **Node.js** 18+ and npm
- **Xcode** 14+ (Mac only, for iOS)
- **Android Studio** (for Android)
- **CocoaPods** (Mac only): `sudo gem install cocoapods`

### Developer Accounts
- ✅ Apple Developer Account ($99/year)
- ✅ Google Play Developer Account ($25 one-time)

---

## 🚀 Quick Start

### 1. Install Capacitor
```bash
npm install @capacitor/core @capacitor/cli
npm install @capacitor/ios @capacitor/android
npm install @capacitor/camera @capacitor/push-notifications @capacitor/splash-screen @capacitor/status-bar @capacitor/app @capacitor/haptics @capacitor/keyboard @capacitor/share
```

### 2. Build Web Assets
```bash
npm run build
```

### 3. Add Platforms
```bash
npx cap add ios
npx cap add android
```

### 4. Sync Assets
```bash
npx cap sync
```

---

## 🍎 iOS Build (TestFlight & App Store)

### Open in Xcode
```bash
npx cap open ios
```

### Configure in Xcode
1. **General Tab:**
   - Bundle Identifier: `com.authenti.app`
   - Version: `1.0.0`
   - Build: `1`
   - Team: Select your Apple Developer Team

2. **Signing & Capabilities:**
   - Enable "Automatically manage signing"
   - Add capabilities: Push Notifications, Background Modes

3. **Info.plist Permissions:**
   - Camera: "To verify your identity with photo/video"
   - Photo Library: "To upload profile photos"
   - Microphone: "For video verification"
   - Notifications: "To notify you of matches and messages"

### Build for TestFlight
1. Product → Archive
2. Distribute App → App Store Connect
3. Upload to TestFlight
4. Add external testers after beta review

### App Store Submission
- Complete App Store Connect listing
- Add screenshots (6.7", 6.5", 5.5")
- Privacy labels (see COMPLIANCE_GUIDE.md)
- Submit for review

---

## 🤖 Android Build (Internal Testing & Play Store)

### Open in Android Studio
```bash
npx cap open android
```

### Configure
1. **build.gradle (app level):**
   - applicationId: "com.authenti.app"
   - versionCode: 1
   - versionName: "1.0.0"

2. **AndroidManifest.xml Permissions:**
   - CAMERA
   - READ_EXTERNAL_STORAGE
   - WRITE_EXTERNAL_STORAGE
   - POST_NOTIFICATIONS (Android 13+)

### Build Signed APK/AAB
1. Build → Generate Signed Bundle/APK
2. Create keystore (save securely!)
3. Build release AAB for Play Store

### Play Console Upload
1. Create app in Play Console
2. Upload AAB to Internal Testing
3. Complete Data Safety form
4. Add screenshots
5. Submit for review

---

## 🔄 Update Workflow

When you make changes:
```bash
npm run build
npx cap sync
```

Then rebuild in Xcode/Android Studio.

---

## 📦 Required App Icons

Generate icons at these sizes:
- iOS: 1024x1024 (App Store), 180x180, 167x167, 152x152, 120x120, 87x87, 80x80, 76x76, 60x60, 58x58, 40x40, 29x29, 20x20
- Android: 512x512 (Play Store), 192x192, 144x144, 96x96, 72x72, 48x48

Use tool: https://www.appicon.co or https://icon.kitchen

---

## 🧪 Testing Checklist

### Functional Tests
- [ ] Sign up with email/phone
- [ ] Email verification
- [ ] Profile completion wizard
- [ ] Photo upload (camera + gallery)
- [ ] Video verification
- [ ] Browse matches with filters
- [ ] Send/accept match requests
- [ ] Messaging (text + voice)
- [ ] Block/report users
- [ ] Purchase membership (IAP)
- [ ] Restore purchases
- [ ] Push notifications
- [ ] Logout/login persistence

### Edge Cases
- [ ] Offline mode (airplane mode)
- [ ] Slow network (3G simulation)
- [ ] Permission denied (camera/notifications)
- [ ] App backgrounding/foregrounding
- [ ] Low memory devices
- [ ] Reinstall → restore entitlements

### Performance
- [ ] Cold start < 2s
- [ ] Smooth scrolling (60fps)
- [ ] No memory leaks
- [ ] Battery usage acceptable

---

## 🛡️ Compliance Requirements

### Apple App Store
- Privacy labels in App Store Connect
- In-app purchase disclosure (U.S. external link)
- Age verification (17+ rating)
- Content moderation system
- Block/report functionality
- Terms of Service + Privacy Policy links

### Google Play Store
- Data Safety form completed
- Play Billing for digital goods
- Content rating questionnaire
- Privacy policy URL
- Age-appropriate content

See **COMPLIANCE_GUIDE.md** for full details.

---

## 🐛 Common Issues

### iOS Build Fails
```bash
cd ios/App
pod install
cd ../..
npx cap sync ios
```

### Android Build Fails
- Clean project: Build → Clean Project
- Invalidate caches: File → Invalidate Caches / Restart
- Check Gradle version compatibility

### Push Notifications Not Working
- iOS: Check provisioning profile includes push capability
- Android: Check google-services.json is present
- Both: Verify FCM setup in Supabase

---

## 📞 Support

- Capacitor Docs: https://capacitorjs.com
- iOS Human Interface Guidelines: https://developer.apple.com/design/human-interface-guidelines/
- Android Material Design: https://m3.material.io

---

**Ready to ship! 🚀**
