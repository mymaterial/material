# Backup and Recovery - All Tasks

## Lab Environment

```
192.168.44.128
192.168.44.129
192.168.44.130
```

---

## Hot Backup (Online Backup)

### Step 1: Put Database in Backup Mode

```sql
postgres=# select pg_backup_start('label');
 pg_backup_start
-----------------
 0/89000028
(1 row)
```

### Step 2: Take Backup of Data Files

Use any of these methods:
```bash
cp -r /u01/pgsql/18 /backup/
scp -r /u01/pgsql/18 remote:/backup/
rsync -avz /u01/pgsql/18 /backup/
tar -czf backup.tar.gz /u01/pgsql/18
```

### Step 3: Stop Backup Mode

```sql
postgres=# select pg_backup_stop();
NOTICE:  all required WAL segments have been archived
                               pg_backup_stop
-----------------------------------------------------------------------------
 (0/89000158,"START WAL LOCATION: 0/89000028 (file 000000010000000000000089)+
 CHECKPOINT LOCATION: 0/89000080                                            +
 BACKUP METHOD: streamed                                                    +
 BACKUP FROM: primary                                                       +
 START TIME: 2026-01-27 07:52:18 IST                                        +
 LABEL: label                                                               +
 START TIMELINE: 1                                                          +
 ","")
(1 row)
```

---

## Task 1: Take Backup from Remote Machine

```bash
/usr/pgsql-18/bin/pg_basebackup -D /u01/pgsql/18 --checkpoint=fast -P -h 192.168.44.128
```

### WAL Sequence Example

```
000000010000000000000029 -> initiated
00000001000000000000002A
00000001000000000000002B
00000001000000000000002C
00000001000000000000002D
00000001000000000000002E
00000001000000000000002F
000000010000000000000030
00000001000000000000002A.00000028.backup
000000010000000000000031
000000010000000000000032
000000010000000000000033
000000010000000000000034
```

### Recovery Log Example

```
LOG:  redo starts at 0/2A000028
LOG:  completed backup recovery with redo LSN 0/2A000028 and end LSN 0/31B44AF0
LOG:  consistent recovery state reached at 0/31B44AF0
LOG:  redo done at 0/31B44AF0 system usage: CPU: user: 0.09 s, system: 0.42 s, elapsed: 0.55 s
LOG:  checkpoint starting: end-of-recovery immediate wait
```

---

## Task 2: Backup + Apply Archive Logs After Backup

**Goal:** Recover till the latest WAL available in archive location and start in new timeline

### Configuration

```bash
touch recovery.signal
```

**postgresql.conf or postgresql.auto.conf:**
```ini
restore_command = 'scp 192.168.44.128:/u01/archivelogs/%f %p'
```

---

## Task 3: Backup + Apply Archive Logs Until Specific Point (Point-in-Time Recovery)

**Goal:** Recover till specific LSN, wait for confirmation, then continue

### Configuration

```bash
touch recovery.signal
```

**postgresql.conf or postgresql.auto.conf:**
```ini
restore_command = 'scp 192.168.44.128:/u01/archivelogs/%f %p'
recovery_target_lsn = '0/47E3BA30'
```

### Process

1. It will recover till LSN `0/47E3BA30`
2. Wait for your confirmation
3. Execute `select pg_wal_replay_resume();` to confirm and continue
4. Select new timeline and start

---

## Recovery Target Options

```ini
#recovery_target_name = ''      # the named restore point to which recovery will proceed
                                # (change requires restart)
#recovery_target_time = '2026-01-23 08:43:30'      # the time stamp up to which recovery will proceed
                                # (change requires restart)
#recovery_target_xid = '470'       # the transaction ID up to which recovery will proceed
                                # (change requires restart)
recovery_target_lsn = '0/47E3BA30'       # the WAL LSN up to which recovery will proceed
```

---

## Task 4: Physical Standby (Log Shipping)

**Goal:** Apply archive logs, don't start database, wait for next archive to generate

### Configuration

```bash
touch standby.signal
```

**postgresql.conf or postgresql.auto.conf:**
```ini
restore_command = 'scp 192.168.44.128:/u01/archivelogs/%f %p'
```

---

## Task 5: Streaming Replication (Asynchronous)

**Goal:** Apply archive logs + read WALs directly from primary (don't wait for archive)

### Configuration

```bash
touch standby.signal
```

**postgresql.conf or postgresql.auto.conf:**
```ini
restore_command = 'scp 192.168.44.128:/u01/archivelogs/%f %p'
primary_conninfo = 'user=postgres password=postgres host=192.168.44.128'
```

---

## Task 6: Convert to Synchronous Streaming Replication

### Standby Configuration

**postgresql.conf or postgresql.auto.conf:**
```ini
primary_conninfo = 'user=postgres password=postgres host=192.168.44.128 application_name=random'
```

### Primary Configuration

**postgresql.conf or postgresql.auto.conf:**
```ini
synchronous_standby_names='*'
```

---

## One Primary - Two Standbys

### Primary (10.1 / lab01)

No special configuration needed initially.

### Standby 1 (10.2 / lab02)

```bash
# Take backup
pg_basebackup -D /u01/pgsql/18 -h 192.168.44.128

# Configure
touch standby.signal
```

**postgresql.conf or postgresql.auto.conf:**
```ini
primary_conninfo = 'user=postgres password=postgres host=192.168.44.128'
```

### Standby 2 (10.3 / lab03)

```bash
# Take backup
pg_basebackup -D /u01/pgsql/18 -h 192.168.44.128

# Configure
touch standby.signal
```

**postgresql.conf or postgresql.auto.conf:**
```ini
primary_conninfo = 'user=postgres password=postgres host=192.168.44.128'
```

---

## One Primary - Two Standbys (Cascading Replication)

### Primary (10.1 / lab01)

**postgresql.conf:**
```ini
synchronous_standby_names='*'
```

### Standby 1 (10.2 / lab02)

```bash
pg_basebackup -D /u01/pgsql/18 -h 192.168.44.128
touch standby.signal
```

**postgresql.conf or postgresql.auto.conf:**
```ini
primary_conninfo = 'user=postgres password=postgres host=192.168.44.128'
```

### Standby 2 (10.3 / lab03) - Cascading from Standby 1

```bash
# Take backup from standby 1, not primary
pg_basebackup -D /u01/pgsql/18 -h 192.168.44.129
touch standby.signal
```

**postgresql.conf or postgresql.auto.conf:**
```ini
primary_conninfo = 'user=postgres password=postgres host=192.168.44.129'
```

---

## Additional Tasks (PostgreSQL 17 Examples)

### Task 1: Take Backup and Start

```bash
/usr/pgsql-17/bin/pg_basebackup -D /u01/pgsql/17 --checkpoint=fast -P -h 192.168.169.128
/usr/pgsql-17/bin/pg_ctl start -D /u01/pgsql/17
```

---

### Task 2: Backup + Apply Archive Logs

```bash
touch recovery.signal
```

**postgresql.conf or postgresql.auto.conf:**
```ini
restore_command = 'scp 192.168.169.128:/u01/archivelogs/%f %p'
```

---

### Task 3: Backup + Apply Archive Logs Till Specific Point

```bash
touch recovery.signal
```

**postgresql.conf or postgresql.auto.conf:**
```ini
restore_command = 'scp 192.168.169.128:/u01/archivelogs/%f %p'
recovery_target_lsn = '0/407A1C30'
```

---

### Task 4: Backup + Apply Archive Logs and Wait

```bash
touch standby.signal
```

**postgresql.conf or postgresql.auto.conf:**
```ini
restore_command = 'scp 192.168.169.128:/u01/archivelogs/%f %p'
```

---

### Task 5: Asynchronous Standby Setup

```bash
touch standby.signal
```

**postgresql.conf or postgresql.auto.conf:**
```ini
restore_command = 'scp 192.168.169.128:/u01/archivelogs/%f %p'
primary_conninfo = 'user=postgres password=postgres host=192.168.169.128'
```

---

### Task 6: Using -R Flag (Automatic Standby Setup)

```bash
/usr/pgsql-17/bin/pg_basebackup -D /u01/pgsql/17 --checkpoint=fast -P -h 192.168.169.128 -R
```

The `-R` flag automatically creates `standby.signal` and configures `primary_conninfo`.

---

## Monitoring Replication

### Sync Status Command

```sql
select pid,client_addr,sent_lsn,replay_lsn,
       pg_size_pretty(pg_wal_lsn_diff(sent_lsn,replay_lsn)) as "lag in mb"
from pg_stat_replication;
```

### Example Output

```
  pid  |   client_addr   |  sent_lsn  | replay_lsn | lag in mb
-------+-----------------+------------+------------+-----------
 11897 | 192.168.169.129 | 0/8F7D6000 | 0/8E02AD10 | 24 MB
(1 row)

         Friday 10 October 2025 08:19:19 AM (every 2s)

  pid  |   client_addr   |  sent_lsn  | replay_lsn | lag in mb
-------+-----------------+------------+------------+-----------
 11897 | 192.168.169.129 | 0/8F8F0AB0 | 0/8F8F0AB0 | 0 bytes
(1 row)
```

---

## WAL Segment Missing Error

```
2026-01-28 07:55:12.871 IST [2676] LOG:  waiting for WAL to become available at 0/C5000018
2026-01-28 07:55:17.864 IST [2694] LOG:  started streaming WAL from primary at 0/C5000000 on timeline 1
2026-01-28 07:55:17.865 IST [2694] FATAL:  could not receive data from WAL stream: ERROR:  requested WAL segment 0000000100000000000000C5 has already been removed
```

**Solution:** Use replication slots to prevent WAL removal.

---

## Task 7: Replication Slot Based Replication

### Method 1: Using pg_basebackup with Slot Creation

```bash
/usr/pgsql-17/bin/pg_basebackup -D /u01/pgsql/17 --checkpoint=fast -P -h 192.168.169.128 -R -C -S my_slot_02
```

**Flags:**
- `-R` = Create standby configuration
- `-C` = Create replication slot
- `-S` = Slot name

### Method 2: Manual Slot Creation

**On primary:**
```sql
select pg_create_physical_replication_slot('slot_name_01');
```

**On standby (postgresql.conf or postgresql.auto.conf):**
```ini
primary_conninfo = 'user=postgres password=postgres host=192.168.169.128 primary_slot_name=slot_name_01'
```

---

## Hot Standby Conflicts

**Documentation:** https://www.postgresql.org/docs/current/hot-standby.html#HOT-STANDBY-CONFLICT

### Related Parameters

```ini
hot_standby_feedback
max_standby_streaming_delay
```

---

## Switchover Drill

### Pre-requisites

**postgresql.conf (mandatory parameter):**
```ini
wal_log_hints = on
```

### Preparation

- **STOP APPLICATION** (ensure no application is connected, no active transactions in place)
- **STOP ALL YOUR CRON JOBS**
- **CHECKPOINT**
- **DO A SYNC CHECK** (ensure standby is in sync with primary)

---

### Step 1: Promote Standby (lab02)

```bash
/usr/pgsql-17/bin/pg_ctl promote -D /u01/pgsql/17
```

---

### Step 2: Rewind Primary (lab01)

```bash
/usr/pgsql-17/bin/pg_ctl stop -D /u01/pgsql/17
/usr/pgsql-17/bin/pg_rewind --target-pgdata=/u01/pgsql/17 --source-server="port=5432 host=192.168.169.129"
```

---

### Step 3: Set Up Replication (Old Primary, lab01)

1. Edit `primary_conninfo` and `restore_command` in `postgresql.conf` or `postgresql.auto.conf`
2. Create standby signal:
   ```bash
   touch /u01/pgsql/17/standby.signal
   ```
3. Start the new standby:
   ```bash
   /usr/pgsql-17/bin/pg_ctl start -D /u01/pgsql/17
   ```

---

## PgPool-II Setup

### Pre-requisites

Ensure PostgreSQL software is installed.

### Installation

```bash
dnf install https://download.postgresql.org/pub/repos/yum/16/redhat/rhel-8-x86_64/pgpool-II-pg15-extensions-4.4.2-1.rhel8.x86_64.rpm
```

### Configuration

```bash
cp /etc/pgpool-II/pgpool.conf.sample /etc/pgpool-II/pgpool.conf
```

**Edit `/etc/pgpool-II/pgpool.conf`:**

```ini
listen_addresses = '*'
pcp_socket_dir = '/var/run/postgresql'
unix_socket_directories = '/var/run/postgresql'
allow_clear_text_frontend_auth = on
pool_passwd = ''

# Backend Connection Settings

backend_hostname0 = '192.168.110.171'
backend_port0 = 5432
backend_weight0 = 1
backend_data_directory0 = '/u01/pgsql/16'
backend_flag0 = 'ALLOW_TO_FAILOVER'
backend_application_name0 = 'server0'

backend_hostname1 = '192.168.110.172'
backend_port1 = 5432
backend_weight1 = 1
backend_data_directory1 = '/u01/pgsql/16'
backend_flag1 = 'ALLOW_TO_FAILOVER'
backend_application_name1 = 'server1'

sr_check_user = 'postgres'
sr_check_password = 'postgres'
sr_check_database = 'postgres'

health_check_period = 1

health_check_user = 'postgres'
health_check_password = 'postgres'
health_check_database = 'postgres'
```

### Create Password File

```bash
touch /etc/pgpool-II/pool_passwd
```

### Start PgPool

```bash
systemctl start pgpool-II
```

### Verify Setup

```bash
[postgres@v3 ~]$ export PGPASSWORD=postgres
[postgres@v3 ~]$ psql -U postgres -p 9999 postgres -c "show pool_nodes"
```

---

## High Availability Comparison

```
pgpool = connection caching + load balancing + (high availability***)
pgbouncer = connection caching
patroni = load balancing + high availability + (pgbouncer)
```

---

## WAL File Example with Recovery Target

```
000000010000000000000097.00000028.backup
000000010000000000000098
000000010000000000000099
00000001000000000000009A
00000001000000000000009B
00000001000000000000009C
00000001000000000000009D
00000001000000000000009E (recovery_target_lsn = '0/9E7AD4B8')
00000001000000000000009F
0000000100000000000000A0
0000000100000000000000A1
0000000100000000000000A2
0000000100000000000000A3
0000000100000000000000A4
0000000100000000000000A5
0000000100000000000000A6
```

---

## Recovery Target Examples

### Example 1: Recovery Complete

```
LOG:  restored log file "00000001000000000000004B" from archive
LOG:  restored log file "00000001000000000000004C" from archive
LOG:  restored log file "00000001000000000000004D" from archive
LOG:  redo in progress, elapsed time: 10.90 s, current LSN: 0/4CFEBE38
LOG:  restored log file "00000001000000000000004E" from archive
LOG:  restored log file "00000001000000000000004F" from archive
LOG:  restored log file "000000010000000000000050" from archive
LOG:  recovery stopping after WAL location (LSN) "0/50382BA8"
LOG:  pausing at the end of recovery
HINT:  Execute pg_wal_replay_resume() to promote.
```

### Example 2: Recovery Stop Point Too Early

```
LOG:  restored log file "00000001000000000000004D" from archive
LOG:  recovery stopping after WAL location (LSN) "0/4D831358"
FATAL:  requested recovery stop point is before consistent recovery point
LOG:  startup process (PID 2042) exited with exit code 1
LOG:  terminating any other active server processes
LOG:  shutting down due to startup process failure
LOG:  database system is shut down
```

---

## Point-in-Time Recovery Example

### Data Before Recovery

```sql
postgres=# select * from test;
 id | sal |             tm
----+-----+----------------------------
  1 | 100 | 2025-10-10 07:44:31.592875
  2 | 200 | 2025-10-10 07:45:40.562474
  3 | 300 | 2025-10-10 07:46:15.766428
(3 rows)

postgres=# select now();
              now
----------------------------------
 2025-10-10 07:46:35.153845+05:30
(1 row)
```

### Accidental Delete

```sql
postgres=# delete from test where id=3;
DELETE 1
```

**Goal:** Recover to point before delete occurred using `recovery_target_time = '2025-10-10 07:46:35'`

---

## See Also

- [pg-upgrade.md](pg-upgrade.md) - PostgreSQL upgrade procedures
- [switchover-failover-pgpool.md](switchover-failover-pgpool.md) - Switchover and PgPool configuration
- [pgbouncer.md](pgbouncer.md) - Connection pooling
- [patroni.md](patroni.md) - High availability with Patroni
- PostgreSQL Official Documentation on Backup and Recovery
