# Mobile App Testing Checklist

## Pre-Testing Setup

- [ ] Latest code pulled from repository
- [ ] Dependencies installed: `npm install`
- [ ] Web app built: `npm run build`
- [ ] Platforms synced: `npx cap sync`

## iOS Testing

### Simulator Testing
- [ ] App launches without crashes
- [ ] Splash screen displays correctly
- [ ] Navigation works smoothly
- [ ] All pages load correctly
- [ ] Forms can be filled out
- [ ] Images load properly

### Device Testing (iPhone)
- [ ] App installs successfully
- [ ] Camera permission prompt appears
- [ ] Camera captures photos correctly
- [ ] Photo library access works
- [ ] Location permission prompt appears
- [ ] Face ID/Touch ID works (if implemented)
- [ ] Push notifications received
- [ ] App works in background
- [ ] Deep links open correctly
- [ ] App handles phone calls gracefully
- [ ] App handles low memory situations

## Android Testing

### Emulator Testing
- [ ] App launches without crashes
- [ ] Splash screen displays correctly
- [ ] Navigation works smoothly
- [ ] All pages load correctly
- [ ] Forms can be filled out
- [ ] Images load properly

### Device Testing (Android Phone)
- [ ] App installs successfully
- [ ] Camera permission prompt appears
- [ ] Camera captures photos correctly
- [ ] Storage permission works
- [ ] Location permission prompt appears
- [ ] Fingerprint/Face unlock works (if implemented)
- [ ] Push notifications received
- [ ] App works in background
- [ ] Deep links open correctly
- [ ] Back button navigation works correctly
- [ ] App handles phone calls gracefully
- [ ] App handles low memory situations

## Feature Testing

### Authentication
- [ ] Sign up flow completes
- [ ] Email verification works
- [ ] Login successful
- [ ] Logout works
- [ ] Password reset works
- [ ] Social login works (if implemented)

### Profile
- [ ] Profile photo upload works
- [ ] Profile editing saves correctly
- [ ] Bio updates properly
- [ ] Preferences save correctly
- [ ] Profile displays correctly to others

### Verification
- [ ] Photo verification starts
- [ ] Camera captures verification photo
- [ ] Video verification works
- [ ] Age verification completes
- [ ] Verification status updates

### Matching
- [ ] Browse matches loads
- [ ] Filters work correctly
- [ ] Like/pass actions work
- [ ] Match notifications received
- [ ] Match list updates

### Messaging
- [ ] Can send messages
- [ ] Messages received in real-time
- [ ] Images can be sent
- [ ] Chat history loads
- [ ] Unread count updates
- [ ] Push notifications for new messages

### Search & Discovery
- [ ] Search functionality works
- [ ] Location-based search works
- [ ] Filters apply correctly
- [ ] Results update properly

## Performance Testing

- [ ] App launches in < 3 seconds
- [ ] Page transitions are smooth
- [ ] Images load efficiently
- [ ] No memory leaks detected
- [ ] Battery usage is reasonable
- [ ] Network requests are optimized
- [ ] App size is acceptable (< 50MB)

## Network Testing

- [ ] App works on WiFi
- [ ] App works on cellular data
- [ ] Offline mode handles gracefully
- [ ] Network error messages clear
- [ ] Retry mechanisms work
- [ ] App reconnects automatically

## Edge Cases

- [ ] App handles no internet connection
- [ ] App handles slow internet
- [ ] App handles server errors
- [ ] App handles invalid data
- [ ] App handles expired sessions
- [ ] App handles full storage
- [ ] App handles denied permissions
- [ ] App handles interrupted uploads

## Security Testing

- [ ] Sensitive data encrypted
- [ ] API keys not exposed
- [ ] HTTPS used for all requests
- [ ] Session tokens secure
- [ ] Biometric auth secure (if used)
- [ ] No data leaks in logs

## Accessibility Testing

- [ ] Text is readable (font sizes)
- [ ] Contrast ratios acceptable
- [ ] Touch targets large enough
- [ ] Screen reader compatible (iOS VoiceOver, Android TalkBack)
- [ ] Color blind friendly

## Platform-Specific Testing

### iOS Specific
- [ ] Works on iPhone SE (small screen)
- [ ] Works on iPhone 14 Pro Max (large screen)
- [ ] Works on iPad (if supported)
- [ ] Safe area insets respected
- [ ] Dark mode works correctly
- [ ] Haptic feedback works

### Android Specific
- [ ] Works on various screen sizes
- [ ] Works on different Android versions (API 22+)
- [ ] Works with different manufacturers (Samsung, Google, etc.)
- [ ] Back button behavior correct
- [ ] Material Design guidelines followed
- [ ] Dark mode works correctly

## Regression Testing

After each update:
- [ ] All previous features still work
- [ ] No new crashes introduced
- [ ] Performance hasn't degraded
- [ ] UI hasn't broken

## Pre-Release Checklist

- [ ] All critical bugs fixed
- [ ] All features tested
- [ ] App Store screenshots captured
- [ ] Release notes written
- [ ] Version number incremented
- [ ] Privacy policy updated
- [ ] Terms of service updated

## Test Devices Recommended

### iOS
- iPhone SE (small screen)
- iPhone 14 (standard size)
- iPhone 14 Pro Max (large screen)
- iPad (if supporting tablets)

### Android
- Samsung Galaxy S series
- Google Pixel
- OnePlus device
- Budget Android device (for performance testing)

## Automated Testing

```bash
# Run unit tests
npm test

# Run integration tests
npm run test:integration

# Run E2E tests
npm run test:e2e
```

## Bug Reporting Template

```
**Device**: iPhone 14 Pro / Samsung Galaxy S23
**OS Version**: iOS 17.0 / Android 14
**App Version**: 1.0.0
**Steps to Reproduce**:
1. 
2. 
3. 

**Expected Result**:

**Actual Result**:

**Screenshots/Video**:

**Severity**: Critical / High / Medium / Low
```

## Sign-Off

- [ ] iOS testing complete - Tester: __________ Date: __________
- [ ] Android testing complete - Tester: __________ Date: __________
- [ ] Ready for release - PM: __________ Date: __________
