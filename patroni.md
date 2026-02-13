# Patroni - PostgreSQL High Availability

## Reference

Comprehensive guide for setting up PostgreSQL 17 HA with Patroni:

**URL:** https://postgreshelp.com/postgresql-17-ha-with-patroni/

---

## What is Patroni?

Patroni is a template for high availability (HA) PostgreSQL solutions using Python.

### Key Features

- **Automatic Failover:** Promotes replica when primary fails
- **Distributed Configuration:** Uses etcd, Consul, or Zookeeper
- **REST API:** For monitoring and control
- **Customizable:** YAML-based configuration
- **Watchdog Support:** Prevents split-brain scenarios

---

## Resources

For detailed installation and configuration, refer to the guide above which covers:

1. **Prerequisites:** Python, etcd setup
2. **Installation:** Patroni installation on all nodes
3. **Configuration:** YAML configuration files
4. **Bootstrap:** Initializing the cluster
5. **Verification:** Testing failover
6. **Maintenance:** Switchover procedures

---

## Quick Reference

### Common Patroni Commands

```bash
# Check cluster status
patronictl -c /etc/patroni/patroni.yml list

# Switchover (planned failover)
patronictl -c /etc/patroni/patroni.yml switchover

# Reload configuration
patronictl -c /etc/patroni/patroni.yml reload

# Restart a member
patronictl -c /etc/patroni/patroni.yml restart <cluster-name> <member-name>
```

---

## See Also

- [switchover-failover-pgpool.md](switchover-failover-pgpool.md) for switchover procedures
- [Backup and Recovery.txt](Backup and Recovery.txt) for backup strategies in HA environments
- PostgreSQL Official Documentation on Replication

---

**Note:** For complete step-by-step setup instructions, please refer to the URL above.
