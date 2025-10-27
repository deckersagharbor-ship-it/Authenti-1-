# Real-Time Analytics Dashboard Setup Guide

## Overview

The admin analytics dashboard now features real-time updates using Supabase Realtime subscriptions. The dashboard automatically refreshes when:
- New users sign up
- Users complete verification
- Photos are approved or rejected
- New photos are uploaded

## Features

### Live Activity Feed
- Shows recent actions in real-time
- Displays user signups, verifications, photo approvals/rejections
- Auto-scrolling feed with timestamps
- Live indicator when updates occur

### Real-Time Metrics
- Total users count updates instantly
- Verified users count updates on verification
- Photo counts update on uploads
- Visual refresh indicator shows when data is updating

### Interactive Charts
- Charts automatically refresh with new data
- Date range filtering (7/30/90 days)
- CSV export functionality for all metrics

## Supabase Setup

### 1. Enable Realtime for Tables

Run these SQL commands in your Supabase SQL Editor:

```sql
-- Enable realtime for profiles table
ALTER PUBLICATION supabase_realtime ADD TABLE profiles;

-- Enable realtime for profile_photos table
ALTER PUBLICATION supabase_realtime ADD TABLE profile_photos;
```

### 2. Verify Realtime is Enabled

Check that realtime is enabled:

```sql
SELECT schemaname, tablename 
FROM pg_publication_tables 
WHERE pubname = 'supabase_realtime';
```

You should see both `profiles` and `profile_photos` tables listed.

### 3. Row Level Security (RLS)

Ensure RLS policies allow admins to subscribe to changes:

```sql
-- Allow admins to read all profiles
CREATE POLICY "Admins can view all profiles"
ON profiles FOR SELECT
TO authenticated
USING (
  EXISTS (
    SELECT 1 FROM profiles
    WHERE profiles.id = auth.uid()
    AND profiles.role = 'admin'
  )
);

-- Allow admins to read all photos
CREATE POLICY "Admins can view all photos"
ON profile_photos FOR SELECT
TO authenticated
USING (
  EXISTS (
    SELECT 1 FROM profiles
    WHERE profiles.id = auth.uid()
    AND profiles.role = 'admin'
  )
);
```

## How It Works

### Realtime Subscriptions

The dashboard sets up subscriptions on component mount:

1. **Profile Changes**: Listens for INSERT and UPDATE events
   - New signups trigger activity feed updates
   - Verification completions update metrics and feed

2. **Photo Changes**: Listens for all events (INSERT, UPDATE, DELETE)
   - New uploads increment photo count
   - Approvals/rejections add to activity feed

### Activity Feed Logic

Activities are:
- Added to the top of the feed (newest first)
- Limited to 50 items in memory
- Fetched from database on initial load (last 20 activities)
- Updated in real-time as events occur

### Refresh Indicator

A green "Updating..." badge appears when:
- New data is received via subscriptions
- Metrics are being recalculated
- Charts are being refreshed
- Disappears after 1 second

## Usage

### Accessing the Dashboard

1. Log in as an admin user
2. Navigate to `/admin/analytics`
3. The dashboard loads with current metrics
4. Activity feed shows recent actions
5. Real-time updates appear automatically

### Date Range Filtering

- Select 7, 30, or 90 days from dropdown
- Charts update to show selected timeframe
- Activity feed shows all recent activities regardless of range

### Exporting Data

Click "Export CSV" to download:
- Total users count
- Verified users count
- Total photos count
- Total matches (placeholder)
- Total messages (placeholder)

## Troubleshooting

### No Real-Time Updates

1. Check Supabase realtime is enabled for tables
2. Verify user has admin role
3. Check browser console for subscription errors
4. Ensure RLS policies allow SELECT for admin users

### Activity Feed Empty

1. Verify profiles and photos tables have data
2. Check `created_at` and `updated_at` timestamps exist
3. Ensure RLS policies allow reading the data

### Performance Issues

If experiencing lag:
1. Limit activity feed to fewer items
2. Reduce subscription event handlers
3. Debounce rapid updates
4. Consider pagination for large datasets

## Best Practices

1. **Monitor Subscription Count**: Each dashboard instance creates subscriptions
2. **Clean Up**: Subscriptions are automatically cleaned up on unmount
3. **Rate Limiting**: Updates are debounced to prevent UI thrashing
4. **Error Handling**: All subscription errors are logged to console

## Future Enhancements

- Real-time chart updates (currently uses generated data)
- WebSocket connection status indicator
- Configurable activity feed filters
- Push notifications for critical events
- Historical activity search and filtering
