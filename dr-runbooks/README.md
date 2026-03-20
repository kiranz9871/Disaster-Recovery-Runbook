# DR Runbooks — AWS DevOps

**Author:** Kiran Zirpe | AWS DevOps Engineer  
**Contact:** kiranzirpe.devops@gmail.com | +91 9503500940  
**Last Updated:** March 2026

---

## What is this repo?

This repository contains production-grade Disaster Recovery (DR) runbooks for common AWS DevOps scenarios. These are real, battle-tested playbooks designed to be executed under pressure — at 3 AM, during an incident, by anyone on the team.

## Runbooks Index

| # | Runbook | Scenario | RTO Target |
|---|---------|----------|------------|
| 1 | [EKS Cluster Failure](./01-eks-cluster-failure.md) | EKS cluster unreachable or nodes down | 30 min |
| 2 | [RDS Database Failover](./02-rds-database-failover.md) | Primary DB down, restore from snapshot | 20 min |
| 3 | [CI/CD Pipeline Broken](./03-cicd-pipeline-failure.md) | Jenkins/GitHub Actions pipeline stuck | 15 min |
| 4 | [AWS Region Failover](./04-aws-region-failover.md) | Entire region outage, switch to DR region | 45 min |
| 5 | [EC2 Instance Recovery](./05-ec2-instance-recovery.md) | Production EC2 instance unresponsive | 15 min |
| 6 | [S3 Data Recovery](./06-s3-data-recovery.md) | Accidental delete / data corruption | 20 min |
| 7 | [Secrets Manager Rotation Failure](./07-secrets-rotation-failure.md) | App can't read secrets, rotation broke | 10 min |

## How to use these runbooks

1. **During an incident** — Open the relevant runbook, follow steps top to bottom, do not skip
2. **For drills** — Run a DR drill every quarter using these runbooks against staging
3. **For onboarding** — New team members must read all runbooks in their first week

## Key Terms

| Term | Meaning |
|------|---------|
| **RTO** | Recovery Time Objective — max time to restore service |
| **RPO** | Recovery Point Objective — max acceptable data loss |
| **DR** | Disaster Recovery |
| **Failover** | Switching traffic from broken system to backup |
| **Rollback** | Reverting to last known good state |
