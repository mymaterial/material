# PostgreSQL DBA Training Checklist - 2025

## Mandatory

| S.No | Activity | Add your Name | Comments |
| --- | --- | --- | --- |
|  | Install prerequisites (make, gcc, readline, zlib) | True |  |
|  | Installing and initialize PostgreSQL 15 using RPMs on CentOS 8 | True | Optional |
|  | Installing and initialize PostgreSQL 15 using YUM on CentOS 8 | True |  |
|  | Installing and initialize PostgreSQL 15 using Source code on CentOS 8 | True | Optional |
|  | Initialize PostgreSQL Cluster root approach  | True |  |
|  | Initialize PostgreSQL Cluster root approach (non default location) | True |  |
|  | Install contrib modules and Create pg_buffercache extension (Source) | True | Optional |
|  | Install contrib modules and Create pg_buffercache extension (YUM) | True |  |
|  | Install contrib modules and Create pg_buffercache extension (RPM) | True | Optional |
|  | Uninstall PostgreSQL (YUM) | True |  |
|  | Uninstall PostgreSQL (RPM) | True | Optional |
|  | Uninstall PostgreSQL (SOURCE) | True | Optional |
|  | Install postgresql15-devel module using yum method | True | Try yourself |
|  |  | False |  |
|  | Starting a PostgreSQL cluster using pg_ctl  | True |  |
|  | Shutting down a PostgreSQL cluster using different shutdown modes (3 modes) | True |  |
|  | Set up bash profile and check | False |  |
|  | set up postgres password | False |  |
|  | Set up pgpassword file | False |  |
|  | Set up psqlrc with any example | False |  |
|  | Running the psql client and some psql shortcuts | True |  |
|  | Locating the Postgres configuration file | False |  |
|  | Modify pgtune parameters in configuration file | False |  |
|  | Different ways to apply parameters | False |  |
|  | Work with benchmarking tool (pgbench) | True |  |
|  | Securing client connections using the pg_hba.conf file (md5 authentication) | False |  |
|  | Creating and dropping databases | True |  |
|  | Locating a database and a table on the file system | True |  |
|  | Creating a schema in PostgreSQL | True |  |
|  | Creating tablespaces | True | Optional |
|  | Moving tables to a different tablespace | True | Optional |
|  | Creating a user in PostgreSQL | True |  |
|  | Create readonly user | True |  |
|  | Creating a group role for role-based segregation (dba and dev roles) | True |  |
|  | Auditing PostgreSQL through logging | False |  |
|  | Dropping a user in PostgreSQL | True |  |
|  | Backing up and restoring a database using pg_dump and pg_restore | True |  |
|  | Backing up and restoring one or more tables using pg_dump and pg_restore | True |  |
|  | Backing up using pg_dumpall | True |  |
|  | Parallel backup and restore using pg_dump and pg_restore | True |  |
|  | Backing up a database cluster using pg_basebackup | True |  |
|  | Set up archive logging | False |  |
|  | Restoring a backup taken using pg basebackup | False |  |
|  | Setting up streaming replication in PostgreSQL 15 | False |  |
|  | Put your archives in standby and monitor archives getting deleted automatically after applied | True | Optional |
|  | Perform failover | True |  |
|  | Perform Switchover | True |  |
|  | Setting up replication slot based - streaming replication in PostgreSQL 15 | True | Optional |
|  |  | True |  |
|  | Auditing PostgreSQL using pgaudit | False | Try yourself |
|  | Setting up slow query logging in PostgreSQL | False | Try yourself |
|  | Logging runtime execution plans in PostgreSQL using auto_explain | False | Try yourself |
|  | Logging locks, waits, and temp in PostgreSQL | True | Try yourself |
|  | Logging autovacuum and analyzing activity in PostgreSQL | False | Try yourself |
|  | Adjust logging parameters in conf file for pgbadger | False |  |
|  | Generating a pgBadger report | False |  |
|  |  | False |  |
|  | Configuring pg_stat_statements as an extension | True |  |
|  | Query analysis using pg_stat_statements | True |  |
|  | Understanding PostgreSQL Locking Mechanism | True | Try yourself |
|  | Install and Work with pgadmin | True | Try yourself |
|  | Upgrade the PostgreSQL database | False |  |
|  | Moving pg_wal to another location | True | Optional |
|  | Moving alert log to another location | True | Optional |
|  | Modifying the location of a postgresql.conf file in PostgreSQL | False | Optional |
|  | Modifying the postgresql.auto.conf file in PostgreSQL | True | Optional |
|  | Adding a cascaded streaming replica | True | Optional |
|  | Enabling synchronous streaming replication | True | Optional |
|  | Using pg_rewind to re-synchronize a demoted master | True | Optional |
|  | Setting up logical replication in PostgreSQL 15 | True |  |
|  | Set up patroni | True | Optional |
|  | Set up pgBouncer (RAC) | True | Optional |

---

## Day-to-Day

|  |
| --- |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |
|  |

---

## AWS

|  | Type | Activity |
| --- | --- | --- |
|  | Preparing environment | Create VPC using CloudFormation template |
|  |  | Create Security groups using CloudFormation template |
|  |  | Create DBSubnet Group using CloudFormation template |
|  |  | Create RDS Oracle using CloudFormation template |
|  |  | Create Aurora PostgreSQL using CloudFormation template |
|  |  | Add aurora read replica to aurora using CloudFormation template |
|  | Parameter groups | Create cluster parameter group |
|  |  | Create instance parameter group |
|  |  | Modify a parameter in cluster parameter group |
|  |  | Apply cluster parameter group and instance parameter group to cluster |
|  |  | Reboot the cluster (instance) |
|  | Preparing EC2 | Create keypairs (download .ppk) |
|  |  | Create EC2 instance |
|  |  | Login to EC2 instance and Configure AWSCLI |
|  |  | Install and Setup environment (aws configure) |
|  |  | Install Oracle 19c client |
|  |  | Install PostgreSQL |
|  | DMS | Load hr schema to Oracle RDS |
|  |  | Prepare hr schema and RDS instance for CDC |
|  |  | Use SCT to migrate the metadata from RDS oracle to Aurora PostgreSQL |
|  |  | Create DB subnet groups in DMS page |
|  |  | Create Replication instance |
|  |  | Create source and target endpoints |
|  |  | Create task and ensure the replication is working |
|  |  | Create and verify oracle_fdw extension |
|  | Monitoring | Create IAM user and login to cluster with IAM user |
|  |  | Cloudwatch - walkthrough |
|  |  | Enable CloudWatch enhanced monitoring and see the difference |
|  |  | Enable performance insights - Walkthrough |
|  | Activity | Vertical scaling - Increase instance class |
|  |  | horizontal scaling - See read replica auto added on workload |
|  |  | Perform failover |
|  |  | Enable cluster cache management |
|  | Backup and Recovery | Take snapshot |
|  |  | Restore snapshot |
|  |  | Perform point in time recovery |

---

## Sheet6

| Course Topic | Duration | Content | Part of which course |
| --- | --- | --- | --- |
| SQL Language | 3 Days | Click here | 2.0 |
| Linux for PostgreSQL DBAs | 2 Days | Click here | 2.0 |
| PostgreSQL + AWS Aurora Course Content | 5 Weeks | Click here | 1&2 |
| AWS Aurora PostgreSQL with Additional PostgreSQL Tools | 1 Week | Click here | 1.0 |
| Shell Scripting for PostgreSQL DBAs | 2 Days | Click here | 2* |
| Python scripting for PostgreSQL DBAs | 2 Days | Click here | 2* |
| Interview/Resume Preparation | 1 Week |  | 2.0 |

---

