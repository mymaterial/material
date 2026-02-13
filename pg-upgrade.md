# PostgreSQL Upgrade Guide

## Upgrade Planning

**Example Timeline:**
- **8:00 AM** → Take backup
- **10:00 AM** → Upgrade planned
- **10:05 AM** → Link method upgrade finished successfully
- **10:01 AM** → Upgrade failed... need to restore 8:00 AM backup

**Key Point:** Always take backup before upgrade!

---

## Logical Replication Overview

Unlike physical replication, you can customize replication objects:

| Type | Scope |
|------|-------|
| **Physical Replication** | Entire instance |
| **Logical Replication** | Table, group of tables, schemas, databases (customizable) |

**Example:**
```sql
CREATE PUBLICATION my_publication FOR ALL TABLES;
-- Or specific tables:
CREATE PUBLICATION my_publication FOR TABLE emp, dept;
```

---

## Upgrade Methods

### 1. Minor Upgrade (16.x → 16.y)

**Process:**
1. Stop your instance
2. Install new binaries:
   ```bash
   dnf install postgresql16-server postgresql16-contrib
   ```
3. Start your instance

**That's it!** Minor upgrades are simple.

---

### 2. Major Upgrade (16.x → 17.y)

Three methods available:

#### **Method A: pg_upgrade - Copy Method**
#### **Method B: pg_upgrade - Link Method**
#### **Method C: pg_dump/psql**
#### **Method D: Logical Replication (Near Zero Downtime)**

---

## Method A: pg_upgrade - Copy Method

### Steps

**1. Install PostgreSQL 17 Software**
```bash
dnf install postgresql17-server postgresql17-contrib
```

**2. Initialize New Database (v17)**
```bash
/usr/pgsql-17/bin/initdb -D /u01/pgsql/17
```

**3. Stop Both Instances**
```bash
/usr/pgsql-16/bin/pg_ctl stop -D /u01/pgsql/16
/usr/pgsql-17/bin/pg_ctl stop -D /u01/pgsql/17
```

**4. Run pg_upgrade Pre-check**
```bash
/usr/pgsql-17/bin/pg_upgrade \
  -d /u01/pgsql/16 \
  -D /u01/pgsql/17 \
  -b /usr/pgsql-16/bin/ \
  -B /usr/pgsql-17/bin/ \
  -c
```

**5. Run pg_upgrade (Copy Mode)**
```bash
/usr/pgsql-17/bin/pg_upgrade \
  -d /u01/pgsql/16 \
  -D /u01/pgsql/17 \
  -b /usr/pgsql-16/bin/ \
  -B /usr/pgsql-17/bin/
```

This **copies** `/u01/pgsql/16` to `/u01/pgsql/17`.

**6. Start and Verify**
```bash
/usr/pgsql-17/bin/pg_ctl start -D /u01/pgsql/17
/usr/pgsql-17/bin/psql
```

---

### Copy Method: Pros & Cons

| Aspect | Details |
|--------|---------|
| ✅ **No backup needed** | Original data remains intact |
| ❌ **Time consuming** | Downtime = copy speed of disk |
| ❌ **Disk space** | Need equal amount of disk space |
| ✅ **After upgrade** | You don't need v16 folder anymore |

---

## Method B: pg_upgrade - Link Method

### Command

```bash
/usr/pgsql-17/bin/pg_upgrade \
  -d /u01/pgsql/16 \
  -D /u01/pgsql/17 \
  -b /usr/pgsql-16/bin/ \
  -B /usr/pgsql-17/bin/ \
  -k  # <-- Link mode
```

The `-k` flag uses **hard links** instead of copying files.

---

### Link Method: Pros & Cons

| Aspect | Details |
|--------|---------|
| ⚠️ **MUST take backup** | If upgrade fails, both v16 and v17 are gone |
| ✅ **Fast** | Finished in few minutes |
| ✅ **Space not required** | Uses hard links, no duplication |
| ❌ **Need v16 folder** | Since it's a link, you need v16 folder as well |
| ❌ **High risk** | If something goes wrong in upgrade, both folders are gone |

---

## Upgrade Best Practices

### Before Upgrade

1. **Take backup of configuration files**
   ```bash
   cp /u01/pgsql/16/postgresql.conf /backup/
   cp /u01/pgsql/16/pg_hba.conf /backup/
   ```

2. **After upgrade, copy v16 settings to v17**
   ```bash
   # Review and merge settings
   vimdiff /u01/pgsql/16/postgresql.conf /u01/pgsql/17/postgresql.conf
   ```

3. **If you have standby, might need to reconfigure it**

4. **Take EXPLAIN plans backup** of important queries
   ```sql
   EXPLAIN (ANALYZE, BUFFERS) SELECT ...;
   -- Save output for comparison
   ```

---

## Method C: pg_dump/psql

**Process:**
1. Dump from old version
2. Load into new version

```bash
/usr/pgsql-16/bin/pg_dump -U postgres -d mydb > mydb_backup.sql

# Create new database in v17
/usr/pgsql-17/bin/createdb -U postgres mydb

# Restore
/usr/pgsql-17/bin/psql -U postgres -d mydb < mydb_backup.sql
```

**Or pipeline:**
```bash
/usr/pgsql-16/bin/pg_dump -U postgres -d b | \
  /usr/pgsql-17/bin/psql -U postgres -d b -p 5433
```

---

## Method D: Logical Replication (Near Zero Downtime)

### Steps

#### 1. Enable Logical Replication on Old Version (n1)

```sql
-- postgresql.conf
wal_level = logical
```

Restart PostgreSQL.

#### 2. Initialize and Start New Version Cluster (n2)

```bash
/usr/pgsql-17/bin/initdb -D /u01/pgsql/17
/usr/pgsql-17/bin/pg_ctl start -D /u01/pgsql/17
```

#### 3. Take Metadata Backup (Schema Only)

```bash
/usr/pgsql-16/bin/pg_dump -U postgres -d demo -s > metaonly.sql
```

#### 4. Import Metadata in v17 (n2)

```bash
# Create database
/usr/pgsql-17/bin/createdb demo

# Import schema
/usr/pgsql-17/bin/psql -U postgres -d demo -f metaonly.sql
```

#### 5. Set Up Publication on v16 (n1)

```sql
demo=# CREATE PUBLICATION my_publication FOR ALL TABLES;
CREATE PUBLICATION
```

Or for specific tables:
```sql
CREATE PUBLICATION p1 FOR TABLE t1;
CREATE PUBLICATION p2 FOR TABLE t2;
```

#### 6. Set Up Subscription on v17 (n2)

```sql
CREATE SUBSCRIPTION my_subscription
CONNECTION 'host=192.168.44.129 port=5432 dbname=demo user=postgres password=postgres'
PUBLICATION my_publication;
```

#### 7. Wait for Sync

Monitor replication lag:
```sql
-- On v17 (subscriber)
SELECT * FROM pg_stat_subscription;
```

#### 8. Cutover (After Logical Replica is in Sync)

1. **Stop application**
2. **Check sync again** - ensure lag is 0
3. **Stop v17 and change port to 5432**
   ```bash
   /usr/pgsql-17/bin/pg_ctl stop -D /u01/pgsql/17

   # Edit postgresql.conf
   port = 5432

   /usr/pgsql-17/bin/pg_ctl start -D /u01/pgsql/17
   ```
4. **Give v17 connection string to application**
5. **Start application**

---

## Handling Tables Without Primary Key

### Issue

Logical replication requires primary key (or REPLICA IDENTITY).

### Solutions

#### Option I: Create Primary Key

1. Delete duplicates (if any)
2. Create primary key

```sql
-- Find duplicates
SELECT column_name, COUNT(*)
FROM table_name
GROUP BY column_name
HAVING COUNT(*) > 1;

-- After cleaning
ALTER TABLE table_name ADD PRIMARY KEY (column_name);
```

#### Option II: Omit Table and Migrate Separately

1. Omit the table from logical replication
2. Once replication is completed, stop both v16 & v17 for application
3. Take pg_dump of v16 for that specific table
   ```bash
   pg_dump -t tablename olddb | psql newdb
   ```
4. Start application with v17 DB

---

## Upgrading with Streaming Replication

### If Using Copy Method

**No shortcut** - must rebuild standby:

1. Upgrade primary with pg_upgrade (copy method)
2. Take pg_basebackup from new primary (v17)
3. Configure standby

### If Using Link Method

**Can sync standby** using rsync:

#### From Primary, Sync to Standby

```bash
# On primary, in /u01/pgsql directory
rsync --archive --delete --hard-links --size-only --no-inc-recursive \
  /u01/pgsql/16 /u01/pgsql/17 standby.example.com:/u01/pgsql
```

#### Detailed Steps

**Primary has:**
- `/u01/pgsql/16`
- `/u01/pgsql/17`

**Replica has:**
- `/u01/pgsql/16`

**Process:**
1. Create `/u01/pgsql/17` folder on replica
2. On primary, go to `/u01/pgsql` location (one directory above data directories)
3. Run rsync:
   ```bash
   pwd  # Should be /u01/pgsql

   rsync --archive --delete --hard-links --size-only --no-inc-recursive \
     /u01/pgsql/16 /u01/pgsql/17 replica_host:/u01/pgsql
   ```

---

## Comparison of Upgrade Methods

| Method | Downtime | Complexity | Disk Space | Rollback | Best For |
|--------|----------|------------|------------|----------|----------|
| **pg_upgrade (copy)** | Medium | Low | 2x | Easy (keep old) | Small/Medium databases |
| **pg_upgrade (link)** | Low | Low | 1x | Hard (need backup) | Large databases, fast upgrade |
| **pg_dump/psql** | High | Low | 2x | Easy | Cross-platform, data cleanup |
| **Logical Replication** | Minimal | High | 2x | Easy | Large prod systems, near-zero downtime |

---

## Post-Upgrade Checklist

- [ ] Verify all databases are accessible
- [ ] Run ANALYZE on all databases
  ```sql
  VACUUMDB --all --analyze-only
  ```
- [ ] Check application connectivity
- [ ] Verify replication (if applicable)
- [ ] Review PostgreSQL logs for errors
- [ ] Test critical queries
- [ ] Compare EXPLAIN plans (before vs after)
- [ ] Update statistics
- [ ] Monitor performance for 24-48 hours
- [ ] Document any issues or changes

---

## Rollback Plan

### For Copy Method
Simply start the old version (v16 folder is intact).

### For Link Method
**MUST restore from backup** (v16 folder is modified).

### For Logical Replication
1. Stop v17
2. Reconfigure application to use v16
3. Restart v16
4. Resume operations

---

## See Also

- [installation.md](installation.md) - PostgreSQL installation
- [Backup and Recovery.txt](Backup and Recovery.txt) - Backup strategies
- PostgreSQL Official Documentation on pg_upgrade
