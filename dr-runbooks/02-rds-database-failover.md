# Runbook 02 — RDS Database Failover

| Field | Value |
|-------|-------|
| **Severity** | P1 — Critical |
| **RTO Target** | 20 minutes |
| **RPO Target** | 5 minutes (Multi-AZ) / Up to 24 hours (snapshot restore) |
| **Owner** | Kiran Zirpe — DevOps |
| **Last Updated** | March 2026 |
| **Trigger** | App returning DB connection errors, RDS console shows instance unavailable |

---

## Symptoms

- Application logs showing `Connection refused` or `ECONNREFUSED 5432`
- RDS instance status is `failing-over`, `rebooting`, or `incompatible-restore`
- CloudWatch metric `DatabaseConnections` drops to 0
- Alerts firing from RDS Enhanced Monitoring

---

## Step 1 — Check RDS instance status

```bash
aws rds describe-db-instances \
  --db-instance-identifier <db-instance-id> \
  --region ap-south-1 \
  --query 'DBInstances[0].{Status:DBInstanceStatus, Endpoint:Endpoint.Address, MultiAZ:MultiAZ}'
```

**Check recent RDS events:**
```bash
aws rds describe-events \
  --source-identifier <db-instance-id> \
  --source-type db-instance \
  --duration 60 \
  --region ap-south-1
```

---

## Step 2 — Multi-AZ automatic failover (fastest recovery)

If your RDS is Multi-AZ enabled, AWS triggers automatic failover within 1–2 minutes.

**Force a manual failover (if not triggered automatically):**
```bash
aws rds reboot-db-instance \
  --db-instance-identifier <db-instance-id> \
  --force-failover \
  --region ap-south-1
```

**Monitor failover progress:**
```bash
watch aws rds describe-db-instances \
  --db-instance-identifier <db-instance-id> \
  --query 'DBInstances[0].DBInstanceStatus' \
  --region ap-south-1
```

> The endpoint DNS does NOT change during Multi-AZ failover. Your app will reconnect automatically once failover completes.

---

## Step 3 — Restore from snapshot (if instance is unrecoverable)

**Find the latest snapshot:**
```bash
aws rds describe-db-snapshots \
  --db-instance-identifier <db-instance-id> \
  --query 'reverse(sort_by(DBSnapshots, &SnapshotCreateTime))[0].{ID:DBSnapshotIdentifier, Time:SnapshotCreateTime, Status:Status}' \
  --region ap-south-1
```

**Restore from snapshot:**
```bash
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier <new-db-instance-id> \
  --db-snapshot-identifier <snapshot-id> \
  --db-instance-class db.t3.medium \
  --multi-az \
  --region ap-south-1
```

**Wait for restore to complete (can take 10–20 min):**
```bash
aws rds wait db-instance-available \
  --db-instance-identifier <new-db-instance-id> \
  --region ap-south-1
```

---

## Step 4 — Update application connection string

**Get new endpoint:**
```bash
aws rds describe-db-instances \
  --db-instance-identifier <new-db-instance-id> \
  --query 'DBInstances[0].Endpoint.Address' \
  --region ap-south-1
```

**Update in AWS Secrets Manager:**
```bash
aws secretsmanager update-secret \
  --secret-id prod/app/db-credentials \
  --secret-string '{"host":"<new-endpoint>","port":"5432","username":"admin","password":"<password>"}' \
  --region ap-south-1
```

**Restart application pods to pick up new secret:**
```bash
kubectl rollout restart deployment/<app-name> -n prod
kubectl rollout status deployment/<app-name> -n prod
```

---

## Step 5 — Validate DB recovery

```bash
# Test DB connectivity from a debug pod
kubectl run db-test --image=postgres:14 --restart=Never --rm -it -- \
  psql -h <rds-endpoint> -U admin -d <dbname> -c "SELECT NOW();"

# Check application health endpoint
curl https://<app-endpoint>/health

# Check error rate in CloudWatch
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name DatabaseConnections \
  --dimensions Name=DBInstanceIdentifier,Value=<db-id> \
  --start-time $(date -u -d '10 minutes ago' +%Y-%m-%dT%H:%M:%S) \
  --end-time $(date -u +%Y-%m-%dT%H:%M:%S) \
  --period 60 \
  --statistics Average \
  --region ap-south-1
```

---

## Step 6 — Post-incident actions

- [ ] Confirm Multi-AZ is enabled (should always be on for prod)
- [ ] Verify automated backups retention is set to 7+ days
- [ ] Review RDS parameter group — check `max_connections`
- [ ] Post-mortem within 24 hours
- [ ] Update this runbook if anything was missing

---

## RDS health checks — run daily in prod

```bash
# Check backup status
aws rds describe-db-instances \
  --query 'DBInstances[*].{ID:DBInstanceIdentifier,BackupRetention:BackupRetentionPeriod,MultiAZ:MultiAZ,Status:DBInstanceStatus}' \
  --region ap-south-1 \
  --output table

# List snapshots older than 7 days (cleanup check)
aws rds describe-db-snapshots \
  --snapshot-type automated \
  --region ap-south-1 \
  --query 'DBSnapshots[?SnapshotCreateTime<=`2026-03-13`].{ID:DBSnapshotIdentifier,Time:SnapshotCreateTime}'
```

---

## Contacts

| Role | Contact |
|------|---------|
| On-call DevOps | Kiran Zirpe — +91 9503500940 |
| DBA / Data Owner | [Name] — [Number] |
| AWS Support | P1 via AWS Console |
