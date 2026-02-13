# Post Installation Steps

## 1. Set Password for postgres User

```sql
postgres=# \password
Enter new password for user "postgres":
Enter it again:
postgres=#
```

---

## 2. Enable External Connectivity

### Step 1: Set listen_address

```ini
# postgresql.conf
listen_addresses = '*'
```

### Step 2: Configure pg_hba.conf

```conf
# pg_hba.conf
host    all      all      0.0.0.0/0     md5
```

### Step 3: Firewall Configuration

**Option A: Disable Firewall (Not Recommended for Production)**
```bash
systemctl stop firewalld
```

**Option B: Open Port 5432 (Recommended)**
```bash
firewall-cmd --zone=public --add-port=5432/tcp --permanent
firewall-cmd --reload
```

---

## 3. Adjust Parameters as per pgtune

**Tool:** https://pgtune.leopard.in.ua/

### Recommended Settings (Example for 16GB RAM, 8 cores)

```ini
# CONNECTIONS AND MEMORY
max_connections = 500
shared_buffers = 4GB
effective_cache_size = 12GB
maintenance_work_mem = 1GB
work_mem = 8256kB

# WAL SETTINGS
wal_buffers = 16MB
min_wal_size = 2GB
max_wal_size = 8GB

# CHECKPOINT SETTINGS
checkpoint_completion_target = 0.9

# QUERY PLANNER
default_statistics_target = 100
random_page_cost = 1.1  # For SSD
effective_io_concurrency = 200

# PARALLEL QUERIES
max_worker_processes = 8
max_parallel_workers_per_gather = 4
max_parallel_workers = 8
max_parallel_maintenance_workers = 4

# MEMORY
huge_pages = off
```

---

## pg_hba.conf Configuration Details

### Format

```
# TYPE  DATABASE   USER       ADDRESS       METHOD
```

### Example Configuration

```conf
# TYPE  DATABASE        USER            ADDRESS                 METHOD

# "local" is for Unix domain socket connections only
local   all             all                                     trust

# IPv4 local connections:
host    all             all             0.0.0.0/0               md5
```

### Available Methods

- `trust` - Allow connection without password (use with caution!)
- `reject` - Reject connection
- `md5` - MD5-encrypted password
- `password` - Plain text password (not recommended)
- `scram-sha-256` - Modern encrypted password (recommended)
- `gss` - GSSAPI authentication
- `sspi` - SSPI authentication
- `ident` - Ident authentication
- `peer` - Peer authentication
- `pam` - PAM authentication
- `oauth` - OAuth authentication
- `ldap` - LDAP authentication
- `radius` - RADIUS authentication
- `cert` - Client certificate authentication

**Note:** `password` sends passwords in clear text; `md5` or `scram-sha-256` are preferred since they send encrypted passwords.

---

## Common Connection Errors and Solutions

### Error 1: Connection Timeout

```
unable to connect to server:
connection timeout expired
```

**Solution:** Check if PostgreSQL is running and firewall allows connections

---

### Error 2: Connection Refused

```bash
[postgres@lab01 ~]$ /usr/pgsql-18/bin/psql -h 192.168.128.128
psql: error: connection to server at "192.168.128.128", port 5432 failed: Connection refused
        Is the server running on that host and accepting TCP/IP connections?
```

**Solutions:**
1. Check if PostgreSQL is running
2. Verify `listen_addresses` is set correctly in `postgresql.conf`
3. Restart PostgreSQL after configuration changes

---

### Error 3: No pg_hba.conf Entry

```bash
[postgres@lab01 data]$ /usr/pgsql-18/bin/psql -h 192.168.128.128
psql: error: connection to server at "192.168.128.128", port 5432 failed:
FATAL:  no pg_hba.conf entry for host "192.168.128.128", user "postgres",
database "postgres", no encryption
```

**Solution:** Add appropriate entry in `pg_hba.conf` for the host

---

### Error 4: pg_hba.conf Rejects Connection

```bash
[postgres@lab01 data]$ /usr/pgsql-18/bin/psql -U postgres -d a -h 192.168.128.128
psql: error: connection to server at "192.168.128.128", port 5432 failed:
FATAL:  pg_hba.conf rejects connection for host "192.168.128.128", user "postgres",
database "a", no encryption
```

**Solution:** Update `pg_hba.conf` to allow this specific database/user combination

---

### Error 5: Database Does Not Exist

```bash
[postgres@lab01 data]$ /usr/pgsql-18/bin/psql -U postgres -d c -h 192.168.128.128
Password for user postgres:
psql: error: connection to server at "192.168.128.128", port 5432 failed:
FATAL:  database "c" does not exist
```

**Solution:** Create the database or connect to an existing one

---

## Advanced pg_hba.conf Examples

### Block Specific User from All Databases

```conf
# TYPE  DATABASE   USER       ADDRESS       METHOD
host    all        kfc_user   0.0.0.0/0     reject
host    all        all        0.0.0.0/0     md5
```

### Block Specific Database from All Users

```conf
# TYPE  DATABASE   USER       ADDRESS       METHOD
host    a          all        0.0.0.0/0     reject
host    all        all        0.0.0.0/0     md5
```

**Note:** Order matters! Rules are checked top to bottom, first match wins.

---

## Post-Installation Checklist

- [ ] Set password for postgres user
- [ ] Configure `listen_addresses` in `postgresql.conf`
- [ ] Update `pg_hba.conf` for external access
- [ ] Configure firewall (disable or open port 5432)
- [ ] Tune PostgreSQL parameters using pgtune
- [ ] Restart PostgreSQL service
- [ ] Test local connection
- [ ] Test remote connection
- [ ] Verify all required databases are accessible
- [ ] Check PostgreSQL logs for any errors
