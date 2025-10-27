# Scheduled Face Verification Setup Guide

## Overview

The scheduled verification system allows admins to configure automatic face consistency checks that run on a weekly or monthly basis. Jobs can be configured with custom filters, notification preferences, and execution history tracking.

## Features

- **Flexible Scheduling**: Configure weekly or monthly verification runs
- **Custom Filters**: Filter by profile creation date, photo count ranges
- **Email Notifications**: Notify admins on completion or only for flagged profiles
- **Execution History**: Track all job runs with detailed statistics
- **Manual Triggers**: Run scheduled jobs on-demand from the admin panel
- **Pause/Resume**: Control active scheduled jobs

## Database Tables

### scheduled_jobs
Stores job configurations:
- `schedule_type`: weekly, monthly, or custom
- `is_active`: Whether the job is currently active
- `filters`: JSONB object with filter criteria
- `notification_emails`: Array of admin emails to notify
- `notify_on_completion`: Send email when job completes
- `notify_on_flagged_only`: Only send notifications for flagged profiles

### job_execution_history
Tracks all job executions:
- `total_profiles_checked`: Number of profiles processed
- `profiles_flagged`: Profiles with consistency scores < 80%
- `profiles_passed`: Profiles with good consistency
- `average_consistency_score`: Average score across all checked profiles
- `flagged_profile_ids`: Array of profile IDs that were flagged
- `summary_stats`: Additional statistics in JSONB format

## Admin Panel

### Accessing the Scheduler

Navigate to `/admin/scheduler` to:
1. View all scheduled jobs
2. Create new scheduled jobs
3. Pause/resume active jobs
4. Run jobs manually
5. View execution history

### Creating a Scheduled Job

1. Click "Create Job" button
2. Select schedule type (Weekly or Monthly)
3. Enter notification email addresses (comma-separated)
4. Configure notification preferences:
   - Notify on completion: Get email when job finishes
   - Only notify for flagged: Only receive emails if profiles are flagged
5. Set optional filters:
   - Min/Max photos: Only check profiles with specific photo counts
   - Created before: Only check profiles created before a certain date
6. Click "Create Job"

### Managing Jobs

- **Run Now**: Manually trigger a job execution
- **Pause**: Temporarily disable a job
- **Delete**: Remove a job permanently

## Edge Function: run-scheduled-verification

This function processes scheduled verification jobs:

```typescript
// Invoke from external cron service or manually
await supabase.functions.invoke('run-scheduled-verification', {
  body: { scheduledJobId: 'uuid-here' }
});
```

### What It Does

1. Fetches job configuration from `scheduled_jobs`
2. Queries profiles based on configured filters
3. Compares all photos in each profile against the primary photo
4. Updates profile face consistency scores
5. Sends notifications to flagged users
6. Records execution results in `job_execution_history`
7. Sends completion email to admins

## Setting Up Automated Execution

Since Supabase doesn't have built-in cron scheduling, you need to trigger jobs externally:

### Option 1: GitHub Actions (Recommended)

Create `.github/workflows/scheduled-verification.yml`:

```yaml
name: Weekly Face Verification
on:
  schedule:
    - cron: '0 2 * * 1' # Every Monday at 2 AM UTC
  workflow_dispatch: # Allow manual trigger

jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - name: Trigger Verification
        run: |
          curl -X POST \
            'https://YOUR-PROJECT.supabase.co/functions/v1/run-scheduled-verification' \
            -H 'Authorization: Bearer ${{ secrets.SUPABASE_ANON_KEY }}' \
            -H 'Content-Type: application/json' \
            -d '{"scheduledJobId": "YOUR-JOB-ID"}'
```

### Option 2: External Cron Service

Use services like:
- **cron-job.org**: Free, reliable cron service
- **EasyCron**: Simple web-based cron
- **AWS EventBridge**: For AWS users

Configure to POST to:
```
https://YOUR-PROJECT.supabase.co/functions/v1/run-scheduled-verification
```

With body:
```json
{
  "scheduledJobId": "uuid-from-scheduled-jobs-table"
}
```

### Option 3: Supabase pg_cron (If Available)

If your Supabase plan includes pg_cron:

```sql
SELECT cron.schedule(
  'weekly-face-verification',
  '0 2 * * 1', -- Every Monday at 2 AM
  $$
  SELECT net.http_post(
    url := 'https://YOUR-PROJECT.supabase.co/functions/v1/run-scheduled-verification',
    headers := '{"Content-Type": "application/json", "Authorization": "Bearer YOUR-SERVICE-KEY"}'::jsonb,
    body := '{"scheduledJobId": "YOUR-JOB-ID"}'::jsonb
  );
  $$
);
```

## Execution History

The admin panel displays:
- **Started**: Timestamp when job began
- **Status**: running, completed, failed, or paused
- **Checked**: Total profiles processed
- **Flagged**: Profiles with low consistency scores
- **Avg Score**: Average consistency across all profiles

## Email Notifications

### To Users (Flagged Profiles)
When a profile is flagged (score < 80%):
```
Subject: Profile Photo Verification Alert
Body: Our automated verification detected inconsistencies in your profile photos.
      Please review your photos to ensure they all show the same person.
      Consistency Score: XX%
```

### To Admins (Job Completion)
When a job completes:
```
Subject: Scheduled Face Verification Complete
Body: 
- Total Checked: XX
- Flagged: XX
- Passed: XX
- Failed: XX
- Average Score: XX%
```

## Best Practices

1. **Start with Manual Runs**: Test jobs manually before scheduling
2. **Use Filters Wisely**: Limit batch sizes to avoid timeouts
3. **Monitor Execution History**: Check for patterns in flagged profiles
4. **Set Appropriate Notifications**: Balance between staying informed and avoiding spam
5. **Regular Review**: Check flagged profiles in the admin panel weekly

## Troubleshooting

### Job Not Running
- Check if job is marked as `is_active`
- Verify external cron service is configured correctly
- Check edge function logs in Supabase dashboard

### No Notifications Received
- Verify SendGrid API key is configured
- Check notification_emails array in job configuration
- Ensure notify_on_completion is enabled

### Profiles Not Being Checked
- Verify filters aren't too restrictive
- Check that profiles have at least 2 photos
- Review AWS Rekognition credentials

## Security

- Only admins can create/manage scheduled jobs (RLS policies)
- Service role key required for external cron triggers
- Job execution history is admin-only
- User notifications only include minimal information

## Performance

- Jobs process up to 100 profiles per run
- Profiles processed in batches of 5
- Each comparison takes ~1-2 seconds
- Typical job duration: 5-15 minutes for 100 profiles
