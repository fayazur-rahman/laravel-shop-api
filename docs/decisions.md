# Decisions

## ADR-001: ECS Fargate for the app, not EC2 instances
Status: accepted (2026-10-22)

Context: the Laravel app runs as several processes from one image: web (Nginx + php-fpm), a queue worker, and one-off release tasks (migrate, seed). The team is one person who should spend time on the app's operation, not on servers.

Decision: run every process as an ECS Fargate task in private subnets, behind an Application Load Balancer.

Alternatives considered:
- EC2 instances with Docker Compose: cheapest (≈ $15–20 a month for the whole stack), but we patch the OS, handle SSH, and replace a dead instance ourselves.
- EKS (Kubernetes): a control plane alone costs more than this whole stack; too much for one app.

Consequences: no servers to patch or SSH into; ECS replaces failed tasks; logs go to CloudWatch without an agent. We give up host access (debugging is logs and one-off tasks) and pay more per vCPU than EC2. Fargate tasks in private subnets need a NAT gateway (≈ $36.50 a month, see cost.md).

## ADR-002: Amazon RDS for MySQL, not MySQL in a container or on EC2
Status: accepted (2026-10-29)

Context: orders are the data we can't lose. The app needs MySQL 8.4, reachable only from the app's tasks.

Decision: one RDS MySQL 8.4 instance (db.t4g.micro, encrypted, private, single-AZ in dev), password managed by RDS in Secrets Manager.

Alternatives considered:
- MySQL in a Fargate task: containers are disposable; we'd build storage, backups and restores ourselves.
- MySQL on an EC2 instance: full control, but backups, patching, disk and failover are ours.

Consequences: daily automated backups and manual snapshots with a tested restore (runbook.md); patching and storage are AWS's job; the password never appears in Terraform or Git. We pay for the instance even when idle ($0.016/h) and can't tune the server beyond parameter groups. Single-AZ means a reboot or AZ failure is an outage; production would turn on Multi-AZ (+$11.68 a month).
