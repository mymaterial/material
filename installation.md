# PostgreSQL Installation

## 1. Source Code Installation

### Step 1: Download Software from Internet

```bash
wget https://ftp.postgresql.org/pub/source/v17.2/postgresql-17.2.tar.gz
```

### Step 2: Extract the Software

```bash
tar -xf postgresql-17.2.tar.gz
```

### Step 3: Install Pre-requisites

```bash
dnf install make gcc readline-devel zlib-devel libicu-devel flex bison perl -y
```

### Step 4: Install the Software

```bash
cd /root/postgresql-17.2
./configure    # check if all pre-requisites are met
make           # compile all your C programs
make install   # run your C programs
```

### Step 5: Create User and Directories

```bash
useradd postgres
passwd postgres
mkdir -p /u01
chown -R postgres:postgres /u01
```

### Step 6: Initialize and Start Database

```bash
su - postgres    # switch to postgres user
mkdir -p /u01/pgsql/17    # decide the location for your database files

/usr/local/pgsql/bin/initdb -D /u01/pgsql/17         # initialize new database cluster
/usr/local/pgsql/bin/pg_ctl -D /u01/pgsql/17 start   # start it
/usr/local/pgsql/bin/psql                            # login
```

---

## 2. DNF Method (Online Installation)

```bash
dnf install -y https://download.postgresql.org/pub/repos/yum/reporpms/EL-10-x86_64/pgdg-redhat-repo-latest.noarch.rpm
dnf -qy module disable postgresql
dnf install -y postgresql16-server  # download software from internet and install it
```

### Initialize and Start

```bash
su - postgres
mkdir -p /u01/pgsql/16

/usr/pgsql-16/bin/initdb -D /u01/pgsql/16
/usr/pgsql-16/bin/pg_ctl -D /u01/pgsql/16 start
/usr/pgsql-16/bin/psql
```

---

## 3. RPM Method (Offline Installation)

### Download Required RPMs

```bash
wget https://download.postgresql.org/pub/repos/yum/14/redhat/rhel-9-x86_64/postgresql14-14.15-1PGDG.rhel9.x86_64.rpm
wget https://download.postgresql.org/pub/repos/yum/14/redhat/rhel-9-x86_64/postgresql14-libs-14.15-1PGDG.rhel9.x86_64.rpm
wget https://download.postgresql.org/pub/repos/yum/14/redhat/rhel-9-x86_64/postgresql14-server-14.15-1PGDG.rhel9.x86_64.rpm
wget https://download.postgresql.org/pub/repos/yum/14/redhat/rhel-9-x86_64/postgresql14-contrib-14.15-1PGDG.rhel9.x86_64.rpm
```

### Installation Order

1. `postgresql14-libs-14.15-1PGDG.rhel9.x86_64.rpm` - libraries
2. `postgresql14-14.15-1PGDG.rhel9.x86_64.rpm` - client packages (psql)
3. `postgresql14-server-14.15-1PGDG.rhel9.x86_64.rpm` - server packages (pg_ctl)
4. `postgresql14-contrib-14.15-1PGDG.rhel9.x86_64.rpm` - contrib modules

```bash
rpm -ivh <rpm_name>
```

### Initialize and Start

```bash
su - postgres
mkdir -p /u01/pgsql/14

/usr/pgsql-14/bin/initdb -D /u01/pgsql/14
/usr/pgsql-14/bin/pg_ctl -D /u01/pgsql/14 start
/usr/pgsql-14/bin/psql
```

---

## How to Install Extensions (contrib module)

**Error:** `DETAIL: Could not open extension control file`

### Source Code Method

```bash
cd /root/postgresql-17.2/contrib
make
make install
```

### DNF Method

```bash
dnf install postgresql16-contrib
```

### RPM Method

```bash
rpm -ivh <contrib package>
```

---

## Install Third Party Extension

```bash
dnf install pg_repack_16
```

or

```bash
rpm -ivh <downloaded rpm>
```

### From Source

```bash
export PATH=/usr/local/pgsql/bin/:$PATH  # path can be postgres install location
```

1. Download extension software from internet
2. `make && make install` (see installation instructions in documentation)

---

## Multiple Versions

To run multiple PostgreSQL versions, change the port:

```bash
cd /u01/pgsql/17
vi postgresql.conf
# Set: port=5433
```

---

## Bash Profile / Client vs Server Software

```bash
v17: /usr/local//pgsql/bin/psql
v16: /usr/pgsql-16/bin/psql
```

### Example: Client-Server Version Mismatch

```bash
[postgres@lab01 162]$ /usr/local//pgsql/bin/psql -p 5432
psql (17.2, server 16.6)
Type "help" for help.

postgres=#
```

```bash
[postgres@lab01 162]$ /usr/pgsql-16/bin/psql -p 5432
psql (16.6)
Type "help" for help.

postgres=#
```

```bash
[postgres@lab01 162]$ /usr/pgsql-14/bin/psql -p 5432
psql (14.15, server 16.6)
WARNING: psql major version 14, server major version 16.
         Some psql features might not work.
Type "help" for help.

postgres=#
```

---

## Uninstallation

### Source Code Method

```bash
cd /root/postgresql-17.2/contrib
make clean
cd ../
make clean
```

### RPM/DNF Method

```bash
dnf remove postgresql15*
```

---

## Root Approach (systemd)

```bash
/usr/pgsql-16/bin/postgresql-16-setup initdb
systemctl enable postgresql-16
systemctl start postgresql-16
```

---

## Important Notes

- PostgreSQL comes up with **3 databases** in database cluster by default
- You use command `/usr/local/pgsql/bin/initdb -D /u01/pgsql/17` to initialize or create that database cluster
- You use `/usr/local/pgsql/bin/pg_ctl -D /u01/pgsql/17 start` to start database cluster, which means you are starting all databases inside it

---

## Possible Error Messages (If Pre-requisites Not Installed)

```
configure: error: no acceptable C compiler found in $PATH
configure: error: ICU library not found
configure: error: bison not found
configure: error: flex not found
configure: error: readline library not found
configure: error: zlib library not found
```

---

## Alternate Setup Example

```bash
adduser postgres
mkdir -p /usr/local/pgsql/data
chown postgres /usr/local/pgsql/data
su - postgres
/usr/local/pgsql/bin/initdb -D /usr/local/pgsql/data
/usr/local/pgsql/bin/pg_ctl -D /usr/local/pgsql/data -l logfile start
/usr/local/pgsql/bin/createdb test
/usr/local/pgsql/bin/psql test
```
