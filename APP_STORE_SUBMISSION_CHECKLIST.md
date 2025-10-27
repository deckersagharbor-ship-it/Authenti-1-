# App Store Submission Checklist

## Pre-Submission Requirements

### Both Platforms
- [ ] App tested on multiple devices and OS versions
- [ ] All features working correctly
- [ ] No crashes or critical bugs
- [ ] Privacy policy URL active and accessible
- [ ] Terms of service URL active and accessible
- [ ] Support email configured and monitored
- [ ] App icon meets requirements (1024x1024 PNG)
- [ ] Screenshots prepared for all device sizes
- [ ] Marketing copy finalized and proofread

### iOS App Store Specific
- [ ] Apple Developer account ($99/year)
- [ ] App built with Xcode and archived
- [ ] Code signing certificates configured
- [ ] Provisioning profiles created
- [ ] App uploaded via Xcode or Transporter
- [ ] TestFlight beta testing completed
- [ ] App Review Guidelines compliance verified
- [ ] Age rating questionnaire completed
- [ ] Export compliance documentation

### Google Play Store Specific
- [ ] Google Play Developer account ($25 one-time)
- [ ] App signed with upload key
- [ ] App Bundle (.aab) generated
- [ ] Content rating questionnaire completed
- [ ] Target API level meets requirements (API 34+)
- [ ] Privacy policy in app and store listing
- [ ] Data safety section completed
- [ ] Store listing experiments (optional)

## iOS App Store Submission Steps

1. **Prepare Build**
   ```bash
   npm run build:ios
   ```

2. **Open in Xcode**
   - Open `ios/App/App.xcworkspace`
   - Select "Any iOS Device" as target
   - Product > Archive

3. **Upload to App Store Connect**
   - Window > Organizer
   - Select archive > Distribute App
   - Choose "App Store Connect"
   - Upload

4. **Configure in App Store Connect**
   - Create new app
   - Add app information
   - Upload screenshots
   - Set pricing
   - Submit for review

5. **App Review**
   - Average review time: 24-48 hours
   - Respond promptly to any questions

## Google Play Store Submission Steps

1. **Prepare Build**
   ```bash
   npm run build:android
   ```

2. **Generate Signed Bundle**
   - Open Android Studio
   - Build > Generate Signed Bundle/APK
   - Choose Android App Bundle
   - Create/select upload key
   - Build release bundle

3. **Create Play Console Listing**
   - Go to play.google.com/console
   - Create application
   - Fill in store listing details
   - Upload screenshots and graphics

4. **Upload App Bundle**
   - Production > Create new release
   - Upload .aab file
   - Add release notes
   - Review and rollout

5. **Complete Content Rating**
   - Fill out questionnaire
   - Receive rating certificate

6. **Submit for Review**
   - Review time: 1-7 days typically
   - Monitor for any policy violations

## Post-Submission

- [ ] Monitor crash reports and analytics
- [ ] Respond to user reviews
- [ ] Plan updates and improvements
- [ ] Track download metrics
- [ ] Optimize store listing based on performance
