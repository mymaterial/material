# Switchover, Failover, and PgPool

## Switchover Drill

### Pre-requisites

```ini
# postgresql.conf (mandatory parameter)
wal_log_hints = on
```

---

### Switchover Steps

#### Preparation

1. **STOP APPLICATION** (ensure no application is connected, no active transactions in place)
2. **STOP ALL YOUR CRON JOBS**
3. **CHECKPOINT**
4. **DO A SYNC CHECK** (ensure standby is in sync with primary)

---

#### Step 1: Promote Standby (lab02)

```bash
/usr/pgsql-17/bin/pg_ctl promote -D /u01/pgsql/17
```

---

#### Step 2: Rewind Primary (lab01)

```bash
# Stop old primary
/usr/pgsql-17/bin/pg_ctl stop -D /u01/pgsql/17

# Run pg_rewind
/usr/pgsql-17/bin/pg_rewind \
  --target-pgdata=/u01/pgsql/17 \
  --source-server="port=5432 host=192.168.169.141"
```

---

#### Step 3: Set Up Replication (Old Primary, lab01)

1. **Edit `primary_conninfo` and `restore_command`** in `postgresql.conf` or `postgresql.auto.conf`
2. **Create standby signal:**
   ```bash
   touch /u01/pgsql/17/standby.signal
   ```

3. **Start the new standby:**
   ```bash
   /usr/pgsql-17/bin/pg_ctl start -D /u01/pgsql/17
   ```

---

## PgPool-II Configuration

### Prerequisites

Ensure PostgreSQL software is installed on all nodes.

---

### Install PgPool-II

```bash
dnf install pgpool-II
```

---

### Configure PgPool-II

#### Copy Sample Configuration

```bash
cp /etc/pgpool-II/pgpool.conf.sample /etc/pgpool-II/pgpool.conf
```

---

#### Edit Configuration File

```bash
vi /etc/pgpool-II/pgpool.conf
```

##### Basic Settings

```ini
listen_addresses = '*'
pcp_socket_dir = '/var/run/postgresql'
unix_socket_directories = '/var/run/postgresql'
allow_clear_text_frontend_auth = on
pool_passwd = ''
```

---

##### Backend Connection Settings

**Backend 0 (Primary):**
```ini
backend_hostname0 = '192.168.110.171'
backend_port0 = 5432
backend_weight0 = 1
backend_data_directory0 = '/u01/pgsql/16'
backend_flag0 = 'ALLOW_TO_FAILOVER'
backend_application_name0 = 'server0'
```

**Backend 1 (Standby):**
```ini
backend_hostname1 = '192.168.110.172'
backend_port1 = 5432
backend_weight1 = 1
backend_data_directory1 = '/u01/pgsql/16'
backend_flag1 = 'ALLOW_TO_FAILOVER'
backend_application_name1 = 'server1'
```

---

##### Streaming Replication Check Settings

```ini
sr_check_user = 'postgres'
sr_check_password = 'postgres'
sr_check_database = 'jaffa_database_to_check_replication'
```

---

##### Health Check Settings

```ini
health_check_period = 1  # Check every 1 second

health_check_user = 'postgres'
health_check_password = 'postgres'
health_check_database = 'jaffa_database_to_check_replication'
```

---

### Create Password File

```bash
touch /etc/pgpool-II/pool_passwd
```

**Note:** This file should contain username:password pairs for authentication.

---

### Start PgPool-II

```bash
systemctl start pgpool-II
```

---

### Verify PgPool Setup

```bash
export PGPASSWORD=postgres
psql -U postgres -p 9999 postgres -c "show pool_nodes"
```

**Expected Output:**
```
 node_id |    hostname     | port | status | lb_weight |  role   | select_cnt | load_balance_node | replication_delay | replication_state | replication_sync_state | last_status_change
---------+-----------------+------+--------+-----------+---------+------------+-------------------+-------------------+-------------------+------------------------+---------------------
 0       | 192.168.110.171 | 5432 | up     | 0.500000  | primary | 0          | false             | 0                 |                   |                        | 2024-xx-xx xx:xx:xx
 1       | 192.168.110.172 | 5432 | up     | 0.500000  | standby | 0          | true              | 0                 | streaming         | async                  | 2024-xx-xx xx:xx:xx
(2 rows)
```

---

## Key Concepts

### Switchover vs Failover

| Aspect | Switchover | Failover |
|--------|------------|----------|
| **Type** | Planned | Unplanned |
| **Preparation** | Stop applications, sync data | Automatic |
| **Downtime** | Minimal, controlled | Depends on detection time |
| **Data Loss Risk** | None (if done correctly) | Possible (if async replication) |

---

### wal_log_hints

**Purpose:** Required for pg_rewind to work

```ini
# postgresql.conf
wal_log_hints = on
```

**What it does:**
- Logs additional information in WAL
- Enables pg_rewind to synchronize a former primary with a new primary
- Small performance overhead

---

### pg_rewind

**Purpose:** Synchronize a PostgreSQL cluster with another copy of the same cluster after the two have diverged.

**Requirements:**
1. `wal_log_hints = on` OR data checksums enabled
2. Access to WAL files from the point of divergence
3. Connection to the source server

**Use Cases:**
- After failed primary is brought back as standby
- Switchover scenarios
- Timeline divergence recovery

---

## PgPool-II Key Features

### 1. Connection Pooling
- Maintains pool of connections to PostgreSQL servers
- Reduces connection overhead
- Improves performance for applications with many short connections

### 2. Load Balancing
- Distributes SELECT queries across multiple servers
- Configured via `backend_weight` parameter

### 3. High Availability
- Automatic failover when primary fails
- Health check mechanism detects node failures
- Promotes standby to primary automatically

### 4. Replication Check
- Monitors streaming replication status
- Ensures standby servers are in sync
- Delays queries to lagging standbys

---

## Troubleshooting

### pg_rewind Fails

**Error:** `could not open file`

**Solution:** Copy missing WAL files from archive location

```bash
cp /u01/archivelogs/<wal_file> /u01/pgsql/17/pg_wal/
```

---

### PgPool Can't Connect to Backend

**Check:**
1. PostgreSQL is running on backend servers
2. `pg_hba.conf` allows connection from PgPool server
3. Network connectivity between PgPool and backends
4. Credentials in `pool_passwd` are correct

---

### Health Check Failing

**Check:**
1. Health check database exists
2. Health check user has connection privileges
3. `pg_hba.conf` allows health check connections
4. Network is stable

---

## Best Practices

✅ **Always use synchronous replication** for zero data loss
✅ **Test switchover procedure** regularly
✅ **Monitor replication lag** continuously
✅ **Document switchover steps** clearly
✅ **Automate monitoring** of cluster health
✅ **Keep PgPool configuration** backed up
✅ **Test failover scenarios** in non-production

---

## Quick Reference

### Switchover Checklist
- [ ] wal_log_hints = on
- [ ] Stop applications
- [ ] Stop cron jobs
- [ ] Run checkpoint
- [ ] Verify sync status
- [ ] Promote standby
- [ ] Rewind old primary
- [ ] Configure replication
- [ ] Start new standby
- [ ] Resume applications

### PgPool Connection
```bash
# Default PgPool port: 9999
psql -h pgpool_server -p 9999 -U postgres database_name
```

### Useful Commands
```sql
-- Check pool nodes
SHOW pool_nodes;

-- Check pool processes
SHOW pool_processes;

-- Check pool cache
SHOW pool_cache;
```
