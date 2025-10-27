# Android Build Guide for Authenti

## Prerequisites

1. **Android Studio** - Download from https://developer.android.com/studio
2. **Java Development Kit (JDK)** - JDK 11 or higher
3. **Android SDK** - Installed via Android Studio
4. **Node.js & npm** - Already installed for the web app

## Initial Setup

### 1. Install Capacitor Android Platform

```bash
npm install @capacitor/android @capacitor/cli
npx cap add android
```

### 2. Build the Web App

```bash
npm run build
```

### 3. Sync with Android Project

```bash
npx cap sync android
```

## Configure App Icons and Splash Screens

### App Icon Setup

1. Download app icon: https://d64gsuwffb70l.cloudfront.net/68ebe92ad11abb8c7b1b77a9_1760405160295_dc6c760e.webp
2. Open Android Studio: `npx cap open android`
3. Right-click on `res` folder
4. Select `New > Image Asset`
5. Choose `Launcher Icons (Adaptive and Legacy)`
6. Upload your icon and generate all sizes

### Splash Screen Setup

1. Download splash: https://d64gsuwffb70l.cloudfront.net/68ebe92ad11abb8c7b1b77a9_1760405165254_54383c74.webp
2. Place in `android/app/src/main/res/drawable/splash.png`
3. The splash screen is already configured in `capacitor.config.ts`

## Build Configuration

### 1. Update AndroidManifest.xml

Add required permissions in `android/app/src/main/AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.INTERNET" />
```

### 2. Update build.gradle

In `android/app/build.gradle`, update:

```gradle
android {
    namespace "com.authenti.app"
    compileSdkVersion 34
    defaultConfig {
        applicationId "com.authenti.app"
        minSdkVersion 22
        targetSdkVersion 34
        versionCode 1
        versionName "1.0.0"
    }
}
```

## Testing

### Emulator Testing

1. Open Android Studio: `npx cap open android`
2. Create an emulator (Tools > Device Manager)
3. Click Run (green play button)

Or use command line:

```bash
npm run build:android
```

### Device Testing

1. Enable Developer Options on your Android device:
   - Go to Settings > About Phone
   - Tap "Build Number" 7 times
2. Enable USB Debugging in Developer Options
3. Connect device via USB
4. Run from Android Studio or: `npx cap run android`

## Production Build

### 1. Generate Signing Key

```bash
keytool -genkey -v -keystore authenti-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias authenti
```

Save this file securely - you'll need it for all future updates!

### 2. Configure Signing

Create `android/key.properties`:

```properties
storePassword=YOUR_KEYSTORE_PASSWORD
keyPassword=YOUR_KEY_PASSWORD
keyAlias=authenti
storeFile=../authenti-release-key.jks
```

Add to `.gitignore`:
```
android/key.properties
authenti-release-key.jks
```

### 3. Update build.gradle

In `android/app/build.gradle`, add before `android` block:

```gradle
def keystoreProperties = new Properties()
def keystorePropertiesFile = rootProject.file('key.properties')
if (keystorePropertiesFile.exists()) {
    keystoreProperties.load(new FileInputStream(keystorePropertiesFile))
}
```

Inside `android` block, add:

```gradle
signingConfigs {
    release {
        keyAlias keystoreProperties['keyAlias']
        keyPassword keystoreProperties['keyPassword']
        storeFile keystoreProperties['storeFile'] ? file(keystoreProperties['storeFile']) : null
        storePassword keystoreProperties['storePassword']
    }
}
buildTypes {
    release {
        signingConfig signingConfigs.release
        minifyEnabled true
        proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
    }
}
```

### 4. Build Release APK/AAB

```bash
cd android
./gradlew assembleRelease  # For APK
./gradlew bundleRelease    # For AAB (Google Play)
```

Output locations:
- APK: `android/app/build/outputs/apk/release/app-release.apk`
- AAB: `android/app/build/outputs/bundle/release/app-release.aab`

## Google Play Console Setup

### 1. Create App Listing

1. Go to https://play.google.com/console
2. Create new app
3. Fill in app details:
   - App name: Authenti
   - Default language: English
   - App/Game: App
   - Free/Paid: Free

### 2. Upload Build

1. Go to Production > Create new release
2. Upload the AAB file
3. Add release notes

### 3. Content Rating

Complete the content rating questionnaire

### 4. Store Listing

- Upload screenshots (minimum 2)
- Upload app icon
- Write description
- Add privacy policy URL
- Add support email

### 5. Submit for Review

Click "Submit for Review" when all sections are complete

## Common Issues

**Issue**: Gradle build fails
**Solution**: Update Gradle in `android/gradle/wrapper/gradle-wrapper.properties`

**Issue**: SDK not found
**Solution**: Set ANDROID_HOME environment variable

**Issue**: Signing errors
**Solution**: Verify key.properties file exists and paths are correct

## Quick Commands

```bash
# Build web app and sync
npm run build:mobile

# Open Android Studio
npm run cap:android

# Full build and open
npm run build:android

# Sync changes only
npm run cap:sync

# Run on device
npx cap run android

# Build release APK
cd android && ./gradlew assembleRelease

# Build release AAB
cd android && ./gradlew bundleRelease
```

## Testing Checklist

- [ ] App launches successfully
- [ ] Camera permissions work
- [ ] Photo upload works
- [ ] Location services work
- [ ] Push notifications work
- [ ] All navigation works
- [ ] Forms submit correctly
- [ ] Network requests succeed
- [ ] App doesn't crash on back button
- [ ] App handles offline mode

## Play Store Submission Checklist

- [ ] App icon (512x512 PNG)
- [ ] Feature graphic (1024x500)
- [ ] Screenshots (minimum 2, up to 8)
- [ ] Short description (80 chars)
- [ ] Full description (4000 chars)
- [ ] Privacy policy URL
- [ ] Content rating completed
- [ ] Target audience selected
- [ ] App category selected
- [ ] Contact details provided
