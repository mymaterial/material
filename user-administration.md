# User Administration

## Default Database Structure

```bash
[postgres@lab01 ~]$ psql
psql (18.1)
Type "help" for help.

postgres=# \du
                             List of roles
 Role name |                         Attributes
-----------+------------------------------------------------------------
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS

postgres=# \l
                                                     List of databases
   Name    |  Owner   | Encoding | Locale Provider |   Collate   |    Ctype    | Locale | ICU Rules |   Access privileges
-----------+----------+----------+-----------------+-------------+-------------+--------+-----------+-----------------------
 postgres  | postgres | UTF8     | libc            | en_IN.UTF-8 | en_IN.UTF-8 |        |           |
 template0 | postgres | UTF8     | libc            | en_IN.UTF-8 | en_IN.UTF-8 |        |           | =c/postgres          +
           |          |          |                 |             |             |        |           | postgres=CTc/postgres
 template1 | postgres | UTF8     | libc            | en_IN.UTF-8 | en_IN.UTF-8 |        |           | =c/postgres          +
           |          |          |                 |             |             |        |           | postgres=CTc/postgres
(3 rows)

postgres=# \dn
      List of schemas
  Name  |       Owner
--------+-------------------
 public | pg_database_owner
(1 row)
```

---

## Default Databases Explained

| Database | Purpose |
|----------|---------|
| **postgres** | Default administrative connection database |
| **template0** | Unmodifiable empty database |
| **template1** | Default template for new databases |

---

## Creating Databases from Templates

### Copy/Clone template1 to Database `a`

```sql
postgres=# create database a;
CREATE DATABASE
```

### Copy/Clone template0 to Database `b`

```sql
postgres=# create database b template template0;
CREATE DATABASE
```

### Copy/Clone Database `a` to Database `c`

```sql
postgres=# create database c template a;
CREATE DATABASE
```

---

## Key Concepts

| Concept | Definition |
|---------|------------|
| **User** | One who controls your database/schema |
| **Schema** | Container that holds your tables |
| **Database** | Logical container for multiple schemas |

---

## Example: Creating User and Database

### Step 1: Create User with Password

```sql
postgres=# create user airtel_user with password 'airtel_user';
CREATE ROLE
```

### Step 2: Create Database with Owner

```sql
postgres=# create database airtel with owner airtel_user;
CREATE DATABASE
```

### Step 3: Connect as New User

```bash
postgres=# \q
[postgres@lab01 ~]$ psql -U airtel_user -d airtel
psql (18.1)
Type "help" for help.

airtel=> \dn
      List of schemas
  Name  |       Owner
--------+-------------------
 public | pg_database_owner
(1 row)
```

### Step 4: Create Schema and Table

```sql
airtel=> create schema airtel_user;
CREATE SCHEMA

airtel=> create table emp(id int,sal int);
CREATE TABLE

airtel=> insert into emp values(1,100);
INSERT 0 1

airtel=> \dt+
                                          List of tables
   Schema    | Name | Type  |    Owner    | Persistence | Access method |    Size    | Description
-------------+------+-------+-------------+-------------+---------------+------------+-------------
 airtel_user | emp  | table | airtel_user | permanent   | heap          | 8192 bytes |
(1 row)
```

---

## Search Path: Determines Where Tables Should Go

```sql
jio=> show search_path;
   search_path
-----------------
 "$user", public
(1 row)
```

The search path determines which schema objects are created in by default.

---

## Complete Example: Multi-User Setup

### Step 1: Create Initial User and Database

```bash
[postgres@lab01 ~]$ psql
psql (18.1)
Type "help" for help.

postgres=# create user t_user with password 't_user';
CREATE ROLE

postgres=# create database target with owner t_user;
CREATE DATABASE

postgres=# \q
```

### Step 2: Create Schemas as t_user

```bash
[postgres@lab01 ~]$ psql -U t_user -d target;
psql (18.1)
Type "help" for help.

target=> create schema t_nyc;
CREATE SCHEMA

target=> \dn
      List of schemas
  Name  |       Owner
--------+-------------------
 public | pg_database_owner
 t_nyc  | t_user
(2 rows)

target=> create schema t_anyother;
CREATE SCHEMA

target=> \dn
        List of schemas
    Name    |       Owner
------------+-------------------
 public     | pg_database_owner
 t_anyother | t_user
 t_nyc      | t_user
(3 rows)
```

### Step 3: Create Another User and Transfer Schema Ownership

```sql
target=> \c - postgres
You are now connected to database "target" as user "postgres".

target=# create user t_another with password t_another;
ERROR:  syntax error at or near "t_another"
LINE 1: create user t_another with password t_another;
                                            ^

target=# create user t_another with password 't_another';
CREATE ROLE

target=# grant connect on database target to t_another;
GRANT

target=# alter schema t_anyother owner to t_another;
ALTER SCHEMA

target=# \dn
        List of schemas
    Name    |       Owner
------------+-------------------
 public     | pg_database_owner
 t_anyother | t_another
 t_nyc      | t_user
(3 rows)
```

---

## Testing Schema-Level Permissions

### Connect as t_another User

```bash
target=# \q
[postgres@lab01 ~]$ psql -U  t_anyother -d target
psql: error: connection to server on socket "/run/postgresql/.s.PGSQL.5432" failed: FATAL:  role "t_anyother" does not exist

[postgres@lab01 ~]$ psql -U  t_aother -d target
psql: error: connection to server on socket "/run/postgresql/.s.PGSQL.5432" failed: FATAL:  role "t_aother" does not exist

[postgres@lab01 ~]$ psql -U  t_another -d target
psql (18.1)
Type "help" for help.
```

### Create Table in Public Schema (Permission Denied)

```sql
target=> create table users(id int,sal int);
ERROR:  permission denied for schema public
LINE 1: create table users(id int,sal int);
                     ^
```

### Create Table in Owned Schema (Success)

```sql
target=> create table t_anyother.users(id int,sal varchar(100));
CREATE TABLE

target=> insert into t_anyother.users values(1,'this is t_anyother schema');
INSERT 0 1
```

---

## Testing Cross-Schema Access

### User t_user Creates Table in t_nyc Schema

```bash
target=> \q
[postgres@lab01 ~]$ psql -U t_user -d target
psql (18.1)
Type "help" for help.

target=> create table t_nyc.users (id int,sal varchar(100));
CREATE TABLE

target=> insert into  t_nyc.users values(1,'this is t_nyc schema');
INSERT 0 1
```

### User t_user Can Access Own Schema

```sql
target=> select * from t_nyc.users;
 id |         sal
----+----------------------
  1 | this is t_nyc schema
(1 row)
```

### User t_user Cannot Access Other Schema

```sql
target=> select * from t_anyother.users;
ERROR:  permission denied for schema t_anyother
LINE 1: select * from t_anyother.users;
                      ^
```

---

## Cross-User Schema Access

### User t_another Can Access Own Schema

```bash
target=> \q
[postgres@lab01 ~]$ psql -U t_another -d target
psql (18.1)
Type "help" for help.

target=> select * from t_anyother.users;
 id |            sal
----+---------------------------
  1 | this is t_anyother schema
(1 row)
```

### User t_another Cannot Access Other Schema

```sql
target=> select * from t_nyc.users;
ERROR:  permission denied for schema t_nyc
LINE 1: select * from t_nyc.users;
                      ^
```

---

## Key Takeaways

✅ **Schemas provide logical separation** within a database
✅ **Users can only access schemas they own** unless explicitly granted
✅ **Search path determines default schema** for object creation
✅ **Public schema** permissions can be revoked for security
✅ **Schema ownership** can be transferred using `ALTER SCHEMA`
✅ **Always specify schema name** for cross-schema operations

---

## See Also

- [roles.md](roles.md) - Role-based access control
- [basic-user.md](basic-user.md) - Basic user and database creation
- [read-only-user.md](read-only-user.md) - Creating read-only users
