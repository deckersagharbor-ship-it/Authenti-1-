# iOS Build Guide for Authenti

## Prerequisites

1. **macOS Computer** - iOS builds require Xcode, which only runs on macOS
2. **Xcode** - Install from the Mac App Store (latest version recommended)
3. **Apple Developer Account** - Required for device testing and App Store distribution
4. **CocoaPods** - Install via: `sudo gem install cocoapods`
5. **Node.js & npm** - Already installed for the web app

## Initial Setup

### 1. Install Capacitor iOS Platform

```bash
npm install @capacitor/ios @capacitor/cli
npx cap add ios
```

### 2. Build the Web App

```bash
npm run build
```

### 3. Sync with iOS Project

```bash
npx cap sync ios
```

## Configure App Icons and Splash Screens

### App Icon Setup

1. Download the app icon: https://d64gsuwffb70l.cloudfront.net/68ebe92ad11abb8c7b1b77a9_1760405160295_dc6c760e.webp
2. Open Xcode: `npx cap open ios`
3. In Xcode, select the `App` target
4. Click on `App` under `TARGETS`
5. Select the `App Icons & Launch Images` tab
6. Drag your icon into the AppIcon slots (Xcode will resize automatically)

### Splash Screen Setup

1. Download splash screen: https://d64gsuwffb70l.cloudfront.net/68ebe92ad11abb8c7b1b77a9_1760405165254_54383c74.webp
2. In Xcode, navigate to `App > App > Assets.xcassets > Splash.imageset`
3. Replace the default splash image with your custom splash screen

## Build Configuration

### 1. Update Info.plist

Add required permissions in `ios/App/App/Info.plist`:

```xml
<key>NSCameraUsageDescription</key>
<string>We need camera access for photo verification</string>
<key>NSPhotoLibraryUsageDescription</key>
<string>We need photo library access to upload profile photos</string>
<key>NSLocationWhenInUseUsageDescription</key>
<string>We use your location to show nearby matches</string>
```

### 2. Configure Bundle ID and Version

1. Open Xcode: `npx cap open ios`
2. Select the `App` target
3. Update:
   - **Bundle Identifier**: `com.authenti.app`
   - **Version**: `1.0.0`
   - **Build**: `1`

## Testing

### Simulator Testing

```bash
npm run build:ios
```

This will:
1. Build the web app
2. Sync with iOS
3. Open Xcode

Then click the Play button in Xcode to run in simulator.

### Device Testing

1. Connect your iPhone via USB
2. In Xcode, select your device from the device dropdown
3. Click Play to build and run on device
4. First time: Trust the developer certificate on your iPhone (Settings > General > Device Management)

## Production Build

### 1. Configure Signing

1. Open Xcode
2. Select the `App` target
3. Go to `Signing & Capabilities`
4. Select your Team (Apple Developer Account)
5. Ensure "Automatically manage signing" is checked

### 2. Archive the App

1. In Xcode, select `Product > Archive`
2. Wait for the archive to complete
3. The Organizer window will open

### 3. Upload to App Store Connect

1. Click "Distribute App"
2. Select "App Store Connect"
3. Click "Upload"
4. Follow the prompts

## Common Issues

**Issue**: CocoaPods not found
**Solution**: `sudo gem install cocoapods`

**Issue**: Build fails with signing errors
**Solution**: Check your Apple Developer account and certificates

**Issue**: Splash screen not showing
**Solution**: Clean build folder (Cmd+Shift+K) and rebuild

## Quick Commands

```bash
# Build web app and sync
npm run build:mobile

# Open iOS project in Xcode
npm run cap:ios

# Full build and open
npm run build:ios

# Sync changes only
npm run cap:sync
```

## App Store Submission Checklist

- [ ] App icons (all sizes)
- [ ] Screenshots (all required device sizes)
- [ ] App description and keywords
- [ ] Privacy policy URL
- [ ] Support URL
- [ ] Age rating questionnaire
- [ ] Test account credentials (for review)
- [ ] App preview video (optional but recommended)
