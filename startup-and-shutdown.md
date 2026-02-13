# Startup and Shutdown Modes

## Shutdown Modes

PostgreSQL supports three shutdown modes:

| Mode | Behavior |
|------|----------|
| **smart** | Quit after all clients have disconnected |
| **fast** | Quit directly, with proper shutdown (default) |
| **immediate** | Quit without complete shutdown; will lead to recovery on restart |

---

## Shutdown Mode: FAST (Default)

### Process

1. **Stop accepting connections/commands**
2. **Rollback uncommitted transactions**
   - Example: Transactions 50-54 are rolled back
3. **Checkpoint**
   - Ensure all committed data (up to transaction 49) is written to disk
4. **Shutdown**

### Result
- During the next startup, **no crash recovery needed**
- Clean shutdown
- All committed data is safely on disk

---

## Shutdown Mode: IMMEDIATE

### Process

1. **Crash the system** (abrupt termination)
2. **No checkpoint performed**
3. **Uncommitted and some committed data may be in memory**

### Recovery on Restart

- Copy transactions 48, 49 (and any others in WAL) to datafile
- Then open database
- **Crash recovery will be performed** automatically

---

## Usage

### Shutdown Commands

```bash
# Smart shutdown (wait for all clients to disconnect)
pg_ctl stop -D /path/to/data -m smart

# Fast shutdown (default - recommended)
pg_ctl stop -D /path/to/data -m fast
# or simply:
pg_ctl stop -D /path/to/data

# Immediate shutdown (emergency only)
pg_ctl stop -D /path/to/data -m immediate
```

---

## When to Use Each Mode

### Smart
- **Use when:** Planned maintenance, no urgency
- **Pros:** Allows active sessions to complete
- **Cons:** May wait indefinitely if clients don't disconnect

### Fast (Default)
- **Use when:** Normal shutdowns, restarts
- **Pros:** Clean shutdown, no recovery needed
- **Cons:** Active sessions are terminated

### Immediate
- **Use when:** Emergency situations only
- **Pros:** Fastest shutdown
- **Cons:** Requires crash recovery on restart, potential for data loss of uncommitted transactions

---

## Best Practices

✅ **Use FAST mode** for regular shutdowns
✅ **Use SMART mode** when you can wait for sessions to complete
⚠️ **Use IMMEDIATE mode** only in emergencies
✅ Always check logs after IMMEDIATE shutdown and restart
