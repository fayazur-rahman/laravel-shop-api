# Architecture — laravel-shop-api (dev environment on AWS)

Last verified: YYYY-MM-DD against a fresh `terraform apply` — `scripts/verify-architecture.sh` exit 0.

## 1. At a glance

The Laravel API runs as one ECS Fargate task (Nginx + php-fpm) in private subnets of its own VPC.
The only way in is a public Application Load Balancer on HTTP :80; the task reaches ECR and
CloudWatch Logs through a single NAT gateway. Everything is Terraform in `infra/`; ECR lives in
`infra-shared/` and survives teardown. Dev only: destroyed after every working session.

## 2. Runtime view

```mermaid 
flowchart LR
  subgraph vpc["VPC 10.20.0.0/16"]
    subgraph priv["Private subnets (1a, 1b) · route 0.0.0.0/0 → NAT"]
      web["ECS service web<br/>Nginx + php-fpm · desired 1"]
      worker["ECS service worker<br/>queue:work redis · desired 1"]
      rds[("RDS MySQL 8.4<br/>db.t4g.micro · single-AZ · 1-day backups")]
      redis[("ElastiCache Redis<br/>cache.t4g.micro · db 0 sessions + queue · db 1 cache")]
    end
  end
  s3[("S3 uploads bucket")]
  sm["Secrets Manager<br/>APP_KEY · DB password"]
  cw["CloudWatch<br/>logs · 3 alarms · dashboard"]
  sns["SNS alerts → email"]
  web -- "3306 · SG db ← web, worker" --> rds
  worker -- "3306" --> rds
  web -- "6379 · SG cache ← web, worker" --> redis
  worker -- "6379 · reads queues:default" --> redis
  web -- "PutObject via task role (NAT)" --> s3
  sm -. "injected at task start (execution role)" .-> web
  sm -. "injected at task start" .-> worker
  web -. "stdout/stderr" .-> cw
  worker -. "stdout/stderr" .-> cw
  cw -- "alarm state change" --> sns
```mermaid 


- Orders live only in MySQL. Redis holds sessions, the queue and the product cache: a Redis reboot empties all three (tested 2026-11-25).
- Single-AZ RDS: a reboot is a 1–2 minute outage; restore procedure in runbook.md.
- Cost: see cost.md. Decisions: see decisions.md.

Last verified: 2026-11-25 against a fresh apply (drills in runbook.md).