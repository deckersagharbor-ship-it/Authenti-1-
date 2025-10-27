# Photo Quality Validation Setup

## Overview
Automated photo quality validation checks uploaded photos for:
- ✅ Minimum resolution (100KB+ file size)
- ✅ Proper lighting (brightness between 40-90)
- ✅ Image sharpness (blur detection)
- ✅ Face visibility and confidence
- ✅ Face size in frame
- ✅ Solo photos only (no group shots)
- ✅ Appropriate content

## AWS Rekognition Setup

### Step 1: Get AWS Credentials
1. Go to [AWS IAM Console](https://console.aws.amazon.com/iam/)
2. Click **Users** → **Create User**
3. Enter username (e.g., `authenti-rekognition`)
4. Click **Next** → Attach policies directly
5. Search and select: **AmazonRekognitionFullAccess**
6. Click **Create User**

### Step 2: Generate Access Keys
1. Click on your new user
2. Go to **Security Credentials** tab
3. Scroll to **Access Keys** → **Create Access Key**
4. Select **Application running outside AWS**
5. Click **Next** → **Create Access Key**
6. **IMPORTANT**: Download the .csv file or copy both keys immediately

### Step 3: Add to Supabase
1. Go to your [Supabase Dashboard](https://supabase.com/dashboard)
2. Select your project
3. Go to **Project Settings** → **Edge Functions** → **Secrets**
4. Add the secret:
   - Name: `AWS_ACCESS_KEY_ID`
   - Value: Your access key (e.g., AKIAIOSFODNN7EXAMPLE)

**Note**: `AWS_SECRET_ACCESS_KEY` and `AWS_REGION` are already configured!

## How It Works

### Upload Flow
1. User uploads photo → Stored in Supabase Storage
2. Photo sent to `moderate-photo` edge function
3. **Quality Checks** (AWS Rekognition):
   - File size validation
   - Face detection
   - Brightness/lighting analysis
   - Sharpness/blur detection
   - Face visibility confidence
   - Face size in frame
4. **Content Moderation** (Sightengine - if configured):
   - Inappropriate content detection
   - Offensive content detection
5. Result: `approved`, `rejected`, or `pending`

### User Experience
- ✅ **Approved**: Photo added to profile immediately
- ❌ **Rejected**: Photo deleted, user sees specific reason
  - "Photo is too dark - please take a photo in better lighting"
  - "Photo is too blurry - please upload a sharper, clearer photo"
  - "Face not clearly visible - please upload a clearer photo"
  - "Multiple faces detected - please upload a solo photo"
- ⏳ **Pending**: Photo under manual review

## Quality Thresholds

```javascript
Brightness: 40-90 (0-100 scale)
Sharpness: 50+ (0-100 scale)
Face Confidence: 90%+ (0-100 scale)
Face Size: 5%+ of image area
File Size: 100KB minimum
```

## Testing
1. Upload a clear, well-lit solo photo → Should approve
2. Upload a dark photo → Should reject with "too dark"
3. Upload a blurry photo → Should reject with "too blurry"
4. Upload a group photo → Should reject with "multiple faces"
5. Upload a photo without face → Should reject with "no face detected"

## Cost Considerations
AWS Rekognition pricing:
- First 1M images/month: $1.00 per 1,000 images
- Typical dating app: ~2-6 photos per user
- 1,000 users = 2,000-6,000 images = $2-6/month

## Troubleshooting

**Photos always pending?**
- Check AWS credentials are correct in Supabase secrets
- Verify IAM user has AmazonRekognitionFullAccess policy
- Check edge function logs in Supabase dashboard

**All photos rejected?**
- Thresholds may be too strict for your use case
- Adjust values in `moderate-photo` edge function
- Test with various photo types

**Need to disable quality checks?**
- Remove AWS credentials from Supabase secrets
- Photos will skip quality validation and go to content moderation only
