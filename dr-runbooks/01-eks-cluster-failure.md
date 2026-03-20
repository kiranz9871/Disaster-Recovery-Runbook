# Runbook 01 — EKS Cluster Failure

| Field            | Value         |
|------------------|---------------|
| **Severity**     | P1 — Critical |
| **RTO Target**   | 30 minutes    |
| **RPO Target**   | 0 (stateless workloads) |
| **Owner**        | Kiran Zirpe — DevOps |
| **Last Updated** | March 2026    |
| **Trigger**      | EKS cluster API unreachable, nodes NotReady, pods CrashLoopBackOff across 3+ services |

---

## Symptoms

- `kubectl` commands time out or return connection refused
- CloudWatch alarms fire for EKS node CPU/memory
- Multiple services returning 503 / connection errors
- Grafana dashboards show all pods as down

---

## Step 1 — Diagnose the problem

**Check cluster status:**
```bash
aws eks describe-cluster --name <cluster-name> --region ap-south-1 \
  --query 'cluster.status'
```

**Check node status:**
```bash
kubectl get nodes
kubectl describe node <node-name>   # look for "Conditions" section
```

**Check pod status:**
```bash
kubectl get pods --all-namespaces | grep -v Running | grep -v Completed
kubectl describe pod <failing-pod> -n <namespace>
```

**Check recent events:**
```bash
kubectl get events --all-namespaces --sort-by='.lastTimestamp' | tail -30
```

---

## Step 2 — Node group issues (most common cause)

**Check node group health:**
```bash
aws eks describe-nodegroup \
  --cluster-name <cluster-name> \
  --nodegroup-name <nodegroup-name> \
  --region ap-south-1
```

**If nodes are in degraded state — force refresh:**
```bash
aws eks update-nodegroup-config \
  --cluster-name <cluster-name> \
  --nodegroup-name <nodegroup-name> \
  --scaling-config minSize=0,maxSize=10,desiredSize=0 \
  --region ap-south-1

# Wait 2 min, then scale back up
aws eks update-nodegroup-config \
  --cluster-name <cluster-name> \
  --nodegroup-name <nodegroup-name> \
  --scaling-config minSize=2,maxSize=10,desiredSize=3 \
  --region ap-south-1
```

**Watch nodes come back:**
```bash
watch kubectl get nodes
```

---

## Step 3 — If nodes are healthy but pods are failing

**Restart all deployments in a namespace:**
```bash
kubectl rollout restart deployment -n <namespace>
```

**Restart a specific service:**
```bash
kubectl rollout restart deployment/<service-name> -n <namespace>
kubectl rollout status deployment/<service-name> -n <namespace>
```

**Check HPA (autoscaler) is not throttling:**
```bash
kubectl get hpa -n <namespace>
kubectl describe hpa <hpa-name> -n <namespace>
```

---

## Step 4 — If EKS control plane is unreachable

```bash
# Check AWS Service Health first
aws health describe-events \
  --filter eventTypeCategories=issue \
  --region ap-south-1

# Update kubeconfig with fresh token
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name <cluster-name>

# Test connectivity
kubectl cluster-info
```

If control plane is confirmed down — escalate to AWS Support (P1 ticket) and proceed to **Runbook 04 (Region Failover)**.

---

## Step 5 — Rollback a bad deployment

```bash
# Check rollout history
kubectl rollout history deployment/<service-name> -n <namespace>

# Rollback to previous version
kubectl rollout undo deployment/<service-name> -n <namespace>

# Rollback to specific revision
kubectl rollout undo deployment/<service-name> --to-revision=2 -n <namespace>

# Monitor rollback
kubectl rollout status deployment/<service-name> -n <namespace>
```

---

## Step 6 — Validate recovery

```bash
# All nodes Ready
kubectl get nodes

# All pods Running
kubectl get pods --all-namespaces | grep -v Running | grep -v Completed

# Check service endpoints are healthy
kubectl get svc --all-namespaces
curl -I https://<your-service-endpoint>/health
```

---

## Step 7 — Post-incident actions

- [ ] Post all-clear in #incidents Slack channel
- [ ] Update status page
- [ ] Document timeline in post-mortem (use template: `docs/postmortem-template.md`)
- [ ] Open Jira ticket for root cause fix
- [ ] Schedule DR drill follow-up

---

## Common causes & quick fixes

| Cause | Fix |
|-------|-----|
| Node disk full | `kubectl drain <node>` → terminate node → let ASG replace |
| OOMKilled pods | Increase memory limits in Helm values |
| Image pull error | Check ECR permissions, verify image tag exists |
| CrashLoopBackOff | `kubectl logs <pod> --previous` to see crash reason |
| Pending pods | Check resource requests vs node capacity |
| CNI plugin failure | Restart `aws-node` daemonset: `kubectl rollout restart ds/aws-node -n kube-system` |

---

## Contacts

| Role | Contact |
|------|---------|
| On-call DevOps | Kiran Zirpe — +91 9503500940 |
| Engineering Lead | [Name] — [Number] |
| AWS Support | P1 via AWS Console |
