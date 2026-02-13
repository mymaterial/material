# pgbench - PostgreSQL Benchmarking Tool

## Overview

`pgbench` is a benchmarking tool that comes with PostgreSQL for performance testing.

---

## Initialize pgbench Tables

### Default Initialization

```bash
/usr/pgsql-17/bin/pgbench -i postgres
```

Creates dummy tables with default size.

---

### Initialize with Scale Factor

```bash
/usr/pgsql-17/bin/pgbench -i -s 10 postgres
```

Creates dummy tables of **10x default size**.

**Scale factor:**
- `-s 1` = ~16 MB (default)
- `-s 10` = ~160 MB
- `-s 100` = ~1.6 GB

---

## Running Benchmarks

### Client-Based Benchmarking (Transactions)

```bash
/usr/pgsql-17/bin/pgbench -c 20 -t 100 postgres
```

**Parameters:**
- `-c 20` = 20 concurrent clients
- `-t 100` = 100 transactions per client
- **Total transactions:** 20 × 100 = 2,000

---

### Time-Based Benchmarking

```bash
/usr/pgsql-17/bin/pgbench -c 30 -T 100 postgres
```

**Parameters:**
- `-c 30` = 30 concurrent clients
- `-T 100` = Run for 100 seconds
- **Total transactions:** As many as can complete in 100 seconds

---

### Benchmark with Progress Reporting

```bash
/usr/pgsql-17/bin/pgbench -c 30 -T 100 -P 3 postgres
```

**Parameters:**
- `-P 3` = Show progress every 3 seconds

**Example Output:**
```
progress: 3.0 s, 1234.5 tps, lat 24.321 ms stddev 12.345
progress: 6.0 s, 1250.2 tps, lat 23.987 ms stddev 11.876
...
```

---

## Custom SQL Benchmarking

### Running Custom SQL File

```bash
pgbench -c 30 -t 1000 -f select.sql
```

**Parameters:**
- `-f select.sql` = Use custom SQL file instead of default workload

### Example select.sql

```sql
-- select.sql
\set id random(1, 100000)
SELECT * FROM pgbench_accounts WHERE aid = :id;
```

---

## pgbench Options Summary

| Option | Description | Example |
|--------|-------------|---------|
| `-i` | Initialize (create tables) | `pgbench -i postgres` |
| `-s N` | Scale factor (size multiplier) | `pgbench -i -s 10 postgres` |
| `-c N` | Number of clients (concurrent connections) | `pgbench -c 20 postgres` |
| `-t N` | Number of transactions per client | `pgbench -c 20 -t 100 postgres` |
| `-T N` | Run for N seconds | `pgbench -c 30 -T 60 postgres` |
| `-P N` | Show progress every N seconds | `pgbench -T 100 -P 5 postgres` |
| `-f FILE` | Use custom SQL file | `pgbench -f test.sql postgres` |
| `-j N` | Number of threads | `pgbench -c 40 -j 4 postgres` |
| `-r` | Report per-statement latencies | `pgbench -r postgres` |
| `-n` | No vacuum (skip vacuuming tables) | `pgbench -n postgres` |

---

## Understanding Results

### Example Output

```
starting vacuum...end.
transaction type: <builtin: TPC-B (sort of)>
scaling factor: 1
query mode: simple
number of clients: 30
number of threads: 1
duration: 100 s
number of transactions actually processed: 123456
latency average = 24.321 ms
latency stddev = 12.345 ms
tps = 1234.560000 (including connections establishing)
tps = 1235.123456 (excluding connections establishing)
```

**Key Metrics:**
- **TPS (Transactions Per Second):** Higher is better
- **Latency Average:** Lower is better
- **Latency Stddev:** Lower is better (more consistent performance)

---

## Common Use Cases

### 1. Quick Performance Test

```bash
pgbench -i -s 10 testdb
pgbench -c 10 -t 1000 testdb
```

---

### 2. Sustained Load Test

```bash
pgbench -c 50 -T 300 -P 10 testdb
```

Run 50 concurrent clients for 5 minutes, report every 10 seconds.

---

### 3. Compare Configuration Changes

```bash
# Before tuning
pgbench -c 20 -t 1000 postgres > results_before.txt

# Apply postgresql.conf changes and restart

# After tuning
pgbench -c 20 -t 1000 postgres > results_after.txt

# Compare TPS
```

---

### 4. Test Custom Queries

```bash
# Create custom workload
cat > readonly.sql << EOF
\set id random(1, 100000)
SELECT * FROM pgbench_accounts WHERE aid = :id;
EOF

# Run benchmark
pgbench -c 30 -T 60 -f readonly.sql postgres
```

---

## Best Practices

✅ **Initialize once** per database
✅ **Run multiple times** and average results
✅ **Warm up** the database before benchmarking (run once, discard results)
✅ **Monitor system resources** (CPU, memory, I/O) during benchmark
✅ **Use realistic scale factors** for your use case
✅ **Test different client counts** to find optimal concurrency
✅ **Avoid benchmarking in production** (it generates heavy load)

---

## Cleaning Up

```sql
-- Drop pgbench tables
DROP TABLE pgbench_accounts;
DROP TABLE pgbench_branches;
DROP TABLE pgbench_tellers;
DROP TABLE pgbench_history;
```

Or simply drop the test database:
```bash
dropdb testdb
```
