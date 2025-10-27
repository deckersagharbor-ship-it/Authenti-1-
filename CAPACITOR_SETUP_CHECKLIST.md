# Capacitor Setup Checklist

## ✅ Prerequisites Installed

### Development Environment
- [ ] Node.js and npm installed
- [ ] Git installed
- [ ] Code editor (VS Code recommended)

### iOS Development (macOS only)
- [ ] Xcode installed from Mac App Store
- [ ] Xcode Command Line Tools: `xcode-select --install`
- [ ] CocoaPods installed: `sudo gem install cocoapods`
- [ ] Apple Developer Account created

### Android Development
- [ ] Android Studio installed
- [ ] Android SDK installed (via Android Studio)
- [ ] Java JDK 11+ installed
- [ ] ANDROID_HOME environment variable set

## ✅ Project Setup

- [ ] Capacitor dependencies installed
- [ ] iOS platform added: `npx cap add ios`
- [ ] Android platform added: `npx cap add android`
- [ ] Web app built: `npm run build`
- [ ] Platforms synced: `npx cap sync`

## ✅ App Assets Configured

### Icons
- [ ] App icon downloaded (1024x1024)
- [ ] iOS icon added to Xcode project
- [ ] Android icon generated via Image Asset Studio

### Splash Screens
- [ ] Splash screen downloaded
- [ ] iOS splash configured in Xcode
- [ ] Android splash added to drawable folder

## ✅ iOS Configuration

- [ ] Bundle ID set: `com.authenti.app`
- [ ] App name set: `Authenti`
- [ ] Version and build number configured
- [ ] Info.plist permissions added:
  - [ ] Camera usage description
  - [ ] Photo library usage description
  - [ ] Location usage description
- [ ] Signing configured with Apple Developer account
- [ ] App tested in simulator
- [ ] App tested on physical device

## ✅ Android Configuration

- [ ] Application ID set: `com.authenti.app`
- [ ] App name set: `Authenti`
- [ ] Version code and name configured
- [ ] AndroidManifest.xml permissions added:
  - [ ] Camera permission
  - [ ] Storage permissions
  - [ ] Location permissions
  - [ ] Internet permission
- [ ] Release signing key generated
- [ ] key.properties file created
- [ ] build.gradle signing configured
- [ ] App tested in emulator
- [ ] App tested on physical device

## ✅ Native Features Testing

- [ ] Camera access works
- [ ] Photo upload works
- [ ] Push notifications configured
- [ ] Location services work
- [ ] Deep linking works
- [ ] Splash screen displays correctly
- [ ] Status bar styled correctly
- [ ] App icon displays correctly

## ✅ Build Testing

### iOS
- [ ] Debug build successful
- [ ] Release build successful
- [ ] Archive created successfully
- [ ] TestFlight upload successful (optional)

### Android
- [ ] Debug APK builds
- [ ] Release APK builds
- [ ] Release AAB builds
- [ ] Signed APK installs on device

## ✅ App Store Preparation

### iOS App Store
- [ ] App Store Connect app created
- [ ] Screenshots captured (all required sizes)
- [ ] App description written
- [ ] Keywords researched
- [ ] Privacy policy URL added
- [ ] Support URL added
- [ ] Age rating completed
- [ ] Pricing set (Free)
- [ ] App categories selected

### Google Play Store
- [ ] Play Console app created
- [ ] Store listing completed
- [ ] Screenshots uploaded (minimum 2)
- [ ] Feature graphic created (1024x500)
- [ ] Short description (80 chars)
- [ ] Full description (4000 chars)
- [ ] Privacy policy URL added
- [ ] Content rating completed
- [ ] Target audience selected
- [ ] App category selected

## ✅ Pre-Launch

- [ ] All features tested on both platforms
- [ ] No crashes or critical bugs
- [ ] Performance is acceptable
- [ ] Network requests work correctly
- [ ] Authentication flow works
- [ ] Payment processing works (if applicable)
- [ ] Analytics configured
- [ ] Crash reporting configured
- [ ] Terms of service updated
- [ ] Privacy policy updated

## ✅ Launch

### iOS
- [ ] App submitted for review
- [ ] Review notes provided
- [ ] Test account credentials provided
- [ ] App approved
- [ ] App released to App Store

### Android
- [ ] App submitted for review
- [ ] Release notes added
- [ ] App approved
- [ ] App published to Play Store

## ✅ Post-Launch

- [ ] Monitor crash reports
- [ ] Monitor user reviews
- [ ] Track analytics
- [ ] Respond to user feedback
- [ ] Plan updates and improvements

## Quick Reference Commands

```bash
# Build and sync
npm run build:mobile

# Open iOS in Xcode
npm run cap:ios

# Open Android in Android Studio
npm run cap:android

# Sync platforms
npm run cap:sync

# Run on device
npx cap run ios
npx cap run android

# Build release
cd android && ./gradlew bundleRelease
```

## Helpful Resources

- Capacitor Docs: https://capacitorjs.com
- iOS Human Interface Guidelines: https://developer.apple.com/design/
- Android Material Design: https://material.io/design
- App Store Review Guidelines: https://developer.apple.com/app-store/review/
- Google Play Policy: https://play.google.com/about/developer-content-policy/

## Support Contacts

- Technical Issues: dev@authenti.com
- App Store Support: support@authenti.com
- Emergency: emergency@authenti.com
