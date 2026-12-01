# Runbooks

All commands run from `infra/` with the right workspace selected (dev = `default`).
Set first: `CLUSTER=$(terraform output -raw ecs_cluster_name)` · `ALB=$(terraform output -raw alb_dns_name)` · `DB=$(terraform output -raw db_instance_identifier)`

## RDS unavailable
Symptoms: `/health` 503 naming `database`; `/up` still 200; 5xx alarm; orders fail.
Checks:
- `aws rds describe-db-instances --db-instance-identifier "$DB" --query 'DBInstances[0].DBInstanceStatus'` (rebooting, modifying, storage-full?)
- Dashboard: RDS CPU and connections (out of connections looks the same to users).
- Recent changes: a parameter group change, a password rotation (`Access denied` in the web logs = password, not RDS).
Recovery:
- rebooting / modifying: wait (`aws rds wait db-instance-available`), then confirm `/health` 200.
- Password rotated: `aws ecs update-service --cluster "$CLUSTER" --service web --force-new-deployment` (and worker); tasks read the secret only at start.
- Instance lost or data wrong: see "Restore the database from a snapshot".
Escalation: possible data loss → stop writes (scale web and worker to 0) and ask before restoring.
Prevention: Multi-AZ in production; alarm on connections (exists); never change static parameters without a planned reboot.

## Redis unavailable or rebooted
Symptoms: `/health` 503 naming `redis`; `/api/products` 500; carts empty afterwards; queued confirmation emails missing.
Checks:
- `aws elasticache describe-cache-clusters --query 'CacheClusters[].[CacheClusterId, CacheClusterStatus]' --output text`
- Security groups: cache SG must admit web and worker SGs on 6379 (`terraform plan` shows drift).
Recovery:
- rebooting: wait (`aws elasticache wait cache-cluster-available --cache-cluster-id <id>`). Cache refills itself.
- SG drift: `terraform apply`.
- Lost queued jobs can't be recovered from Redis: find orders with no confirmation (`confirmation_sent_at` is null) and dispatch them again.
Escalation: none for dev; in production, tell support that customers were logged out and carts emptied.
Prevention: a Redis replica with automatic failover; sessions in the database if losing them matters.

## Deploy failed (new tasks don't become healthy)
Symptoms: `aws ecs wait services-stable` times out; the old tasks keep serving (users may see nothing); ALB 503s if no old task is left.
Checks:
- `aws ecs describe-services --cluster "$CLUSTER" --services web --query 'services[0].deployments[].[status, rolloutState, runningCount, failedTasks]' --output table`
- Why tasks stopped: `aws ecs list-tasks --cluster "$CLUSTER" --desired-status STOPPED` → `aws ecs describe-tasks … --query 'tasks[].stoppedReason'` (CannotPullContainerError = tag not in ECR; ResourceInitializationError = secrets or network).
- App errors: `aws logs tail "$(terraform output -raw web_log_group)" --since 15m`.
Recovery: roll back to the last good image: revert the commit that changed `image_tag` (`git revert <sha>`), pull request, apply. Never fix forward under pressure.
Escalation: a failed migration in the release step → don't roll back the code before checking the schema.
Prevention: CI builds and pushes the image before the tag reaches `dev.tfvars`; immutable tags; plan reviewed in the pull request.

## Restore the database from a snapshot
When: data deleted or corrupted (not for an outage).
Steps (tested 2026-11-25):
1. Snapshot now, so the current state is kept too: `aws rds create-db-snapshot --db-instance-identifier "$DB" --db-snapshot-identifier "$DB-before-restore"`.
2. Pick the snapshot from before the mistake: `aws rds describe-db-snapshots --db-instance-identifier "$DB" --query 'DBSnapshots[].[DBSnapshotIdentifier, SnapshotCreateTime]' --output text` (automated ones included).
3. Restore into a NEW instance in the same subnet group and security group: `aws rds restore-db-instance-from-db-snapshot --db-instance-identifier "$DB-restore" --db-snapshot-identifier <snapshot> --db-instance-class db.t4g.micro --db-subnet-group-name <from the original> --vpc-security-group-ids <from the original> --no-publicly-accessible` → `aws rds wait db-instance-available` (10–15 min).
4. Check the data: one-off task with `DB_HOST` overridden to the restored address, running tinker (count the affected table).
5. Recover: copy the lost rows back into the live database, or point the app at the restored instance (DB_HOST + redeploy) and bring it under Terraform.
6. Clean up the restored instance and snapshots you don't keep: `teardown.sh` lists leftovers.
Note: the restored instance keeps the snapshot's password; RDS doesn't manage its secret.

## Terraform state lock stuck
Symptoms: `Error acquiring the state lock` on every plan/apply; `terraform.tfstate.tflock` stays in the state bucket.
Checks: in the error's Lock Info, Who and Created; ask whoever it names; `pgrep -af terraform` on that machine; is a CI run in progress?
Recovery: only when nobody is running: `terraform force-unlock <ID>`, then `terraform plan` to see where the dead run left things.
Escalation: if anyone might be running, wait. Two applies at once can corrupt the state (S3 versioning keeps older versions to roll back to).
Prevention: don't kill Terraform mid-run; CI uses the same lock.
