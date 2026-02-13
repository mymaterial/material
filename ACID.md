# ACID Properties

## SQL and ACID

1. **SQL**
2. **ACID**

---

## Atomicity

- Irrespective of number of statements in your transaction, treat it as single unit
- PostgreSQL achieves this with the help of transaction blocks (begin/end)

```sql
begin;
update emp set sal=sal-200 where id=1;
update emp set sal=sal+200 where id=2;
end;
```

---

## Consistency

- Before/After your transaction, your database should be consistent

---

## Isolation

- Reads and Writes should not interfere with each other / Reads should see consistent past image
- **MVCC** (Multi-Version Concurrency Control)
- Oracle achieves it with concept of Undo tablespace

---

## Durability

- At any cost, my data should be safe
- **WAL/Transaction logs**
- Oracle achieves it with concept of Redo logs
