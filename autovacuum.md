# Autovacuum

## Purpose

`postgres: autovacuum launcher`

- Clean up dead tuples
- Gather statistics
- Solves transaction ID wraparound problem (freeze old txids)

---

## Autovacuum Parameters

```ini
autovacuum_work_mem = -1
log_autovacuum_min_duration = 10min
autovacuum = on
autovacuum_max_workers = 3
autovacuum_naptime = 1min
```

### Vacuum Threshold

```ini
autovacuum_vacuum_threshold = 50
autovacuum_vacuum_scale_factor = 0.2
```

**Formula:**
```
threshold = autovacuum_vacuum_threshold + autovacuum_vacuum_scale_factor * no.of records
```

**Example:** For 1000 records:
```
threshold = 50 + 0.2*1000 = 50+200 = 250
```

### Analyze Threshold

```ini
autovacuum_analyze_threshold = 50
autovacuum_analyze_scale_factor = 0.1
```

**Formula:**
```
threshold = 50 + 0.1*1000 = 50+100 = 150
```

### Insert Threshold

```ini
autovacuum_vacuum_insert_threshold = 1000
autovacuum_vacuum_insert_scale_factor = 0.2
```

**Formula:**
```
threshold = 1000 + 0.2*1000 = 1000+200 = 1200
```

### Freeze Settings

```ini
autovacuum_freeze_max_age = 200000000  # 10% of 2 Billion
```

---

## Transaction ID Wraparound

### What is it?

- A situation where your transaction ID percentage reaches 100% (2 billion)
- PostgreSQL has inbuilt mechanism to prevent it from reaching 100% (vacuum freeze)
- Freezing begins at 10%

### Reasons Why PostgreSQL Ignores 10% Limit

- **Your freezing rate is slower than transaction rate**
- **Your long running query** (99.99% of cases)
- Your long running query in replica
- Invalid replication slots
- Prepared transactions

---

## Query to Monitor Transaction ID Usage

```sql
WITH max_age AS (
    SELECT 2000000000 as max_old_xid
        , setting AS autovacuum_freeze_max_age
        FROM pg_catalog.pg_settings
        WHERE name = 'autovacuum_freeze_max_age' )
, per_database_stats AS (
    SELECT datname
        , m.max_old_xid::int
        , m.autovacuum_freeze_max_age::int
        , age(d.datfrozenxid) AS oldest_current_xid
    FROM pg_catalog.pg_database d
    JOIN max_age m ON (true)
    WHERE d.datallowconn )
SELECT max(oldest_current_xid) AS oldest_current_xid
    , max(ROUND(100*(oldest_current_xid/max_old_xid::float))) AS percent_towards_wraparound
    , max(ROUND(100*(oldest_current_xid/autovacuum_freeze_max_age::float))) AS percent_towards_emergency_autovac
FROM per_database_stats;
```

**Example Output:**
```
 oldest_current_xid | percent_towards_wraparound | percent_towards_emergency_autovac
--------------------+----------------------------+-----------------------------------
          122123167 |                         09 |                                99
```

---

## Cost-Based Vacuum Delay

```ini
autovacuum_vacuum_cost_delay = 2ms
autovacuum_vacuum_cost_limit = 200  # use vacuum_cost_limit
```

---

## Best Practices

1. **Run manual vacuum every day** (during non-business hours)

2. **Still don't stop autovacuum**

3. **You can adjust/disable vacuum parameters on any table:**
   ```sql
   ALTER TABLE emp SET ( autovacuum_enabled = false );
   ```

4. **Make delayed/aggressive vacuum on a table by adjusting table level settings:**
   ```sql
   ALTER TABLE emp SET ( autovacuum_vacuum_threshold = 100000 );
   ```

5. **Run vacuum full during maintenance periods**

6. **Keep an eye on TxID utilization** (should not be greater than 50)

---

## Vacuum Commands

```sql
postgres=# vacuum emp;
VACUUM

postgres=# vacuum (freeze) emp;
VACUUM

postgres=# analyze emp;
ANALYZE

postgres=# vacuum (analyze) emp;
VACUUM

postgres=# vacuum (analyze, freeze) emp;
VACUUM

postgres=# vacuum full emp;
VACUUM

postgres=# analyze;
ANALYZE

postgres=# vacuum;
VACUUM

postgres=# vacuum full;
VACUUM
```

---

## Example: Production Critical Maintenance Script

```sql
-- my_production_critial_maintenance.sql
vacuum full e;
vacuum full pgbench_accounts;
vacuum full e;
vacuum full e;
```
