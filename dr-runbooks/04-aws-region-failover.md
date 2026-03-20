# Runbook 04 — AWS Region Failover (Multi-Region DR)

| Field | Value |
|-------|-------|
| **Severity** | P0 — Disaster |
| **RTO Target** | 45 minutes |
| **RPO Target** | 15 minutes (based on RDS snapshot + S3 replication lag) |
| **Owner** | Kiran Zirpe — DevOps |
| **Last Updated** | March 2026 |
| **Primary Region** | ap-south-1 (Mumbai) |
| **DR Region** | ap-southeast-1 (Singapore) |
| **Trigger** | AWS confirms ap-south-1 regional outage. Engineering Head approves failover. |

---

## Pre-requisites (must exist before this runbook is needed)

- [ ] EKS cluster pre-provisioned in DR region (can be scaled to 0)
- [ ] RDS read replica exists in DR region
- [ ] Route53 health checks configured on primary ALB
- [ ] S3 cross-region replication enabled
- [ ] All Helm charts and Terraform state accessible from DR region
- [ ] Secrets replicated to DR region Secrets Manager

---

## Step 1 — Confirm it's a real regional outage (5 min)

```bash
# Check AWS Service Health
aws health describe-events \
  --filter eventTypeCategories=issue \
  --region us-east-1 \
  --query 'events[?affectedEntities[?entityValue==`ap-south-1`]]'

# Ping primary ALB from outside
curl -I https://<your-domain>/health
curl -I http://<primary-alb-dns>/health

# Check from a different region
aws ec2 describe-instances \
  --region ap-southeast-1 \
  --query 'Reservations[0]'
```

> Do NOT proceed to failover based on a single check. Confirm with AWS console + 2 engineers.

---

## Step 2 — Notify all stakeholders (2 min)

Post in **#incidents** Slack:
```
[DR EVENT] ap-south-1 regional outage confirmed at <time>.
Initiating failover to ap-southeast-1 (Singapore).
ETA: 45 minutes. Lead: Kiran Zirpe.
Do NOT deploy anything until all-clear is given.
```

---

## Step 3 — Scale up DR region EKS cluster (10 min)

```bash
# Switch to DR region
export DR_REGION=ap-southeast-1
export DR_CLUSTER=eks-prod-dr

# Update kubeconfig
aws eks update-kubeconfig --region $DR_REGION --name $DR_CLUSTER

# Scale up node group
aws eks update-nodegroup-config \
  --cluster-name $DR_CLUSTER \
  --nodegroup-name main-nodes \
  --scaling-config minSize=3,maxSize=15,desiredSize=5 \
  --region $DR_REGION

# Watch nodes come online
watch kubectl get nodes
```

---

## Step 4 — Promote RDS read replica to primary (10 min)

```bash
# Promote replica (this makes it writable — irreversible until re-sync)
aws rds promote-read-replica \
  --db-instance-identifier prod-db-replica-singapore \
  --region ap-southeast-1

# Wait for promotion to complete
aws rds wait db-instance-available \
  --db-instance-identifier prod-db-replica-singapore \
  --region ap-southeast-1

# Get new endpoint
aws rds describe-db-instances \
  --db-instance-identifier prod-db-replica-singapore \
  --region ap-southeast-1 \
  --query 'DBInstances[0].Endpoint.Address'
```

---

## Step 5 — Update Secrets Manager in DR region (3 min)

```bash
# Update DB connection string to point to promoted replica
aws secretsmanager update-secret \
  --secret-id prod/app/db-credentials \
  --secret-string "{\"host\":\"<new-dr-db-endpoint>\",\"port\":\"5432\",\"username\":\"admin\",\"password\":\"<password>\"}" \
  --region ap-southeast-1
```

---

## Step 6 — Deploy all services to DR cluster (10 min)

```bash
# Deploy each service using Helm
for SERVICE in payment-api user-service notification-service; do
  echo "Deploying $SERVICE..."
  helm upgrade --install $SERVICE ./helm/$SERVICE \
    --namespace prod \
    --set image.tag=<last-known-good-tag> \
    --set env=production \
    --region $DR_REGION \
    --atomic \
    --timeout 5m
done

# Verify all pods running
kubectl get pods -n prod
```

---

## Step 7 — Switch Route53 DNS to DR region (5 min)

```bash
# Get DR region ALB DNS
DR_ALB=$(aws elbv2 describe-load-balancers \
  --region ap-southeast-1 \
  --query 'LoadBalancers[?contains(LoadBalancerName,`prod`)].DNSName' \
  --output text)

echo "DR ALB: $DR_ALB"

# Apply DNS switch (prepare dr-dns-switch.json beforehand)
cat > /tmp/dr-dns-switch.json << EOF
{
  "Changes": [{
    "Action": "UPSERT",
    "ResourceRecordSet": {
      "Name": "api.yourdomain.com",
      "Type": "CNAME",
      "TTL": 60,
      "ResourceRecords": [{"Value": "$DR_ALB"}]
    }
  }]
}
EOF

aws route53 change-resource-record-sets \
  --hosted-zone-id <HOSTED_ZONE_ID> \
  --change-batch file:///tmp/dr-dns-switch.json
```

---

## Step 8 — Validate full recovery (5 min)

```bash
# Wait for DNS propagation
sleep 60

# Test all endpoints
curl -I https://api.yourdomain.com/health
curl -I https://api.yourdomain.com/v1/status

# Check all pods healthy
kubectl get pods --all-namespaces | grep -v Running | grep -v Completed

# Confirm DB writes working
kubectl run db-test --image=postgres:14 --restart=Never --rm -it -- \
  psql -h <dr-db-endpoint> -U admin -d <dbname> -c "INSERT INTO health_check VALUES(NOW());"
```

---

## Post-failover actions

- [ ] Post all-clear in #incidents with timestamp
- [ ] Update status page: "Service restored via DR region"
- [ ] Monitor DR region for 30 minutes for stability
- [ ] Begin post-mortem document
- [ ] Plan failback to primary region once ap-south-1 is restored

## Failback plan (after primary region recovers)

1. Re-establish RDS replication from DR promoted instance back to primary
2. Sync any data written during DR window
3. Redeploy services in primary region
4. Switch Route53 DNS back to primary ALB
5. Scale down DR region to minimum (cost saving)

---

## Contacts

| Role | Contact |
|------|---------|
| On-call DevOps | Kiran Zirpe — +91 9503500940 |
| Engineering Head | [Name] — [Number] |
| AWS TAM / Support | P0 via AWS Console |
| DNS / Domain Admin | [Name] — [Number] |
