# PostgreSQL Installation - Detailed Guide

## Method 1: Source Code Installation

### Download Software

```bash
wget https://ftp.postgresql.org/pub/source/v16.10/postgresql-16.10.tar.gz
```

### Extract

```bash
tar -xf postgresql-16.10.tar.gz
```

**README for installation:** `/root/postgresql-16.10/INSTALL`

---

### Check for Pre-requisites

| # | Tool | Check Command | Package Name | Install Command |
|---|------|---------------|--------------|-----------------|
| 1 | make | `make --version` | GNU Make 4.3 | `dnf install make` |
| 2 | gcc | `rpm -qa \| grep gcc` | gcc-<version> | `dnf install gcc` |
| 3 | readline | `rpm -qa \| grep readline` | readline, readline-devel | `dnf install readline*` |
| 4 | zlib | `rpm -qa \| grep zlib` | zlib, zlib-devel | `dnf install zlib*` |
| 5 | libicu | `rpm -qa \| grep libicu` | libicu, libicu-devel | `dnf install libicu-devel` |
| 6* | bison | `rpm -qa \| grep bison` | bison | `dnf install bison` |
| 7* | flex | `rpm -qa \| grep flex` | flex | `dnf install flex` |
| 8* | perl | `rpm -qa \| grep perl` | perl | `dnf install perl` |

**\* Required for v17 or higher**

---

### Installation Steps

```bash
# Navigate to source directory
cd /root/postgresql-16.10

# Check for pre-requisites
./configure

# Compile all C programs
make

# Install
make install

# Create postgres user
useradd postgres
passwd postgres

# Create directory structure
mkdir -p /u01
chown postgres:postgres /u01

# Switch to postgres user
su - postgres

# Create data directory
mkdir -p /u01/pgsql/16

# Initialize database
/usr/local/pgsql/bin/initdb -D /u01/pgsql/16

# Start PostgreSQL
/usr/local/pgsql/bin/pg_ctl -D /u01/pgsql/16 start

# Login
/usr/local/pgsql/bin/psql
```

---

## Method 2: YUM/DNF Installation

### First Time Setup

```bash
# Create postgres user (first thing to do in new machine)
useradd postgres
passwd postgres
```

### Install PostgreSQL Repository

```bash
dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm
dnf -qy module disable postgresql
dnf install -y postgresql18-server
```

### Initialize and Start

```bash
su - postgres

# Initialize database
/usr/pgsql-18/bin/initdb -D /u01/pgsql/18

# Start PostgreSQL
/usr/pgsql-18/bin/pg_ctl -D /u01/pgsql/18 start

# Login
/usr/pgsql-18/bin/psql
```

---

## Method 3: RPM Installation

### Find RPM Packages

**Resources:**
- RPM Chart: https://yum.postgresql.org/rpmchart/
- Download: https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/

### Download Required RPMs

```bash
wget https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgresql17-libs-17.5-2PGDG.rhel9.x86_64.rpm
wget https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgresql17-17.5-2PGDG.rhel9.x86_64.rpm
wget https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgresql17-server-17.5-2PGDG.rhel9.x86_64.rpm
wget https://download.postgresql.org/pub/repos/yum/17/redhat/rhel-9-x86_64/postgresql17-contrib-17.5-2PGDG.rhel9.x86_64.rpm
```

### Installation Order

1. `postgresql17-libs-17.5-2PGDG.rhel9.x86_64.rpm` (libraries)
2. `postgresql17-17.5-2PGDG.rhel9.x86_64.rpm` (client)
3. `postgresql17-server-17.5-2PGDG.rhel9.x86_64.rpm` (server)
4. `postgresql17-contrib-17.5-2PGDG.rhel9.x86_64.rpm` (contrib)

### Install RPMs

```bash
rpm -ivh postgresql17-libs-17.5-2PGDG.rhel9.x86_64.rpm
rpm -ivh postgresql17-17.5-2PGDG.rhel9.x86_64.rpm
rpm -ivh postgresql17-server-17.5-2PGDG.rhel9.x86_64.rpm
rpm -ivh postgresql17-contrib-17.5-2PGDG.rhel9.x86_64.rpm
```

**Or install all at once:**

```bash
rpm -ivh *.rpm
```

**Example Output:**
```
warning: postgresql17-17.5-2PGDG.rhel9.x86_64.rpm: Header V4 RSA/SHA256 Signature, key ID 08b40d20: NOKEY
Verifying...                          ################################# [100%]
Preparing...                          ################################# [100%]
Updating / installing...
   1:postgresql17-libs-17.5-2PGDG.rhel################################# [ 25%]
   2:postgresql17-17.5-2PGDG.rhel9    ################################# [ 50%]
   3:postgresql17-server-17.5-2PGDG.rh################################# [ 75%]
   4:postgresql17-contrib-17.5-2PGDG.r################################# [100%]
```

### Initialize and Start

```bash
su - postgres

/usr/pgsql-17/bin/initdb -D /u01/pgsql/17
/usr/pgsql-17/bin/pg_ctl -D /u01/pgsql/17 start
/usr/pgsql-17/bin/psql
```

---

## Installing Extensions

### Error: Extension Not Found

```
DETAIL: Could not open extension control file
```

### Source Code Method

```bash
cd /root/postgresql-16.10/contrib
make
make install
```

```sql
postgres=# create extension pg_buffercache;
CREATE EXTENSION
```

### RPM Method

```bash
rpm -ivh postgresql17-contrib-17.5-2PGDG.rhel9.x86_64.rpm
```

### YUM/DNF Method

```bash
dnf install postgresql18-contrib
```

---

## Installing Third-Party Extensions

### Error Example

```sql
postgres=# create extension pg_repack;
ERROR:  extension "pg_repack" is not available
HINT:  The extension must first be installed on the system where PostgreSQL is running.
```

### Solution

```bash
dnf install pg_repack_18
```

---

## Multiple Versions / Multiple Instances

### Client-Server Version Compatibility

```bash
# Same version (ideal)
[postgres@lab01 ~]$ /usr/pgsql-17/bin/psql
psql (17.5)
Type "help" for help.

# Lower client version (warning)
[postgres@lab01 ~]$ /usr/local/pgsql/bin/psql
psql (16.10, server 17.5)
WARNING: psql major version 16, server major version 17.
         Some psql features might not work.
Type "help" for help.

# Higher client version (information)
[postgres@lab01 ~]$ /usr/pgsql-18/bin/psql
psql (18.0, server 17.5)
Type "help" for help.
```

---

### Running Multiple Instances

Open `postgresql.conf` and change the port number:

```ini
port = 5433
```

Then restart PostgreSQL.

---

## Development Module Installation

Required for compiling extensions from source:

```bash
dnf install epel-release
dnf config-manager --set-enabled crb
dnf install postgresql18-devel
```

---

## Uninstallation

### Source Code Method

```bash
cd /root/postgresql-16.10/contrib
make clean
cd ../
make clean
```

### RPM/YUM/DNF Method

```bash
dnf remove postgresql*
dnf remove pgdg-redhat-repo
```

---

## Root Approach (Using systemd)

### Standard Method

```bash
dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm
dnf -qy module disable postgresql
dnf install -y postgresql18-server

su - postgres
/usr/pgsql-18/bin/initdb -D /u01/pgsql/18
/usr/pgsql-18/bin/pg_ctl -D /u01/pgsql/18 -l logfile start
/usr/pgsql-18/bin/psql
```

**OR using systemd:**

```bash
/usr/pgsql-18/bin/postgresql-18-setup initdb
systemctl enable postgresql-18
systemctl start postgresql-18
```

---

### Root Approach with Custom Data Directory

Edit the systemd service file:

```bash
cd /lib/systemd/system

# Check PGDATA setting
cat postgresql-18.service | grep PGDATA
# Note: changing PGDATA will typically require adjusting SELinux
# Note: do not use a PGDATA pathname containing spaces, or you will
Environment=PGDATA=/u01/pgsql/data/

# Reload systemd
systemctl daemon-reload
```

---

## Possible Error Messages (Missing Pre-requisites)

```
configure: error: no acceptable C compiler found in $PATH
configure: error: ICU library not found
configure: error: bison not found
configure: error: flex not found
configure: error: readline library not found
configure: error: zlib library not found
```

**Solution:** Install the missing pre-requisite packages listed in the table above.

---

## DNF Installation Example with Dependencies

```bash
[root@lab01 yum.repos.d]# dnf install postgresql18-server
Last metadata expiration check: 0:00:16 ago on Wednesday 05 November 2025 08:35:12 AM.
Dependencies resolved.
=======================================================================================================================================
 Package                                Architecture              Version                              Repository                 Size
=======================================================================================================================================
Installing:
 postgresql18-server                    x86_64                    18.0-1PGDG.rhel9                     pgdg18                    7.2 M
Installing dependencies:
 postgresql18                           x86_64                    18.0-1PGDG.rhel9                     pgdg18                    2.0 M
 postgresql18-libs                      x86_64                    18.0-1PGDG.rhel9                     pgdg18                    295 k

Transaction Summary
=======================================================================================================================================
Install  3 Packages

Total download size: 9.4 M
Installed size: 43 M
Is this ok [y/N]:
```

---

## Client-Server Version Mismatch Examples

```bash
# Client v17, Server v18
[postgres@lab02 ~]$ psql -h 192.168.128.128
psql (17.5, server 18.0)
WARNING: psql major version 17, server major version 18.
         Some psql features might not work.
Type "help" for help.

# Client v18, Server v18
[postgres@lab02 ~]$ psql -h 192.168.128.128
psql (18.0)
Type "help" for help.
```

---

## Troubleshooting: Repository Not Available

```bash
[root@lab02 ~]# dnf install postgresql18-server
CentOS Stream 9 - BaseOS                                                                               4.0 kB/s | 4.5 kB     00:01
CentOS Stream 9 - AppStream                                                                            4.4 kB/s | 4.6 kB     00:01
CentOS Stream 9 - Extras packages                                                                      4.9 kB/s | 5.2 kB     00:01
No match for argument: postgresql18-server
```

**Solution:** Install the PostgreSQL repository first:

```bash
dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-9-x86_64/pgdg-redhat-repo-latest.noarch.rpm
dnf -qy module disable postgresql
dnf install -y postgresql18-server
```
