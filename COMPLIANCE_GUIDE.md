# 🛡️ Authenti - App Store Compliance Guide

## Apple App Store Requirements

### 1. In-App Purchases (Guideline 3.1.1)

#### Non-U.S. Users
- **MUST** use Apple IAP for digital goods/services
- Subscription tiers: 1 month, 3 months, 6 months, 12 months
- Implement StoreKit 2 for purchases
- Handle subscription renewals, cancellations, refunds
- Provide "Restore Purchases" button

#### U.S. Users (External Link Entitlement)
- **CAN** use external payment (Stripe) with disclosure
- **MUST** show Apple-approved disclosure modal before external link
- **MUST** open external link in Safari (not in-app browser)
- **CANNOT** embed Stripe checkout in app
- **CANNOT** use language like "buy on our website for less"
- Disclosure text: "You will be directed to an external website to complete this purchase. Apple is not responsible for the privacy or security of transactions made with this developer."

### 2. Privacy (Guideline 5.1)

#### Required Privacy Labels (App Store Connect)
- **Data Collected:**
  - Name, Email, Phone Number
  - Photos, Videos
  - Location (if using distance matching)
  - Usage Data, Crash Logs
  - Payment Info (via Apple/Stripe)

- **Data Linked to User:** All profile data
- **Data Used to Track You:** None (unless using ads)
- **Data Not Collected:** Browsing history, sensitive info

#### In-App Requirements
- Privacy Policy link visible in app (Settings)
- Privacy Policy link in App Store Connect
- Explain data usage clearly
- GDPR/CCPA compliance (data export, deletion)

### 3. Permissions (Info.plist)

#### Required Permission Strings
```xml
NSCameraUsageDescription: "Verify your identity with photos and video"
NSPhotoLibraryUsageDescription: "Upload profile photos"
NSMicrophoneUsageDescription: "Record video verification and voice messages"
NSLocationWhenInUseUsageDescription: "Show you matches nearby"
NSFaceIDUsageDescription: "Securely log in with Face ID"
```

#### Best Practices
- Request permissions at appropriate time (not on launch)
- Explain why permission is needed before requesting
- App must be functional if permission denied
- Provide alternative flows (e.g., skip location)

### 4. Content Safety (Guideline 1.2)

#### Required Features
- **Block User:** Prevent messaging and visibility
- **Report User:** Inappropriate content, fake profile, harassment
- **Moderation System:** Review reported content within 24-48 hours
- **Community Guidelines:** Visible and enforceable
- **Age Verification:** 17+ rating, verify users are 18+

#### Prohibited Content
- Explicit sexual content
- Hate speech, harassment
- Illegal activities
- Fake profiles (hence verification system)

### 5. Design & Accessibility (HIG)

#### Human Interface Guidelines
- **Safe Areas:** Respect notch, home indicator
- **Dynamic Type:** Support text scaling
- **VoiceOver:** Label all interactive elements
- **Touch Targets:** Minimum 44x44 points
- **Color Contrast:** WCAG AA compliance
- **Dark Mode:** Support (optional but recommended)

### 6. Performance (Guideline 2.3)

#### Requirements
- **Cold Start:** <2 seconds on iPhone 8/SE
- **Crash-Free Rate:** >99% over 7 days
- **Memory Usage:** No leaks, reasonable footprint
- **Battery:** No excessive drain
- **Network:** Handle offline gracefully

### 7. Metadata & Screenshots

#### App Store Connect
- **App Name:** "Authenti - Verified Dating" (30 chars max)
- **Subtitle:** "Real People, Real Connections" (30 chars max)
- **Keywords:** dating, verified, authentic, relationships, matches
- **Screenshots:** 6.7", 6.5", 5.5" (all required)
- **App Preview:** Optional 15-30 second video
- **Description:** Clear, accurate, no misleading claims
- **Support URL:** Working email/website
- **Age Rating:** 17+ (Infrequent/Mild Sexual Content or Nudity)

#### Reviewer Notes
- Provide demo account credentials
- Explain verification process
- Note external payment for U.S. users
- Highlight safety features

---

## Google Play Store Requirements

### 1. Google Play Billing (Policy 4.8)

#### Standard Implementation
- **MUST** use Play Billing for digital goods
- Subscription tiers: 1 month, 3 months, 6 months, 12 months
- Handle subscription renewals, cancellations, refunds
- Provide "Restore Purchases" functionality

#### User Choice Billing (EEA Only)
- **IF** enrolled: Allow alternative payment (Stripe)
- Show disclosure before external payment
- Google takes reduced commission (11-26%)

### 2. Data Safety (Policy 4.12)

#### Required Disclosures
- **Data Collected:**
  - Personal Info: Name, email, phone, photos
  - Location: Approximate (if using)
  - Messages: User communications
  - App Activity: In-app actions, crash logs

- **Data Sharing:** None (unless using third-party analytics)
- **Data Security:** Encryption in transit, secure storage
- **Data Deletion:** User can request account deletion

#### In-App Requirements
- Privacy Policy link in app
- Privacy Policy link in Play Console
- Data export functionality (GDPR)
- Account deletion process

### 3. Permissions (AndroidManifest.xml)

#### Required Permissions
```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
```

#### Best Practices
- Request at runtime (not install time)
- Explain why permission is needed
- Handle denial gracefully
- Only request necessary permissions

### 4. Content Safety (Policy 4.1)

#### Required Features
- Block/report functionality
- Moderation system (24-48 hour response)
- Community guidelines visible
- Age verification (18+)
- Content rating: Mature 17+

#### Prohibited Content
- Sexual content, nudity
- Hate speech, harassment
- Illegal activities
- Deceptive behavior

### 5. Performance & Stability

#### Requirements
- **ANR Rate:** <0.5% (Application Not Responding)
- **Crash Rate:** <1% over 7 days
- **Startup Time:** <5 seconds
- **Memory:** No leaks, works on 2GB RAM devices
- **Battery:** No excessive drain

### 6. Store Listing

#### Required Assets
- **App Icon:** 512x512 PNG
- **Feature Graphic:** 1024x500 PNG
- **Screenshots:** Phone (min 2), Tablet (min 1)
- **Short Description:** 80 characters
- **Full Description:** Up to 4000 characters
- **Category:** Dating
- **Content Rating:** Complete questionnaire (Mature 17+)

#### Metadata
- **Title:** "Authenti - Verified Dating" (50 chars max)
- **Short Description:** "The dating app where everyone is verified"
- **Full Description:** Highlight verification, safety, features
- **Developer Contact:** Email, website, privacy policy

---

## Shared Requirements (Both Stores)

### 1. Age Verification
- **Minimum Age:** 18 years old
- **Verification Methods:**
  - ID document upload (driver's license, passport)
  - Facial recognition match to ID
  - Manual review by moderation team
- **Enforcement:** Unverified users have limited access

### 2. Content Moderation
- **Photo Moderation:**
  - AI pre-screening for inappropriate content
  - Manual review of flagged photos
  - Approval within 24 hours
- **Profile Moderation:**
  - Fake profile detection
  - Inappropriate bio content
  - Impersonation prevention
- **Message Moderation:**
  - Report system for harassment
  - Keyword filtering for abuse
  - Ban repeat offenders

### 3. User Safety Features
- **Block:** Prevent all contact with blocked user
- **Report:** Flag inappropriate behavior
- **Unmatch:** End connection with explanation
- **Safety Tips:** Educate users on safe dating
- **Emergency Contact:** In-app safety resources

### 4. Data Protection
- **Encryption:** TLS 1.3 for data in transit
- **Storage:** Encrypted at rest (AES-256)
- **Authentication:** Secure password hashing (bcrypt)
- **Sessions:** Short-lived tokens, refresh mechanism
- **GDPR Compliance:**
  - Right to access data
  - Right to deletion
  - Right to data portability
  - Consent management

### 5. Terms & Policies
- **Terms of Service:** Clear, enforceable
- **Privacy Policy:** Comprehensive, up-to-date
- **Community Guidelines:** Visible, specific
- **Refund Policy:** Transparent process
- **Contact Info:** Responsive support email

---

## Pre-Submission Checklist

### Apple App Store
- [ ] IAP or external link implemented correctly
- [ ] Privacy labels accurate
- [ ] All Info.plist permissions present
- [ ] Screenshots uploaded (all sizes)
- [ ] Reviewer notes with demo account
- [ ] 7-day TestFlight crash-free
- [ ] VoiceOver tested
- [ ] Performance benchmarks met

### Google Play Store
- [ ] Play Billing implemented
- [ ] Data Safety form complete
- [ ] All permissions justified
- [ ] Feature graphic uploaded
- [ ] Content rating received
- [ ] 7-day internal testing stable
- [ ] TalkBack tested
- [ ] Low-end device tested

### Both Stores
- [ ] Age verification working
- [ ] Content moderation active
- [ ] Block/report functional
- [ ] Privacy Policy linked
- [ ] Terms of Service linked
- [ ] Community Guidelines visible
- [ ] All core flows tested
- [ ] Edge cases handled

---

## Rejection Reasons & Solutions

### Common Apple Rejections
1. **Guideline 3.1.1 - IAP:** Using external payment without entitlement
   - **Solution:** Apply for external link entitlement or use IAP

2. **Guideline 5.1.1 - Privacy:** Missing or inaccurate privacy labels
   - **Solution:** Complete all privacy labels accurately

3. **Guideline 2.1 - Crashes:** App crashes during review
   - **Solution:** Test thoroughly, provide demo account

4. **Guideline 1.2 - Safety:** Inadequate content moderation
   - **Solution:** Implement robust block/report system

### Common Google Rejections
1. **Policy 4.8 - Billing:** Not using Play Billing
   - **Solution:** Implement Play Billing for all digital goods

2. **Policy 4.12 - Data Safety:** Incomplete or inaccurate form
   - **Solution:** Review and complete all sections

3. **Policy 4.1 - Content:** Inappropriate content in screenshots
   - **Solution:** Use clean, appropriate images

4. **Technical - Crashes:** High crash rate in pre-launch report
   - **Solution:** Fix crashes, test on multiple devices

---

**Ready for submission! Follow this guide for smooth approval. 🚀**
