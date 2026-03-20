# Runbook 06 — S3 Data Recovery

| Field | Value |
|-------|-------|
| **Severity** | P1 — Critical |
| **RTO Target** | 20 minutes |
| **RPO Target** | Based on versioning history / replication lag |
| **Owner** | Kiran Zirpe — DevOps |
| **Last Updated** | March 2026 |
| **Trigger** | Accidental file deletion, bucket emptied, data corruption detected |

---

## Symptoms

- Application errors referencing missing S3 objects
- `NoSuchKey` errors in application logs
- Someone ran `aws s3 rm --recursive` on wrong bucket
- Corrupted files uploaded, overwriting good data

---

## Step 1 — DO NOT WRITE to the affected bucket

Stop any automated processes writing to the bucket immediately.

```bash
# Block all public access (if not already done)
aws s3api put-public-access-block \
  --bucket <bucket-name> \
  --public-access-block-configuration \
    BlockPublicAcls=true,IgnorePublicAcls=true,BlockPublicPolicy=true,RestrictPublicBuckets=true

# Temporarily deny all writes using bucket policy
aws s3api put-bucket-policy \
  --bucket <bucket-name> \
  --policy '{
    "Version":"2012-10-17",
    "Statement":[{
      "Effect":"Deny",
      "Principal":"*",
      "Action":["s3:PutObject","s3:DeleteObject"],
      "Resource":"arn:aws:s3:::<bucket-name>/*"
    }]
  }'
```

---

## Step 2 — Check if versioning is enabled

```bash
aws s3api get-bucket-versioning \
  --bucket <bucket-name> \
  --region ap-south-1
```

---

## Step 3A — Restore deleted files (versioning enabled)

**List deleted objects:**
```bash
aws s3api list-object-versions \
  --bucket <bucket-name> \
  --query 'DeleteMarkers[?IsLatest==`true`].{Key:Key,VersionId:VersionId}' \
  --output json > deleted-objects.json

cat deleted-objects.json
```

**Restore specific file (remove delete marker):**
```bash
aws s3api delete-object \
  --bucket <bucket-name> \
  --key <object-key> \
  --version-id <delete-marker-version-id>
```

**Restore ALL deleted files (batch):**
```bash
# Script to remove all delete markers
aws s3api list-object-versions \
  --bucket <bucket-name> \
  --query 'DeleteMarkers[?IsLatest==`true`].[Key,VersionId]' \
  --output text | while read KEY VID; do
    echo "Restoring: $KEY"
    aws s3api delete-object \
      --bucket <bucket-name> \
      --key "$KEY" \
      --version-id "$VID"
done
```

---

## Step 3B — Restore from cross-region replica

```bash
# Check replication bucket
aws s3 ls s3://<replica-bucket-name>/

# Copy back from replica to source
aws s3 sync \
  s3://<replica-bucket-name>/<prefix>/ \
  s3://<source-bucket-name>/<prefix>/ \
  --region ap-south-1
```

---

## Step 3C — Restore from AWS Backup (if configured)

```bash
# List recovery points
aws backup list-recovery-points-by-resource \
  --resource-arn arn:aws:s3:::<bucket-name> \
  --region ap-south-1 \
  --query 'RecoveryPoints[*].{ID:RecoveryPointArn,Date:CreationDate,Status:Status}'

# Start restore job
aws backup start-restore-job \
  --recovery-point-arn <recovery-point-arn> \
  --iam-role-arn arn:aws:iam::<account-id>:role/AWSBackupDefaultServiceRole \
  --resource-type S3 \
  --metadata DestinationBucketName=<restore-target-bucket> \
  --region ap-south-1
```

---

## Step 4 — Validate recovered data

```bash
# Count objects in bucket
aws s3 ls s3://<bucket-name> --recursive | wc -l

# Compare with expected count (from last audit)
aws s3api list-objects-v2 \
  --bucket <bucket-name> \
  --query 'KeyCount'

# Test specific critical files
aws s3 cp s3://<bucket-name>/<critical-file> /tmp/test-file
ls -la /tmp/test-file
```

---

## Step 5 — Remove write block and restore normal operations

```bash
# Remove deny-write policy
aws s3api delete-bucket-policy --bucket <bucket-name>

# Re-apply correct bucket policy from Terraform
terraform apply -target=aws_s3_bucket_policy.<bucket-resource>
```

---

## Post-incident actions

- [ ] Enable S3 Versioning on all production buckets (if not already)
- [ ] Enable Cross-Region Replication for critical buckets
- [ ] Set S3 Object Lock on compliance-critical data
- [ ] Enable S3 Access Logging to track who deleted what
- [ ] Set up AWS Config rule to alert on versioning disabled
- [ ] Review IAM policies — who has `s3:DeleteObject` on prod?

---

## Prevention checklist

```bash
# Enable versioning (run on all prod buckets)
aws s3api put-bucket-versioning \
  --bucket <bucket-name> \
  --versioning-configuration Status=Enabled

# Enable MFA delete (highest protection)
aws s3api put-bucket-versioning \
  --bucket <bucket-name> \
  --versioning-configuration 'Status=Enabled,MFADelete=Enabled' \
  --mfa '<mfa-serial> <mfa-code>'

# Enable access logging
aws s3api put-bucket-logging \
  --bucket <bucket-name> \
  --bucket-logging-status '{
    "LoggingEnabled": {
      "TargetBucket": "<logging-bucket>",
      "TargetPrefix": "<bucket-name>/"
    }
  }'
```

---

## Contacts

| Role | Contact |
|------|---------|
| On-call DevOps | Kiran Zirpe — +91 9503500940 |
| Data Owner | [Name] — [Number] |
| AWS Support | P1 via AWS Console |
