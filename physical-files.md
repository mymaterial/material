# Physical Files in PostgreSQL

## Viewing Physical File Contents

PostgreSQL stores data in binary format. You can view the raw bytes using tools like `od` (octal dump) or `hexdump`.

### Example: Hexdump of Table Data

```
0000000 nul nul nul nul   X   w   R   $ nul nul nul nul   $ nul can  us
0000020 nul  sp eot  sp nul nul nul nul   X  us   D nul   8  us   @ nul
0000040 can  us   > nul nul nul nul nul nul nul nul nul nul nul nul nul
0000060 nul nul nul nul nul nul nul nul nul nul nul nul nul nul nul nul
*
0017620 nul nul nul nul nul nul nul nul   Q   ? etx nul nul nul nul nul
0017640 nul nul nul nul nul nul nul nul etx nul soh nul stx  bs can nul
0017660  si   M   U   M   B   A   I nul   P   ? etx nul nul nul nul nul
0017700 nul nul nul nul nul nul nul nul stx nul soh nul stx  bs can nul
0017720 dc1   C   H   E   N   N   A   I   O   ? etx nul nul nul nul nul
0017740 nul nul nul nul nul nul nul nul soh nul soh nul stx  bs can nul
0017760 nak   H   Y   D   E   R   A   B   A   D nul nul nul nul nul nul
0020000
```

**Observations:**
- You can see actual data like "MUMBAI", "CHENNAI", "HYDERABAD" stored in the file
- Data is interspersed with metadata and padding (nul bytes)
- This demonstrates that data is physically stored on disk

---

## Table File Structure

### File Types for a Table

```bash
[postgres@lab01 5]$ ls -lrt 24653*
-rw-------. 1 postgres postgres  8192 Nov 25 08:03 24653
-rw-------. 1 postgres postgres  8192 Nov 25 08:03 24653_vm
-rw-------. 1 postgres postgres 24576 Nov 25 08:03 24653_fsm
```

### File Naming Convention

**Format:** `<OID>` or `<OID>_suffix`

Where `24653` is the table's OID (Object Identifier).

---

## File Types Explained

### 1. Main Data File (24653)

- **Purpose:** Stores actual table data
- **Size:** 8192 bytes (8 KB) - one page
- **Naming:** Just the OID number

---

### 2. Visibility Map (_vm)

- **Filename:** `24653_vm`
- **Purpose:** Tracks which pages contain only tuples that are visible to all transactions
- **Size:** 8192 bytes (8 KB)
- **Used by:** VACUUM to skip pages that don't need cleaning

**Key Points:**
- One bit per page in the main data file
- Helps optimize VACUUM operations
- Helps with index-only scans

---

### 3. Free Space Map (_fsm)

- **Filename:** `24653_fsm`
- **Purpose:** Tracks free space available in each page
- **Size:** 24576 bytes (24 KB) - three pages
- **Used by:** INSERT/UPDATE operations to find pages with available space

**Key Points:**
- Helps efficiently place new tuples
- Reduces need to extend table files
- Updated by VACUUM

---

## Finding Table OID

```sql
-- Find OID of a table
SELECT oid, relname FROM pg_class WHERE relname = 'your_table_name';

-- Example
postgres=# SELECT oid, relname FROM pg_class WHERE relname = 'emp';
  oid  | relname
-------+---------
 24653 | emp
(1 row)
```

---

## Locating Physical Files

### Find Database Directory

```sql
-- Get database OID
SELECT oid, datname FROM pg_database WHERE datname = 'your_database';

-- Example
postgres=# SELECT oid, datname FROM pg_database WHERE datname = 'postgres';
  oid  | datname
-------+----------
     5 | postgres
(1 row)
```

### File Location

```
$PGDATA/base/<database_oid>/<table_oid>

Example:
/u01/pgsql/17/base/5/24653
/u01/pgsql/17/base/5/24653_vm
/u01/pgsql/17/base/5/24653_fsm
```

---

## Viewing File Contents

### Using od (Octal Dump)

```bash
od -c /u01/pgsql/17/base/5/24653 | head -20
```

### Using hexdump

```bash
hexdump -C /u01/pgsql/17/base/5/24653 | head -20
```

### Using strings (to see readable text)

```bash
strings /u01/pgsql/17/base/5/24653
```

**Example Output:**
```
MUMBAI
CHENNAI
HYDERABAD
```

---

## Large Tables - File Segmentation

When a table grows beyond 1 GB, PostgreSQL creates additional segment files:

```
24653       # Main file (1 GB)
24653.1     # First segment (1 GB)
24653.2     # Second segment (1 GB)
...
24653_vm    # Visibility map
24653_fsm   # Free space map
```

---

## Index Files

Indexes also have physical files with their own OIDs:

```bash
[postgres@lab01 5]$ ls -lrt 24658*
-rw-------. 1 postgres postgres  8192 Nov 25 08:05 24658
-rw-------. 1 postgres postgres  8192 Nov 25 08:05 24658_vm
-rw-------. 1 postgres postgres  8192 Nov 25 08:05 24658_fsm
```

Find index OID:
```sql
SELECT indexrelid, indexname
FROM pg_stat_user_indexes
WHERE schemaname = 'public';
```

---

## Important Notes

⚠️ **Do NOT manually modify these files** - it will corrupt your database
⚠️ **Backup at file level** requires database to be shut down
✅ Use `pg_basebackup` or `pg_dump` for backups
✅ Understanding file structure helps with disk space management
✅ Useful for forensics and troubleshooting

---

## Monitoring Table Sizes

```sql
-- Table size (without indexes)
SELECT pg_size_pretty(pg_table_size('emp'));

-- Total size (including indexes and TOAST)
SELECT pg_size_pretty(pg_total_relation_size('emp'));

-- Individual file sizes
SELECT pg_size_pretty(pg_relation_size('emp')) AS main_file,
       pg_size_pretty(pg_relation_size('emp', 'vm')) AS visibility_map,
       pg_size_pretty(pg_relation_size('emp', 'fsm')) AS free_space_map;
```
