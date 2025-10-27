# Authenti Mobile App Setup Guide

## Overview

This guide covers the complete setup process for building and deploying the Authenti mobile app on both iOS and Android platforms using Capacitor.

## Quick Start

### 1. Install Dependencies

```bash
# Install Capacitor CLI and core
npm install @capacitor/cli @capacitor/core

# Install platform-specific packages
npm install @capacitor/ios @capacitor/android

# Install Capacitor plugins
npm install @capacitor/camera @capacitor/push-notifications @capacitor/status-bar @capacitor/splash-screen
```

### 2. Initialize Capacitor (if not already done)

```bash
npx cap init
```

When prompted:
- App name: `Authenti`
- App ID: `com.authenti.app`
- Web directory: `dist`

### 3. Add Platforms

```bash
# Add iOS platform
npx cap add ios

# Add Android platform
npx cap add android
```

### 4. Build and Sync

```bash
# Build the web app
npm run build

# Sync with native platforms
npx cap sync
```

## App Assets

### App Icon
- URL: https://d64gsuwffb70l.cloudfront.net/68ebe92ad11abb8c7b1b77a9_1760405160295_dc6c760e.webp
- Size: 1024x1024 (will be resized for different platforms)
- Design: Authenti logo with purple gradient

### Splash Screen
- URL: https://d64gsuwffb70l.cloudfront.net/68ebe92ad11abb8c7b1b77a9_1760405165254_54383c74.webp
- Aspect Ratio: 9:16 (portrait)
- Design: Full screen with logo and tagline

## Configuration

The app is configured in `capacitor.config.ts`:

```typescript
{
  appId: 'com.authenti.app',
  appName: 'Authenti',
  webDir: 'dist',
  plugins: {
    SplashScreen: {
      launchShowDuration: 2000,
      backgroundColor: "#8B5CF6"
    },
    PushNotifications: {
      presentationOptions: ["badge", "sound", "alert"]
    },
    Camera: {
      ios: { presentationStyle: 'fullscreen' }
    },
    StatusBar: {
      style: 'dark',
      backgroundColor: '#8B5CF6'
    }
  }
}
```

## Platform-Specific Guides

### iOS
See [IOS_BUILD_GUIDE.md](./IOS_BUILD_GUIDE.md) for:
- Xcode setup
- Code signing
- App Store submission
- TestFlight distribution

### Android
See [ANDROID_BUILD_GUIDE.md](./ANDROID_BUILD_GUIDE.md) for:
- Android Studio setup
- Signing key generation
- Google Play submission
- APK/AAB building

## Development Workflow

### Daily Development

```bash
# Start development server
npm run dev

# When ready to test on device
npm run build:mobile
```

### Testing on iOS

```bash
npm run build:ios
# Opens Xcode, then click Play
```

### Testing on Android

```bash
npm run build:android
# Opens Android Studio, then click Run
```

## Native Features

### Camera Access
- Used for profile photo uploads
- Video verification
- Document scanning

### Push Notifications
- Match notifications
- Message alerts
- Verification reminders

### Location Services
- Show nearby matches
- Distance calculations

### Biometric Authentication
- Face ID / Touch ID (iOS)
- Fingerprint / Face unlock (Android)

## Environment Variables

Create `.env` file:

```env
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_key
```

These are automatically included in the mobile build.

## Troubleshooting

### Build Fails

```bash
# Clean and rebuild
rm -rf node_modules
npm install
npm run build
npx cap sync
```

### iOS Issues

```bash
# Clean iOS build
cd ios/App
xcodebuild clean
cd ../..
npx cap sync ios
```

### Android Issues

```bash
# Clean Android build
cd android
./gradlew clean
cd ..
npx cap sync android
```

### Sync Issues

```bash
# Force sync all platforms
npx cap sync --force
```

## Performance Optimization

### 1. Optimize Bundle Size

```bash
# Build with production mode
npm run build
```

### 2. Enable Minification

Already configured in `vite.config.ts`

### 3. Lazy Loading

Routes are already lazy-loaded in `App.tsx`

## Security Best Practices

1. **Never commit**:
   - Signing keys
   - API keys in code
   - key.properties file

2. **Use environment variables** for sensitive data

3. **Enable ProGuard** for Android (already configured)

4. **Use HTTPS** for all API calls (already configured)

## App Store Requirements

### iOS App Store
- Privacy policy URL
- Support URL
- Age rating
- Screenshots (5.5", 6.5" iPhone)
- App preview video (optional)

### Google Play Store
- Privacy policy URL
- Content rating questionnaire
- Feature graphic (1024x500)
- Screenshots (minimum 2)
- Short & full description

## Continuous Integration

### GitHub Actions Example

```yaml
name: Build Mobile Apps
on: [push]
jobs:
  build:
    runs-on: macos-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
      - run: npm install
      - run: npm run build
      - run: npx cap sync
```

## Support

For issues:
1. Check the platform-specific guides
2. Review Capacitor docs: https://capacitorjs.com
3. Check GitHub issues
4. Contact support@authenti.com

## Next Steps

1. ✅ Complete iOS setup (see IOS_BUILD_GUIDE.md)
2. ✅ Complete Android setup (see ANDROID_BUILD_GUIDE.md)
3. ✅ Test on physical devices
4. ✅ Submit to app stores
5. ✅ Monitor crash reports and analytics
