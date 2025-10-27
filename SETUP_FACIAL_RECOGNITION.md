# Facial Recognition Setup Guide

This guide explains how to set up AWS Rekognition for automated facial recognition to verify all photos on a profile contain the same person.

## Features

- **Automated Face Comparison**: Every uploaded photo is compared against the primary photo
- **Consistency Scoring**: Profiles receive a face consistency score (0-100%)
- **Email Notifications**: Users are notified when photos don't match
- **Admin Alerts**: Admin panel displays warnings for profiles with low consistency
- **Automatic Rejection**: Photos that don't match are automatically rejected

## AWS Rekognition Setup

### 1. Get AWS Credentials

1. Sign in to [AWS Console](https://console.aws.amazon.com/)
2. Navigate to **IAM** (Identity and Access Management)
3. Click **Users** → **Create User**
4. Enter username (e.g., `authentimatch-rekognition`)
5. Click **Next** → Attach policies directly
6. Search and select: **AmazonRekognitionFullAccess**
7. Click **Create User**

### 2. Generate Access Keys

1. Click on your new user
2. Go to **Security Credentials** tab
3. Scroll to **Access Keys** → **Create Access Key**
4. Select **Application running outside AWS**
5. Click **Next** → **Create Access Key**
6. **IMPORTANT**: Download the `.csv` file immediately
7. Note your:
   - `AWS_ACCESS_KEY_ID` (e.g., AKIAIOSFODNN7EXAMPLE)
   - `AWS_SECRET_ACCESS_KEY` (e.g., wJalrXUt...)
   - Choose your region (e.g., `us-east-1`)

### 3. Add to Supabase

1. Go to [Supabase Dashboard](https://supabase.com/dashboard)
2. Select your project → **Edge Functions**
3. Click **Manage Secrets**
4. Add the secret: `AWS_ACCESS_KEY_ID`
   - Value: Your access key from step 2

**Note**: `AWS_SECRET_ACCESS_KEY` and `AWS_REGION` are already configured.

## How It Works

### Photo Upload Flow

1. User uploads a photo
2. Photo passes quality validation (brightness, sharpness, face detection)
3. If not the first photo, face is compared to primary photo using AWS Rekognition
4. Similarity score is calculated (0-100%)
5. If similarity < 80%, photo is rejected and user is notified
6. Comparison results are stored in database

### Database Schema

**profiles table** (new columns):
- `face_consistency_score`: Average similarity across all photos
- `inconsistent_photos_count`: Number of photos that didn't match
- `last_face_check_at`: Timestamp of last check

**photo_face_comparisons table**:
- Stores individual comparison results
- Tracks similarity scores
- Maintains comparison history

### Admin Panel Features

The admin panel now displays:
- **Face Consistency Score**: Large percentage indicator (green if ≥80%, red if <80%)
- **Warning Badges**: Visual alerts for low consistency profiles
- **Photo Preview**: All photos displayed for manual review
- **Flagged Count**: Number of inconsistent photos detected

### Email Notifications

Users receive emails when:
- A photo upload is rejected due to face mismatch
- Includes similarity score and explanation
- Warns about potential account suspension

## API Endpoints

### compare-faces
Compares two photos using AWS Rekognition CompareFaces API.

**Request**:
```json
{
  "profileId": "uuid",
  "newPhotoUrl": "https://...",
  "primaryPhotoUrl": "https://..."
}
```

**Response**:
```json
{
  "faceMatch": true,
  "similarity": 95.3,
  "details": { ... }
}
```

## Thresholds

- **Face Match Threshold**: 80% similarity required
- **AWS Rekognition Threshold**: 70% (API parameter)
- **Consistency Warning**: Profiles below 80% average flagged for review

## Testing

1. Upload a primary photo
2. Upload another photo of the same person → Should succeed
3. Upload a photo of a different person → Should be rejected
4. Check admin panel for consistency score

## Troubleshooting

**Photos always rejected**:
- Verify AWS credentials are correct
- Check AWS region matches your setup
- Ensure IAM user has Rekognition permissions

**No consistency scores showing**:
- Scores only appear after multiple photos uploaded
- Primary photo must exist first
- Check browser console for errors

**Email notifications not working**:
- Verify SendGrid API key is configured
- Check email templates in `emailService.ts`

## Cost Considerations

AWS Rekognition pricing (as of 2024):
- First 1M images/month: $1.00 per 1,000 images
- CompareFaces: $0.001 per image analyzed

For a dating app with 10,000 users uploading 5 photos each:
- 50,000 comparisons = ~$50/month

## Security

- API keys stored as Supabase secrets (never in frontend)
- Face comparison runs server-side only
- Results stored in database with RLS policies
- Admin-only access to consistency scores
