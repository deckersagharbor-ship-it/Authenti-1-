# 🚀 Capacitor Setup Instructions - READY TO EXECUTE

## ✅ What's Already Done
- ✅ Capacitor dependencies added to package.json
- ✅ capacitor.config.ts configured
- ✅ App icons and splash screens ready
- ✅ iOS and Android manifest additions prepared
- ✅ npm scripts created for mobile commands

## 📋 Step-by-Step Setup (Run These Commands)

### Step 1: Install Dependencies (5 minutes)
```bash
npm install
```
This installs all Capacitor packages including:
- @capacitor/core, @capacitor/cli
- @capacitor/ios, @capacitor/android
- @capacitor/camera, @capacitor/push-notifications
- @capacitor/splash-screen, @capacitor/status-bar

### Step 2: Build Your Web App (2 minutes)
```bash
npm run build
```
This creates the `dist/` folder that Capacitor will use.

### Step 3: Add iOS Platform (macOS only, 3 minutes)
```bash
npm run cap:add:ios
```
This creates the `ios/` folder with Xcode project.

### Step 4: Add Android Platform (3 minutes)
```bash
npm run cap:add:android
```
This creates the `android/` folder with Android Studio project.

### Step 5: Sync Platforms (1 minute)
```bash
npm run cap:sync
```
This copies web assets and updates native projects.

---

## 📱 iOS Setup (macOS Required)

### Prerequisites
1. Install Xcode from Mac App Store (free)
2. Install Command Line Tools:
   ```bash
   xcode-select --install
   ```
3. Install CocoaPods:
   ```bash
   sudo gem install cocoapods
   ```

### Open iOS Project
```bash
npm run cap:ios
```
This opens Xcode automatically.

### Configure in Xcode
1. **Select your team** (top of project settings)
2. **Bundle Identifier**: Already set to `com.authenti.app`
3. **Add permissions** to Info.plist (already prepared in ios-info-plist-additions.xml):
   - Camera Usage Description
   - Photo Library Usage Description
   - Location Usage Description

### Run on Simulator
1. Select a simulator (iPhone 15 Pro recommended)
2. Click ▶️ Play button
3. App should launch in simulator

### Run on Device
1. Connect iPhone via USB
2. Select your device in Xcode
3. Click ▶️ Play button
4. Trust developer certificate on device

---

## 🤖 Android Setup (All Platforms)

### Prerequisites
1. Install Android Studio (free)
2. Install Android SDK via Android Studio
3. Set environment variable:
   ```bash
   export ANDROID_HOME=$HOME/Library/Android/sdk  # macOS
   export ANDROID_HOME=%LOCALAPPDATA%\Android\Sdk  # Windows
   ```

### Open Android Project
```bash
npm run cap:android
```
This opens Android Studio automatically.

### Configure in Android Studio
1. **Application ID**: Already set to `com.authenti.app`
2. **Permissions**: Already prepared in android/AndroidManifest-additions.xml
3. **Sync Gradle** (should happen automatically)

### Run on Emulator
1. Create AVD (Android Virtual Device) if needed
2. Click ▶️ Run button
3. Select emulator
4. App should launch

### Run on Device
1. Enable Developer Options on Android device
2. Enable USB Debugging
3. Connect device via USB
4. Click ▶️ Run button
5. Select your device

---

## 🔄 Development Workflow

### After Making Code Changes
```bash
npm run build:mobile
```
This builds and syncs to both platforms automatically.

### Quick Commands
```bash
# Build web app
npm run build

# Sync to native platforms
npm run cap:sync

# Open in Xcode
npm run cap:ios

# Open in Android Studio
npm run cap:android

# Run on iOS device/simulator
npm run cap:run:ios

# Run on Android device/emulator
npm run cap:run:android
```

---

## 🧪 Testing Checklist

### Test These Features on Both Platforms:
- [ ] App launches successfully
- [ ] Login/signup works
- [ ] Camera access works (photo upload)
- [ ] Push notifications work
- [ ] Navigation between pages works
- [ ] Forms submit correctly
- [ ] Images load properly
- [ ] Splash screen displays
- [ ] Status bar styled correctly
- [ ] No console errors

---

## 🏗️ Building for Production

### iOS Release Build
1. Open Xcode: `npm run cap:ios`
2. Select "Any iOS Device" as target
3. Product → Archive
4. Distribute App → App Store Connect
5. Upload to TestFlight or submit for review

### Android Release Build
```bash
cd android
./gradlew bundleRelease
```
Output: `android/app/build/outputs/bundle/release/app-release.aab`

Upload this .aab file to Google Play Console.

---

## 🐛 Common Issues & Solutions

### "Command not found: cap"
**Solution**: Run `npm install` first

### iOS build fails
**Solution**: 
```bash
cd ios/App
pod install
cd ../..
```

### Android Gradle sync fails
**Solution**: Open Android Studio, File → Invalidate Caches → Restart

### Camera not working
**Solution**: Check permissions in Info.plist (iOS) or AndroidManifest.xml (Android)

### White screen on launch
**Solution**: 
1. Check `capacitor.config.ts` has correct `webDir: 'dist'`
2. Run `npm run build` before `npm run cap:sync`

---

## 📊 Current Status

✅ **READY**: Package.json configured with all dependencies
✅ **READY**: Capacitor config file complete
✅ **READY**: App icons and splash screens prepared
✅ **READY**: Platform-specific configurations ready
⏳ **TODO**: Run `npm install` to install packages
⏳ **TODO**: Run `npm run cap:add:ios` and `npm run cap:add:android`
⏳ **TODO**: Test on simulators/emulators
⏳ **TODO**: Test on physical devices

---

## 🎯 Next Steps (In Order)

1. **Run `npm install`** - Install all Capacitor packages (5 min)
2. **Run `npm run build`** - Build web app (2 min)
3. **Run `npm run cap:add:ios`** - Add iOS platform (3 min)
4. **Run `npm run cap:add:android`** - Add Android platform (3 min)
5. **Run `npm run cap:sync`** - Sync platforms (1 min)
6. **Test in simulators** - Verify app works (30 min)
7. **Test on devices** - Final verification (30 min)
8. **Build for production** - Create release builds (1 hour)

**Total Time: ~2-3 hours for complete setup and testing**

---

## 📞 Support

If you encounter issues:
1. Check COMPREHENSIVE_TEST_REPORT.md for detailed testing procedures
2. Review Capacitor docs: https://capacitorjs.com
3. Check iOS/Android specific build guides in the project

**You're 95% done! Just run the commands above to complete the setup.** 🎉
