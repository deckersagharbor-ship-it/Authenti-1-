# AI Photo Moderation Setup Guide

## Overview
The Authenti connections platform includes automated AI-powered photo moderation that analyzes uploaded profile photos for:
- Face detection (must contain exactly 1 face)
- Inappropriate content (nudity, explicit material)
- Offensive content (hate symbols, violence)
- Age verification (must appear 18+)


## How It Works
1. User uploads a profile photo
2. Photo is automatically sent to AI moderation API
3. AI analyzes the photo against criteria
4. Photo is auto-approved, auto-rejected, or flagged for manual review
5. User receives email notification of the decision

## Setup Instructions

### Option 1: Sightengine (Recommended)
1. Sign up at https://sightengine.com/
2. Get your API credentials (API User + API Secret)
3. Add to Supabase secrets:
   ```bash
   supabase secrets set SIGHTENGINE_API_USER=your_api_user
   supabase secrets set SIGHTENGINE_API_SECRET=your_api_secret
   ```

### Option 2: AWS Rekognition
1. Create AWS account and enable Rekognition
2. Create IAM user with Rekognition permissions
3. Add to Supabase secrets:
   ```bash
   supabase secrets set AWS_ACCESS_KEY_ID=your_key
   supabase secrets set AWS_SECRET_ACCESS_KEY=your_secret
   supabase secrets set AWS_REGION=us-east-1
   ```

### Option 3: Azure AI Content Safety
1. Create Azure account and Content Safety resource
2. Get your API key and endpoint
3. Add to Supabase secrets:
   ```bash
   supabase secrets set AZURE_CONTENT_SAFETY_KEY=your_key
   supabase secrets set AZURE_CONTENT_SAFETY_ENDPOINT=your_endpoint
   ```

## Without API Keys
If no API keys are configured, the system will:
- Default all photos to "pending" status
- Require manual admin review
- Still send email notifications after admin decisions

## Moderation Criteria
Photos are automatically approved if they pass ALL checks:
- ✅ Contains exactly 1 face
- ✅ No nudity or explicit content
- ✅ No offensive/violent content
- ✅ Estimated age 18+
- ✅ Sufficient image quality

Photos are auto-rejected if they fail ANY check:
- ❌ No face detected
- ❌ Multiple faces detected
- ❌ Inappropriate content
- ❌ Appears under 18
- ❌ Offensive material

## Admin Override
Admins can always manually review and override AI decisions at `/admin/photos`
