# Runbook 03 — CI/CD Pipeline Failure

| Field | Value |
|-------|-------|
| **Severity** | P2 — High |
| **RTO Target** | 15 minutes |
| **RPO Target** | N/A — no data loss, code changes queued in Git |
| **Owner** | Kiran Zirpe — DevOps |
| **Last Updated** | March 2026 |
| **Trigger** | Jenkins/GitHub Actions pipeline stuck, build failing, deployment not reaching production |

---

## Symptoms

- GitHub Actions workflow stuck in "Queued" or "In progress" for > 15 minutes
- Jenkins job showing red/failed with no clear error
- Docker image not pushed to ECR
- Helm deployment not triggered after merge to main
- Developers cannot release — pipeline completely blocked

---

## Scenario A — GitHub Actions pipeline stuck / failing

### Check workflow run logs
```bash
# Via GitHub CLI
gh run list --repo <org>/<repo> --limit 10
gh run view <run-id> --log
gh run view <run-id> --log-failed   # only failed steps
```

### Re-run failed jobs
```bash
gh run rerun <run-id> --failed
```

### Common GitHub Actions fixes

**Fix 1 — Runner out of disk space (self-hosted runners):**
```bash
# SSH into self-hosted runner
df -h
# Clean Docker cache
docker system prune -af
docker volume prune -f
# Clean old workspace
rm -rf /home/runner/_work/_temp/*
```

**Fix 2 — ECR push permission denied:**
```bash
# Check OIDC role has ECR permissions
aws iam get-role-policy \
  --role-name github-actions-ecr-role \
  --policy-name ECRPolicy

# Verify ECR repo exists
aws ecr describe-repositories \
  --repository-names <repo-name> \
  --region ap-south-1
```

**Fix 3 — Helm deploy step failing:**
```bash
# Update kubeconfig manually and test
aws eks update-kubeconfig --region ap-south-1 --name <cluster>
helm upgrade --install <release> ./helm/<chart> \
  --namespace <namespace> \
  --dry-run   # test first without applying
```

---

## Scenario B — Jenkins pipeline stuck / broken

### Check Jenkins agent status
```bash
# List all agents and their status
curl -s http://<jenkins-url>/computer/api/json \
  --user <user>:<api-token> | jq '.computer[] | {name:.displayName, offline:.offline}'
```

### Restart a stuck build
```bash
# Kill stuck build via CLI
curl -X POST http://<jenkins-url>/job/<job-name>/<build-number>/stop \
  --user <user>:<api-token>
```

### Jenkins agent offline — restart it
```bash
# If agent is a separate EC2 instance
aws ec2 reboot-instances --instance-ids <agent-instance-id> --region ap-south-1

# If agent is a pod in Kubernetes
kubectl delete pod <jenkins-agent-pod> -n jenkins
# Jenkins will auto-spawn a new agent pod
```

### Clear Jenkins workspace
```bash
curl -X POST \
  http://<jenkins-url>/job/<job-name>/doWipeOutWorkspace \
  --user <user>:<api-token>
```

### Jenkins out of disk space
```bash
# SSH into Jenkins master
df -h /var/jenkins_home

# Clear old builds (keeps last 10)
find /var/jenkins_home/jobs -name "builds" -type d | while read dir; do
  ls -t "$dir" | tail -n +11 | xargs -I{} rm -rf "$dir/{}"
done

# Clear Docker cache on Jenkins host
docker system prune -af
```

---

## Scenario C — Docker build failing

**Build locally to debug:**
```bash
docker build -t test-image:local . \
  --no-cache \
  --progress=plain 2>&1 | tee build.log
```

**Check ECR authentication:**
```bash
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  <account-id>.dkr.ecr.ap-south-1.amazonaws.com
```

**Check image vulnerability scan results:**
```bash
aws ecr describe-image-scan-findings \
  --repository-name <repo-name> \
  --image-id imageTag=<tag> \
  --region ap-south-1 \
  --query 'imageScanFindings.findingSeverityCounts'
```

---

## Scenario D — Emergency manual deploy (bypass pipeline)

> Use this ONLY when pipeline is broken and production needs an urgent fix.

```bash
# 1. Authenticate
aws eks update-kubeconfig --region ap-south-1 --name <cluster>

# 2. Build and push image manually
docker build -t <app>:<hotfix-tag> .
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin <ecr-uri>
docker tag <app>:<hotfix-tag> <ecr-uri>/<app>:<hotfix-tag>
docker push <ecr-uri>/<app>:<hotfix-tag>

# 3. Deploy via Helm
helm upgrade <release> ./helm/<chart> \
  --namespace prod \
  --set image.tag=<hotfix-tag> \
  --atomic \
  --timeout 5m

# 4. Verify
kubectl rollout status deployment/<app> -n prod
```

> **Always document manual deploys** in #deployments Slack channel with: who, what, why, when.

---

## Post-incident actions

- [ ] Root cause documented in Jira
- [ ] Pipeline fixed and re-run on main branch
- [ ] Confirm automated deployments working again
- [ ] Add pipeline health check to monitoring dashboard
- [ ] Review if SonarQube quality gate caused false block

---

## Contacts

| Role | Contact |
|------|---------|
| On-call DevOps | Kiran Zirpe — +91 9503500940 |
| Engineering Lead | [Name] — [Number] |
| GitHub Support | https://githubstatus.com |
