# psql - PostgreSQL Command-Line Tool

## Getting Help

```bash
<tool_name> --help

# Example:
psql --help
```

---

## Connection String

### Basic Connection

```bash
[postgres@lab01 ~]$ psql -U postgres -d postgres -h 192.168.169.128 -p 5432
Password for user postgres:
psql (17.7)
Type "help" for help.

postgres=#
```

### Connection Components

| Parameter | Value |
|-----------|-------|
| Username | `postgres` |
| Database name | `postgres` |
| IP address | `localhost` (default) |
| Port | `5432` (default) |
| Password | `trust` (for localhost) |

---

## Connection Examples

### Local Connection (Default)

```bash
[postgres@lab01 ~]$ psql -U postgres -d postgres
psql (17.7)
Type "help" for help.

postgres=# \q
```

### Connect as Different User

```bash
[postgres@lab01 ~]$ psql -U auser -d postgres
psql (17.7)
Type "help" for help.

postgres=>
```

---

## Switching Databases and Users

### Switch Database

```sql
postgres=# \c adb
You are now connected to database "adb" as user "postgres".
adb=#
```

### Switch User

```sql
adb=# \c - auser
You are now connected to database "adb" as user "auser".
adb=>
```

### Switch Both (Note the order!)

```sql
postgres=# \c auser adb  -- Wrong order!
connection to server on socket "/run/postgresql/.s.PGSQL.5432" failed: FATAL:  role "adb" does not exist
Previous connection kept

postgres=# \c adb auser  -- Correct order: database first, then user
You are now connected to database "adb" as user "auser".
adb=>
```

---

## psql Help Commands

### psql Command Help

```sql
postgres=# \?     -- help commands
```

Common commands:
- `\l` - List databases
- `\dt` - List tables
- `\dn` - List schemas
- `\du` - List users/roles

### SQL Help

```sql
postgres=# \h     -- SQL help
```

**Reference:** https://neon.com/postgresql/postgresql-tutorial

---

## Password Management

### Method 1: Environment Variable (Export)

```bash
[postgres@lab01 ~]$ export PGPASSWORD=postgres
[postgres@lab01 ~]$ psql -U postgres -d postgres -h 192.168.169.128 -p 5432
psql (17.7)
Type "help" for help.

postgres=#
```

### Method 2: Inline Environment Variable

```bash
[postgres@lab01 ~]$ PGPASSWORD=postgres psql -U postgres -d postgres -h 192.168.169.128 -p 5432
psql (17.7)
Type "help" for help.

postgres=#
```

---

## .pgpass File for Password-Free Login

### Create .pgpass File

```bash
[postgres@lab01 ~]$ cat .pgpass
*:*:*:postgres:postgres
```

Format: `hostname:port:database:username:password`

### Fix Permissions (Important!)

```bash
[postgres@lab01 ~]$ chmod 600 /home/postgres/.pgpass
```

**Error if permissions are wrong:**
```
WARNING: password file "/home/postgres/.pgpass" has group or world access;
permissions should be u=rw (0600) or less
```

### Test Connection

```bash
[postgres@lab01 ~]$ psql -U postgres -d postgres -h 192.168.169.128 -p 5432
psql (17.7)
Type "help" for help.

postgres=#
```

---

## .psqlrc Customization

Customize your psql prompt and behavior with `.psqlrc` file.

**Reference:** https://www.digitalocean.com/community/tutorials/how-to-customize-the-postgresql-prompt-with-psqlrc-on-ubuntu-14-04

---

## Running SQL Commands from Command Line

### Single Command

```bash
[postgres@lab01 ~]$ psql -c "select * from emp";
 id | sal
----+-----
  1 | 100
(1 row)
```

### Execute SQL File

```bash
[postgres@lab01 ~]$ vi insert.sql
# Add your SQL commands to the file

[postgres@lab01 ~]$ psql -f insert.sql
INSERT 0 1
 id | sal
----+-----
  1 | 100
  2 | 200
(2 rows)
```

### Multiple Commands

```bash
[postgres@lab01 ~]$ psql -c "insert into emp values(3,300)" -c "select * from emp";
INSERT 0 1
 id | sal
----+-----
  1 | 100
  2 | 200
  3 | 300
  3 | 300
(4 rows)
```

---

## Scripting with psql

### Loop Example

```bash
for i in {1..3}
do
    echo "Run $i"
    psql -d postgres -c "SELECT * FROM emp;"
done
```

This will run the query 3 times.

---

## Summary

### Connection Methods
1. Direct connection: `psql -U username -d database -h host -p port`
2. Local connection (defaults): `psql`
3. Switch within psql: `\c database user`

### Password Options
1. Interactive prompt (default)
2. `PGPASSWORD` environment variable
3. `.pgpass` file (recommended for automation)

### Running SQL
1. Interactive mode (default)
2. Single command: `-c "SQL"`
3. SQL file: `-f filename.sql`
4. Multiple commands: `-c "SQL1" -c "SQL2"`

### Getting Help
- `\?` - psql commands
- `\h` - SQL syntax help
- `psql --help` - command-line options
