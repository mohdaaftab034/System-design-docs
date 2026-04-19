# 04 - Replication

## 🔍 What is it?
Replication means keeping copies of the same data on multiple database servers.
It improves availability, read scaling, and disaster recovery.

## 🤔 Why do we need it?
If one DB fails, app can go down.
With replicas, we can continue serving requests and reduce risk.

## 🏠 Real-life analogy
Think of class notes.
If only one student has notes and loses notebook, everyone suffers.
If multiple students have copies, class continues smoothly.

## ⚙️ How does it work?
### Master-Slave (Primary-Replica)
1. Writes go to master.
2. Master sends changes to replicas.
3. Replicas serve read queries.

### Master-Master (Multi-Primary)
1. Writes can happen on multiple masters.
2. Changes synchronize between masters.
3. Conflict resolution is needed if same data updates concurrently.

```mermaid
flowchart LR
    A[App Writes] --> M[(Master)]
    M --> R1[(Replica 1)]
    M --> R2[(Replica 2)]
    B[App Reads] --> R1
    B --> R2
```

Master-master quick view:
```text
Master A <--> Master B
   ^            ^
 writes       writes
```

### Sync vs Async replication
- **Synchronous:** safer consistency, higher write latency.
- **Asynchronous:** faster writes, possible replication lag.

## 💻 Technical Example
Read/write split pseudo-code:
```pseudo
if request.type == "write":
    return master.execute(request)
else:
    replica = pick_healthy_replica()
    return replica.execute(request)
```

Lag-aware read policy:
```pseudo
if user_just_wrote_data:
    read_from_master_for_5_seconds()
else:
    read_from_replica()
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- High availability.
- Better read scaling.
- Backup/disaster recovery support.

### ❌ Cons
- Replication lag issues.
- Conflict handling in master-master.
- More infrastructure and monitoring overhead.

## 🧠 When to use it?
- Need high availability.
- Heavy read traffic.
- Multi-region disaster recovery requirements.

> 🌟 **Pro Tip:** Start with master-replica. Use master-master only when you truly need multi-writer architecture.

## 🔗 Related concepts
- [Sharding](03-sharding.md)
- [CAP Theorem](05-cap-theorem.md)
- [Load Balancing](../02-scalability/02-load-balancing.md)
- [Design WhatsApp](../05-real-world-systems/03-design-whatsapp.md)

## 📝 Quick Revision
- Replication creates data copies on multiple DB nodes.
- Master-replica is simpler and common.
- Master-master supports multi-write but adds conflict complexity.
- Async replication can cause stale reads.
- Replication improves uptime and read capacity.

## 🎯 Interview Questions
1. **Why use replication?**  
   For high availability, read scalability, and failover.
2. **Master-slave vs master-master?**  
   Master-slave has single writer; master-master supports multiple writers.
3. **What is replication lag?**  
   Delay before replicas receive latest writes.
4. **How to handle read-after-write consistency?**  
   Temporarily read from master after a write.
5. **Can replication replace backups?**  
   No, replication is not a full backup strategy.
