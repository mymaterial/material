# Read-Only User Creation

## Creating a Read-Only User

### Step-by-Step Process

```sql
kfc_db=> grant connect on database kfc_db to kfc_read;
GRANT

kfc_db=> grant usage on schema kfc_user to kfc_read;
GRANT

kfc_db=> grant select on emp to kfc_read;
GRANT

kfc_db=> grant select on all tables in schema kfc_user to kfc_read;
GRANT

kfc_db=> alter default privileges in schema kfc_user grant select on tables to kfc_read;
ALTER DEFAULT PRIVILEGES
```

---

## Explanation

### 1. Grant Database Connection

```sql
grant connect on database kfc_db to kfc_read;
```

Allows the user to connect to the database.

---

### 2. Grant Schema Usage

```sql
grant usage on schema kfc_user to kfc_read;
```

Allows the user to access objects in the schema.

---

### 3. Grant SELECT on Specific Table

```sql
grant select on emp to kfc_read;
```

Gives read access to a specific table (`emp`).

---

### 4. Grant SELECT on All Existing Tables

```sql
grant select on all tables in schema kfc_user to kfc_read;
```

Gives read access to all **currently existing** tables in the schema.

---

### 5. Grant SELECT on Future Tables

```sql
alter default privileges in schema kfc_user grant select on tables to kfc_read;
```

Automatically grants read access to any **new tables created in the future** in this schema.

**Important:** This only applies to tables created by the user who runs this command.

---

## Complete Example with User Creation

```sql
-- Create read-only role
create role kfc_read;

-- Or create as a user with login
create user kfc_read with password 'secure_password';

-- Grant database connection
grant connect on database kfc_db to kfc_read;

-- Grant schema usage
grant usage on schema kfc_user to kfc_read;

-- Grant SELECT on all existing tables
grant select on all tables in schema kfc_user to kfc_read;

-- Grant SELECT on future tables
alter default privileges in schema kfc_user grant select on tables to kfc_read;
```

---

## Verify Permissions

```sql
-- Check role privileges
\du kfc_read

-- Check table privileges
\dp kfc_user.*

-- Test as read-only user
psql -U kfc_read -d kfc_db
kfc_db=> select * from kfc_user.emp;  -- Should work
kfc_db=> insert into kfc_user.emp values (1, 100);  -- Should fail
```

---

## Best Practices

✅ Use **roles** for permission management, then grant roles to users
✅ Always set **default privileges** for future objects
✅ Grant minimal necessary permissions (principle of least privilege)
✅ Document which users/roles have read-only access
✅ Regularly audit user permissions

---

## Revoking Read-Only Access

```sql
-- Revoke from future tables
alter default privileges in schema kfc_user revoke select on tables from kfc_read;

-- Revoke from existing tables
revoke select on all tables in schema kfc_user from kfc_read;

-- Revoke schema usage
revoke usage on schema kfc_user from kfc_read;

-- Revoke database connection
revoke connect on database kfc_db from kfc_read;

-- Drop the user/role
drop role kfc_read;
```
