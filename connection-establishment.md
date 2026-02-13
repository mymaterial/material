# Connection Establishment

## Postmaster Process

```bash
/usr/pgsql-16/bin/postgres -D /u01/pgsql/16  # postmaster
```

**Responsibilities:**
1. Connection establishment
2. Take care of other background processes
3. Instance recovery (recovery process)

---

## Connection String Components

- Username
- Database name
- Password
- IP address / Host

---

## Logging Connection Activity

```ini
log_connections = on
log_disconnections = on
log_duration = on
```

---

## Important Concepts

- **Each connection creates a new process** called user backend process
- 100 connections = 100 processes in your system
- **Never kill session with `kill -9`** - it will restart your database

---

## Session Timeout Parameters

```ini
#idle_in_transaction_session_timeout = 0  # in milliseconds, 0 is disabled
#idle_session_timeout = 0                 # in milliseconds, 0 is disabled
```

---

## Canceling/Terminating Queries

### Cancel a Running Query (Keep Session Active)

```sql
postgres=# select *, pg_sleep(1000) from emp;

-- In another session:
postgres=# select pg_cancel_backend('7918');
 pg_cancel_backend
-------------------
 t
(1 row)
```

**Log Output:**
```
2024-04-18 10:31:26.295 IST [7918] ERROR:  canceling statement due to user request
2024-04-18 10:31:26.295 IST [7918] STATEMENT:  select *, pg_sleep(1000) from emp;
```

---

### Terminate a Session (Kill Connection)

```sql
postgres=# select *, pg_sleep(1000) from emp;

-- In another session:
postgres=# select pg_terminate_backend('7918');
 pg_terminate_backend
----------------------
 t
(1 row)
```

**Result:**
```
FATAL:  terminating connection due to administrator command

FATAL:  terminating connection due to administrator command
server closed the connection unexpectedly
        This probably means the server terminated abnormally
        before or while processing the request.
The connection to the server was lost. Attempting reset: Succeeded.
postgres=#
```

---

## Summary: Managing Connections

### View Connection Information

```ini
log_connections = on
log_disconnections = on
log_duration = on
```

Or check processes:
```bash
ps -ef | grep postgres
```

### Kill a Transaction/Session

**Never use `kill -9`**

Instead use:
- **`pg_cancel_backend`** - Only cancels that statement, session remains active
- **`pg_terminate_backend`** - Terminates the connection as well

### Automation

Use timeout parameters:
```ini
#idle_in_transaction_session_timeout = 0  # in milliseconds, 0 is disabled
#idle_session_timeout = 0                 # in milliseconds, 0 is disabled
```

---

## Monitoring with `top`

```bash
top
u      # filter by postgres user
c      # extended information
Shift+m  # sort by memory
```
