# Roles and Privileges

## Exercise: Role-Based Access Control

**Objective:**
1. Create two roles: `kfc_dba`, `kfc_dev`
2. Grant SELECT privilege on all tables to `kfc_dev`
3. Grant ALL privileges on all tables to `kfc_dba`
4. Create 4 users: `kfc_dba1`, `kfc_dba2`, `kfc_dev1`, `kfc_dev2`
5. Grant `kfc_dba` role to `kfc_dba1`, `kfc_dba2`
6. Grant `kfc_dev` role to `kfc_dev1`, `kfc_dev2`
7. Audit their activity

---

## Step-by-Step Implementation

### Step 1: Create Roles

```sql
kfc_db=# create role kfc_dba;
CREATE ROLE

kfc_db=# create role kfc_dev;
CREATE ROLE
```

---

### Step 2: Grant Privileges to kfc_dev Role

```sql
kfc_db=# grant connect on database kfc_db to kfc_dev;
GRANT

kfc_db=# grant usage on schema kfc_user to kfc_dev;
GRANT

kfc_db=# grant select on all tables in schema kfc_user to kfc_dev;
GRANT
```

---

### Step 3: Grant Privileges to kfc_dba Role

```sql
kfc_db=# grant connect on database kfc_db to kfc_dba;
GRANT

kfc_db=# grant usage on schema kfc_user to kfc_dba;
GRANT

kfc_db=# grant all on all tables in schema kfc_user to kfc_dba;
GRANT
```

---

### Step 4: Create Users

```sql
kfc_db=# create user kfc_dba1 with password 'kfc_dba1';
CREATE ROLE

kfc_db=# create user kfc_dba2 with password 'kfc_dba2';
CREATE ROLE

kfc_db=# create user kfc_dev1 with password 'kfc_dev1';
CREATE ROLE

kfc_db=# create user kfc_dev2 with password 'kfc_dev2';
CREATE ROLE
```

---

### Step 5: Grant Roles to Users

```sql
kfc_db=# grant kfc_dba to kfc_dba1;
GRANT ROLE

kfc_db=# grant kfc_dba to kfc_dba2;
GRANT ROLE

kfc_db=# grant kfc_dev to kfc_dev1;
GRANT ROLE

kfc_db=# grant kfc_dev to kfc_dev2;
GRANT ROLE
```

---

### Step 6: Enable Auditing for Users

```sql
kfc_db=# alter user kfc_dba1 set log_statement='all';
ALTER ROLE

kfc_db=# alter user kfc_dba2 set log_statement='all';
ALTER ROLE

kfc_db=# alter user kfc_dev1 set log_statement='all';
ALTER ROLE

kfc_db=# alter user kfc_dev2 set log_statement='all';
ALTER ROLE
```

---

### Step 7: Set Search Path for Users

```sql
kfc_db=# alter user kfc_dba1 set search_path=kfc_user;
ALTER ROLE

kfc_db=# alter user kfc_dba2 set search_path=kfc_user;
ALTER ROLE

kfc_db=# alter user kfc_dev1 set search_path=kfc_user;
ALTER ROLE

kfc_db=# alter user kfc_dev2 set search_path=kfc_user;
ALTER ROLE
```

---

## Log Configuration for Auditing

```ini
log_line_prefix = '%t [%p]: user=%u,db=%d,app=%a,client=%h '
```

This will log:
- `%t` - Timestamp
- `%p` - Process ID
- `%u` - User name
- `%d` - Database name
- `%a` - Application name
- `%h` - Client hostname/IP
