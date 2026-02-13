# PgBouncer - Connection Pooling

## Installation

```bash
yum install -y pgbouncer
```

---

## Getting User Passwords

Extract password hashes from PostgreSQL:

```sql
SELECT CONCAT('"', pg_shadow.usename, '" "', passwd, '"')
FROM pg_shadow;
```

**Example Output:**
```
"postgres" "SCRAM-SHA-256$4096:Mpf4SdTShgarSF9S1RetiQ==$eG2NUANe4ym8o4zPb2X7uQSHAMf3BRHtgm+N6u10bhY=:nwzz8umqcmfhevLJpzF+egkH+s4yvYpMzTmi2vtsKsI="
```

---

## Firewall Configuration

```bash
firewall-cmd --zone=public --permanent --add-port 6432/tcp
firewall-cmd --reload
```

---

## User List Configuration

Create `/etc/pgbouncer/userlist.txt`:

```bash
cat /etc/pgbouncer/userlist.txt
```

**Example:**
```
"postgres" "SCRAM-SHA-256$4096:Mpf4SdTShgarSF9S1RetiQ==$eG2NUANe4ym8o4zPb2X7uQSHAMf3BRHtgm+N6u10bhY=:nwzz8umqcmfhevLJpzF+egkH+s4yvYpMzTmi2vtsKsI="
```

---

## PgBouncer Configuration

Edit `/etc/pgbouncer/pgbouncer.ini`:

```bash
vi /etc/pgbouncer/pgbouncer.ini
```

### Configuration Settings

```ini
[databases]
postgres = host=192.168.110.171 port=5432 dbname=postgres

[pgbouncer]
listen_addr = *                                    # edit
listen_port = 6432                                 # edit

auth_type = trust                                  # edit (use scram-sha-256 in production)
auth_file = /etc/pgbouncer/userlist.txt           # edit
```

---

## Start PgBouncer

```bash
systemctl start pgbouncer
systemctl status pgbouncer
systemctl enable pgbouncer  # Enable on boot
```

---

## Testing PgBouncer

### Using pgbench

```bash
/usr/pgsql-15/bin/pgbench -c 10 -t 10 -p 6432 postgres -h 192.168.110.171
```

**Parameters:**
- `-c 10` = 10 concurrent clients
- `-t 10` = 10 transactions per client
- `-p 6432` = Connect to PgBouncer port
- `-h 192.168.110.171` = PgBouncer host

### Using psql

```bash
psql -h 192.168.110.171 -p 6432 -U postgres postgres
```

---

## PgBouncer Pool Modes

### 1. Session Pooling (Default)

```ini
pool_mode = session
```

- Connection held until client disconnects
- Most compatible with all PostgreSQL features
- Least efficient for connection reuse

### 2. Transaction Pooling (Recommended)

```ini
pool_mode = transaction
```

- Connection returned to pool after each transaction
- Very efficient
- **Limitation:** Cannot use:
  - Prepared statements that span transactions
  - `SET` variables (unless reset)
  - Temporary tables (across transactions)

### 3. Statement Pooling (Advanced)

```ini
pool_mode = statement
```

- Connection returned after each statement
- Most efficient, but most restrictive
- **Limitation:** Multi-statement transactions not supported

---

## Additional Configuration Parameters

### Connection Limits

```ini
# Max connections from clients
max_client_conn = 1000

# Max server connections per database
default_pool_size = 25

# Minimum pool size
min_pool_size = 10

# Reserve pool for emergencies
reserve_pool_size = 5
```

### Timeouts

```ini
# Client idle timeout
server_idle_timeout = 600

# Server connection timeout
server_connect_timeout = 15

# Query timeout
query_timeout = 0  # 0 = disabled
```

---

## Monitoring PgBouncer

### Connect to Admin Console

```bash
psql -h localhost -p 6432 -U postgres pgbouncer
```

### Useful Admin Commands

```sql
-- Show statistics
SHOW STATS;

-- Show pool status
SHOW POOLS;

-- Show client connections
SHOW CLIENTS;

-- Show server connections
SHOW SERVERS;

-- Show configuration
SHOW CONFIG;

-- Reload configuration
RELOAD;

-- Pause all connections
PAUSE;

-- Resume all connections
RESUME;
```

---

## Best Practices

✅ **Use transaction pooling** for most applications
✅ **Monitor pool usage** regularly with `SHOW POOLS`
✅ **Set appropriate pool sizes** based on workload
✅ **Use `auth_type = scram-sha-256`** in production (not `trust`)
✅ **Enable logging** for troubleshooting
✅ **Configure timeouts** to prevent connection leaks
✅ **Use separate pools** for different databases if needed

---

## Troubleshooting

### Issue: Clients Can't Connect

**Check:**
1. PgBouncer is running: `systemctl status pgbouncer`
2. Firewall allows port 6432
3. `listen_addr` is set correctly
4. User exists in `userlist.txt`

### Issue: "No more connections allowed"

**Solution:** Increase `max_client_conn` or `default_pool_size`

### Issue: Authentication Failed

**Check:**
1. Passwords in `userlist.txt` are correct
2. `auth_type` matches your setup
3. PostgreSQL `pg_hba.conf` allows PgBouncer host

---

## Example: Complete Configuration

```ini
[databases]
myapp = host=192.168.1.10 port=5432 dbname=myapp_production

[pgbouncer]
listen_addr = *
listen_port = 6432
unix_socket_dir = /var/run/pgbouncer

auth_type = scram-sha-256
auth_file = /etc/pgbouncer/userlist.txt

pool_mode = transaction
max_client_conn = 500
default_pool_size = 25
min_pool_size = 10
reserve_pool_size = 5

server_idle_timeout = 600
server_connect_timeout = 15

log_connections = 1
log_disconnections = 1
log_pooler_errors = 1

admin_users = postgres
stats_users = postgres
```

---

## Performance Comparison

### Without PgBouncer

```
Max Connections: 100
Each connection overhead: ~10 MB
Total: 1 GB RAM
```

### With PgBouncer

```
Max Client Connections: 1000
Max Server Connections: 25
Server connection overhead: ~10 MB
Total: 250 MB RAM

Efficiency Gain: 4x less memory, supports 10x more clients
```

---

## See Also

- [connection-establishment.md](connection-establishment.md) - PostgreSQL connection management
- [post-installation-steps.md](post-installation-steps.md) - PostgreSQL configuration
- PgBouncer Official Documentation: https://www.pgbouncer.org/
