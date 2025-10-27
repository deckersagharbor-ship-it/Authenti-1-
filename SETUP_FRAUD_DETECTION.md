# AI-Powered Fraud Detection Setup Guide

## Overview
This guide explains the fraud detection system for age verification that automatically detects and flags suspicious ID submissions.

## Database Schema
The following fields have been added to the `age_verifications` table:
- `fraud_score` (INTEGER): 0-100 score indicating fraud risk
- `fraud_flags` (TEXT[]): Array of detected fraud indicators
- `is_duplicate` (BOOLEAN): ID used by multiple accounts
- `is_altered` (BOOLEAN): Digitally manipulated document
- `is_screenshot` (BOOLEAN): Screenshot instead of original photo
- `is_photocopy` (BOOLEAN): Black and white photocopy
- `image_hash` (TEXT): Unique fingerprint for duplicate detection
- `submission_ip` (TEXT): IP address for pattern analysis
- `auto_rejected` (BOOLEAN): Automatically rejected due to high fraud score

## Fraud Detection Logic

### 1. Duplicate ID Detection (40 points)
Checks if the same ID document has been submitted by different users using image hashing.

### 2. Screenshot Detection (35 points)
Detects screenshots by looking for:
- Text patterns: "screenshot", "screen shot", "snipping tool"
- Image metadata indicators

### 3. Photocopy Detection (30 points)
Identifies photocopies through:
- Low OCR confidence scores (< 60%)
- Text patterns: "copy", "photocopy", "xerox"
- Reduced color variance

### 4. Digital Alteration Detection (45 points)
Detects manipulated documents by analyzing:
- Inconsistent text confidence scores
- High variance in OCR quality across document
- Variance threshold: > 500

### 5. Suspicious Timing Patterns (25 points)
Flags multiple submissions in short time:
- More than 3 attempts within 1 hour

## Risk Levels
- **High Risk (70+)**: Auto-rejected, admin notification sent
- **Medium Risk (40-69)**: Flagged for manual review
- **Low Risk (1-39)**: Noted but processed normally

## Edge Function Update

The `verify-age` edge function has been updated with fraud detection. Key features:

```typescript
// Image hashing for duplicate detection
function simpleHash(data: Uint8Array): string {
  let hash = 0;
  for (let i = 0; i < data.length; i += 100) {
    hash = ((hash << 5) - hash) + data[i];
    hash = hash & hash;
  }
  return hash.toString(36);
}

// Fraud checks
1. Check for duplicate image_hash in database
2. Check submission timing patterns
3. Analyze OCR confidence scores
4. Detect screenshot indicators in text
5. Check for photocopy indicators
6. Calculate confidence variance for alteration detection
```

## Admin Interface

### Fraud Alerts Page
Access at: `/admin/fraud-alerts`

Features:
- View all flagged submissions sorted by fraud score
- Filter by risk level (All, High Risk, Medium Risk)
- See detailed fraud indicators for each submission
- Manual review actions (Approve/Reject)
- Real-time fraud score display
- Visual risk indicators with color coding

### Fraud Indicators Display
- 🔴 Red badges for detected fraud types
- Risk level badges (High/Medium/Low)
- Detailed fraud flag descriptions
- Face match confidence scores
- Submission timestamps
- Auto-rejection status

## Automatic Actions

### High Risk (Score ≥ 70)
- Status set to "rejected"
- `auto_rejected` flag set to true
- Admin notification sent via `notify-admin-report` function
- User's age_verification_status updated to "rejected"

### Medium Risk (Score 40-69)
- Status set to "flagged"
- Requires manual admin review
- Admin notification sent
- User notified of pending review

### Low Risk (Score < 40)
- Normal verification flow continues
- Fraud data stored for analysis
- No automatic rejection

## Integration Points

### 1. User Submission Flow
```typescript
// When user submits ID for verification
const { data, error } = await supabase.functions.invoke('verify-age', {
  body: { idImageBase64: base64Image }
});

// Response includes fraud data
console.log(data.fraudScore);
console.log(data.fraudFlags);
console.log(data.autoRejected);
```

### 2. Admin Monitoring
Admins can monitor fraud alerts at `/admin/fraud-alerts` to:
- Review flagged submissions
- Override automatic decisions
- Track fraud patterns
- Export fraud data for analysis

### 3. Notification System
High-risk submissions trigger admin notifications:
```typescript
await supabase.functions.invoke('notify-admin-report', {
  body: {
    type: 'fraud_alert',
    userId: user.id,
    details: `Fraud score: ${fraudScore}, Flags: ${fraudFlags.join(', ')}`
  }
});
```

## Best Practices

1. **Regular Review**: Check fraud alerts daily
2. **Pattern Analysis**: Look for emerging fraud patterns
3. **Threshold Tuning**: Adjust fraud score thresholds based on false positive rates
4. **User Communication**: Clearly explain rejection reasons to legitimate users
5. **Appeal Process**: Provide mechanism for users to appeal false positives

## Monitoring Metrics

Track these metrics in your admin dashboard:
- Total fraud score distribution
- Auto-rejection rate
- False positive rate (approved after flagging)
- Most common fraud types
- Fraud attempts by time of day
- Geographic patterns in fraud attempts

## Future Enhancements

Consider adding:
- Machine learning model for more accurate detection
- Device fingerprinting
- Behavioral analysis
- Integration with third-party fraud databases
- Real-time IP reputation checking
- Document authenticity verification APIs
