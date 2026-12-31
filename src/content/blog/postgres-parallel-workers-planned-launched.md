---
title: "A PostgreSQL parallel plan can run without its workers"
description: "A plan can look fast in isolation and slow down under load when PostgreSQL cannot launch the workers it expected. Compare planned and launched workers before changing the query."
pubDate: 2027-01-01
tags: ["postgresql", "performance", "databases"]
---

A query is quick when you investigate it, but painfully slow during the traffic peak. The SQL has not changed. One possibility worth checking: PostgreSQL picked a parallel plan expecting workers that were no longer available when the query ran.

In a December [AWS Database Blog post](https://aws.amazon.com/blogs/database/parallel-query-in-amazon-aurora-postgresql-and-amazon-rds-for-postgresql-part-2-challenges-monitoring-and-best-practices/), Baji Shaik describes this failure mode for Aurora PostgreSQL and RDS for PostgreSQL. The planner estimates the cost of a parallel plan assuming a certain number of workers. At execution, those workers come from a shared pool. If the pool is busy, the query can run with fewer workers, or none, without an error.

That makes an isolated reproduction misleading. A plan that expected four workers may look fine on an idle instance and struggle when several reports compete for the same worker slots.

## Read both worker counts

On a safe test environment with representative data and load, inspect the actual plan:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT count(*) FROM orders WHERE created_at >= '2026-12-01';
```

Look for `Gather` or `Gather Merge`, then compare `Workers Planned` with `Workers Launched`. If the plan expected four and launched one, you have a concrete reason to investigate worker availability. A mismatch does not prove worker scarcity is the only cause of slowness; compare execution times, buffers, row estimates and the rest of the plan too.

`EXPLAIN ANALYZE` executes the statement. For a write, that means it can change data. Use a safe environment and suitable safeguards.

PostgreSQL 18 also exposes `parallel_workers_to_launch` and `parallel_workers_launched` in `pg_stat_statements` and `pg_stat_database`, as the AWS post notes. Those counters help identify a recurring gap across executions instead of depending on a single plan captured after an incident.

## The shared budget is easy to miss

Parallel workers consume worker-process slots; they are not ordinary client connections. AWS gives a simple example: with `max_parallel_workers = 8`, four concurrent queries using two workers each can occupy the parallel worker pool. Other parallel plans may then launch fewer workers.

Memory needs attention too. Sorts and hashes can consume memory in multiple processes, and a complex plan may contain multiple memory-consuming operations. Treat `work_mem` as a per-operation budget, not a cap on the entire query or database. A fast report running by itself is not a capacity test for twenty reports running together.

The reverse surprise can happen after scaling an Aurora instance. AWS notes that its default worker-pool setting can grow with instance size. More queries can then obtain their planned workers simultaneously, increasing concurrent CPU and memory demand. Check the effective settings on your own instance rather than assuming every PostgreSQL installation uses the same defaults.

## Test the workload, not one execution

Capture the parameter values and timing that correspond to the slow request, within your privacy and logging rules. The same SQL can choose different plans when selectivity changes; prepared statements can also use a generic plan. Test representative parameter values at realistic concurrency and compare planned versus launched workers alongside latency and resource usage.

For a reporting job that benefits from parallelism, consider a separate role or transaction-local setting. For example, this setting applies only until the transaction ends:

```sql
BEGIN;
SET LOCAL max_parallel_workers_per_gather = 2;
-- Run the reporting query here.
COMMIT;
```

Pick the value by measurement, not by copying the example. AWS recommends a more restrictive default for OLTP workloads and selective parallelism for analytics; a mixed workload deserves its own test before a global change. If Aurora Query Plan Management is in use, inspect approved plans as well: the AWS article warns they can complicate session-level troubleshooting.

A useful incident record includes the actual plan, parameter range, worker counts, concurrent query load and effective settings. That gives the next person something better than a screenshot of a fast query run after the traffic has gone away.
