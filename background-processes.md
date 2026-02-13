# PostgreSQL Background Processes

## Main Postmaster Process

```bash
/usr/pgsql-18/bin/postgres -D /u01/pgsql/data/
```

**Responsibilities:**
- Connection establishment (listener activity)
- Take care of other background processes (pmon)
- Instance recovery (smon)

---

## postgres: walwriter

- Writes information from WAL buffers to WAL files
- Writes on every commit

---

## postgres: background writer

- Writes information from shared buffers to data files
- Runs 24x7 with configured delay

**Parameters:**
```ini
bgwriter_delay = 200ms           # runs every 200ms
bgwriter_lru_maxpages = 100      # writes 100 blocks at a time
```

---

## postgres: checkpointer

- Ensures your dirty buffers/shared buffers data is written to datafiles

**Parameters:**
```ini
checkpoint_timeout = 5min        # crosschecks/occurs every 5 min
```

---

## postgres: logger

- Writes events happening in database to alert log file

### Logging Configuration

#### Where to Log?

```ini
# REPORTING AND LOGGING

# Where to Log - Where do you want your alert log to go?
log_destination = 'stderr'
logging_collector = on
log_directory = 'log'  # or log_directory = '/u01/mylogs'
log_filename = 'postgresql-%a.log'
# Alternatives:
# log_filename = 'postgresql-%d-%m-%y.log'
# log_filename = 'alert_mypostgres.log'
```

#### When to Log? - How much information you want?

```ini
#log_min_messages = warning       # values in order of decreasing detail:
                                  #   debug5
                                  #   debug4
                                  #   debug3
                                  #   debug2
                                  #   debug1
                                  #   info
                                  #   notice
                                  #   warning
                                  #   error
                                  #   log
                                  #   fatal
                                  #   panic
```

#### What to Log? - What kind of information you want?

```ini
#log_checkpoints = on
#log_connections = off
#log_disconnections = off
#log_duration = off
```

---

## postgres: autovacuum launcher

Handles automatic vacuum operations (See `autovacuum.md` for details)

---

## postgres: io worker processes

```
postgres: io worker 0
postgres: io worker 1
postgres: io worker 2
```

Handles asynchronous I/O operations.
