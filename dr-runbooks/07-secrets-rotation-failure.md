# Runbook 07 — Secrets Manager Rotation Failure

| Field | Value |
|-------|-------|
| **Severity** | P1 — Critical |
| **RTO Target** | 10 minutes |
| **RPO Target** | N/A |
| **Owner** | Kiran Zirpe — DevOps |
| **Last Updated** | March 2026 |
| **Trigger** | App throwing auth errors, secrets rotation failed, pods cannot start |

---

## Symptoms

- Application logs: `AccessDeniedException`, `ResourceNotFoundException`, `AuthenticationError`
- Pods in CrashLoopBackOff immediately after scheduled secret rotation
- Lambda rotation function failed
- CloudWatch alarm: `SecretsManagerRotationFailed`

---

## Step 1 — Check secret status

```bash
# Check if rotation failed
aws secretsmanager describe-secret \
  --secret-id <secret-name> \
  --region ap-south-1 \
  --query '{Name:Name,RotationEnabled:RotationEnabled,LastRotatedDate:LastRotatedDate,LastChangedDate:LastChangedDate}'

# Check rotation Lambda logs
aws logs filter-log-events \
  --log-group-name /aws/lambda/<rotation-lambda-name> \
  --start-time $(date -d '1 hour ago' +%s000) \
  --filter-pattern ERROR \
  --region ap-south-1
```

---

## Step 2 — Retrieve current secret value

```bash
# Get current secret
aws secretsmanager get-secret-value \
  --secret-id <secret-name> \
  --region ap-south-1 \
  --query 'SecretString'

# Get previous version (if current is broken)
aws secretsmanager get-secret-value \
  --secret-id <secret-name> \
  --version-stage AWSPREVIOUS \
  --region ap-south-1 \
  --query 'SecretString'
```

---

## Step 3 — Roll back to previous secret version

```bash
# List all versions
aws secretsmanager list-secret-version-ids \
  --secret-id <secret-name> \
  --region ap-south-1

# Restore previous version as current
PREV_VERSION=$(aws secretsmanager describe-secret \
  --secret-id <secret-name> \
  --query 'VersionIdsToStages' \
  --region ap-south-1 | \
  python3 -c "import sys,json; d=json.load(sys.stdin); [print(k) for k,v in d.items() if 'AWSPREVIOUS' in v]")

aws secretsmanager update-secret-version-stage \
  --secret-id <secret-name> \
  --version-stage AWSCURRENT \
  --move-to-version-id $PREV_VERSION \
  --remove-from-version-id $(aws secretsmanager describe-secret \
    --secret-id <secret-name> \
    --query 'VersionIdsToStages' \
    --region ap-south-1 | \
    python3 -c "import sys,json; d=json.load(sys.stdin); [print(k) for k,v in d.items() if 'AWSCURRENT' in v]") \
  --region ap-south-1
```

---

## Step 4 — Manually update secret to known good value

```bash
# Set secret to a known working value
aws secretsmanager update-secret \
  --secret-id <secret-name> \
  --secret-string '{"username":"admin","password":"<known-good-password>","host":"<db-host>","port":"5432"}' \
  --region ap-south-1
```

---

## Step 5 — Restart pods to pick up fixed secret

```bash
# Force pods to restart and re-read secret
kubectl rollout restart deployment/<app-name> -n prod
kubectl rollout status deployment/<app-name> -n prod

# Verify pods are running
kubectl get pods -n prod -l app=<app-name>
kubectl logs -l app=<app-name> -n prod --tail=20
```

---

## Step 6 — Test secret access from pod

```bash
# Exec into pod and test secret retrieval
kubectl exec -it <pod-name> -n prod -- \
  aws secretsmanager get-secret-value \
  --secret-id <secret-name> \
  --region ap-south-1
```

---

## Step 7 — Fix rotation Lambda (prevent recurrence)

```bash
# Check Lambda function configuration
aws lambda get-function-configuration \
  --function-name <rotation-lambda-name> \
  --region ap-south-1

# Check Lambda has correct permissions
aws lambda get-policy \
  --function-name <rotation-lambda-name> \
  --region ap-south-1

# Manually invoke rotation Lambda to test
aws lambda invoke \
  --function-name <rotation-lambda-name> \
  --payload '{"SecretId":"<secret-name>","Step":"testSecret"}' \
  --region ap-south-1 \
  /tmp/lambda-output.json

cat /tmp/lambda-output.json
```

---

## Step 8 — Validate full recovery

```bash
# App health check
curl -I https://<app-endpoint>/health

# DB connectivity via app
curl https://<app-endpoint>/api/db-ping

# Confirm secret reads successfully
aws secretsmanager get-secret-value \
  --secret-id <secret-name> \
  --region ap-south-1 \
  --query 'SecretString' > /dev/null && echo "Secret OK"
```

---

## Post-incident actions

- [ ] Root cause of rotation failure documented
- [ ] Rotation Lambda fixed and tested against staging
- [ ] Alert added for `SecretsManagerRotationFailed` CloudWatch event
- [ ] DR rotation window changed to off-peak hours
- [ ] All pods confirmed healthy after recovery

---

## Prevention tips

```bash
# Always test rotation in staging first
aws secretsmanager rotate-secret \
  --secret-id staging/<secret-name> \
  --rotation-lambda-arn <lambda-arn> \
  --region ap-south-1

# Enable CloudWatch alarm for rotation failure
aws cloudwatch put-metric-alarm \
  --alarm-name SecretsManagerRotationFailed \
  --metric-name RotationFailed \
  --namespace AWS/SecretsManager \
  --statistic Sum \
  --period 300 \
  --threshold 1 \
  --comparison-operator GreaterThanOrEqualToThreshold \
  --evaluation-periods 1 \
  --alarm-actions <sns-topic-arn> \
  --region ap-south-1
```

---

## Contacts

| Role | Contact |
|------|---------|
| On-call DevOps | Kiran Zirpe — +91 9503500940 |
| Security Team | [Name] — [Number] |
| App Owner | [Name] — [Number] |
