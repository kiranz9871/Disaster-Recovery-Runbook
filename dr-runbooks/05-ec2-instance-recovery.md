# Runbook 05 — EC2 Instance Recovery

| Field | Value |
|-------|-------|
| **Severity** | P1 — Critical |
| **RTO Target** | 15 minutes |
| **RPO Target** | Time of last AMI snapshot |
| **Owner** | Kiran Zirpe — DevOps |
| **Last Updated** | March 2026 |
| **Trigger** | Production EC2 instance unresponsive, SSH failing, app returning 502 |

---

## Symptoms

- SSH connection timing out
- CloudWatch agent stopped sending metrics
- Status checks failing in EC2 console
- ALB target group showing instance as unhealthy
- High CPU/memory with no response

---

## Step 1 — Check instance and system status

```bash
# Check instance status checks
aws ec2 describe-instance-status \
  --instance-ids <instance-id> \
  --region ap-south-1 \
  --query 'InstanceStatuses[0].{InstanceStatus:InstanceStatus.Status,SystemStatus:SystemStatus.Status}'

# Check instance state
aws ec2 describe-instances \
  --instance-ids <instance-id> \
  --query 'Reservations[0].Instances[0].State.Name' \
  --region ap-south-1
```

---

## Step 2 — Try instance reboot first (least disruptive)

```bash
aws ec2 reboot-instances \
  --instance-ids <instance-id> \
  --region ap-south-1

# Wait and check status
aws ec2 wait instance-status-ok \
  --instance-ids <instance-id> \
  --region ap-south-1
```

---

## Step 3 — If reboot fails — stop/start (clears host-level issues)

```bash
# Stop instance (EBS data is preserved)
aws ec2 stop-instances \
  --instance-ids <instance-id> \
  --region ap-south-1

aws ec2 wait instance-stopped \
  --instance-ids <instance-id> \
  --region ap-south-1

# Start on fresh host
aws ec2 start-instances \
  --instance-ids <instance-id> \
  --region ap-south-1

aws ec2 wait instance-running \
  --instance-ids <instance-id> \
  --region ap-south-1
```

---

## Step 4 — Check system logs without SSH

```bash
# Get console output (last 64KB of boot log)
aws ec2 get-console-output \
  --instance-id <instance-id> \
  --region ap-south-1 \
  --output text

# Use EC2 Session Manager (no SSH needed)
aws ssm start-session \
  --target <instance-id> \
  --region ap-south-1
```

---

## Step 5 — Disk full recovery (common cause)

```bash
# Via Session Manager
df -h
# Find large files
du -sh /* 2>/dev/null | sort -rh | head -20
# Clean logs
sudo find /var/log -name "*.log" -mtime +7 -delete
sudo journalctl --vacuum-time=3d
# Clean Docker
docker system prune -af
```

---

## Step 6 — Replace instance from AMI (if instance is unrecoverable)

**Find latest AMI snapshot:**
```bash
aws ec2 describe-images \
  --owners self \
  --filters "Name=name,Values=prod-app-*" \
  --query 'reverse(sort_by(Images,&CreationDate))[0].{ID:ImageId,Name:Name,Date:CreationDate}' \
  --region ap-south-1
```

**Launch replacement instance:**
```bash
aws ec2 run-instances \
  --image-id <ami-id> \
  --instance-type t3.medium \
  --key-name <key-pair-name> \
  --security-group-ids <sg-id> \
  --subnet-id <subnet-id> \
  --iam-instance-profile Name=<instance-profile> \
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=prod-app-replacement}]' \
  --region ap-south-1
```

**Register new instance with ALB target group:**
```bash
aws elbv2 register-targets \
  --target-group-arn <target-group-arn> \
  --targets Id=<new-instance-id> \
  --region ap-south-1

# Deregister failed instance
aws elbv2 deregister-targets \
  --target-group-arn <target-group-arn> \
  --targets Id=<old-instance-id> \
  --region ap-south-1
```

---

## Step 7 — Validate recovery

```bash
# Check instance health in target group
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn> \
  --region ap-south-1

# Test application
curl -I https://<alb-dns>/health

# Check CloudWatch agent is running
aws ssm start-session --target <instance-id> --region ap-south-1
# Then inside session:
sudo systemctl status amazon-cloudwatch-agent
```

---

## Post-incident actions

- [ ] Root cause identified (disk? OOM? kernel panic?)
- [ ] Auto Scaling Group configured (prevents single-instance failures)
- [ ] AMI backup schedule verified (should be daily)
- [ ] CloudWatch alarm for instance status check failures reviewed
- [ ] Add instance to SSM managed instances for future SSH-less access

---

## Contacts

| Role | Contact |
|------|---------|
| On-call DevOps | Kiran Zirpe — +91 9503500940 |
| Engineering Lead | [Name] — [Number] |
