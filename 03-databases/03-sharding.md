# 03 - Sharding

## 🔍 What is it?
Sharding means splitting one large database into smaller pieces called shards.
Each shard stores part of the data.

## 🤔 Why do we need it?
A single DB server has limits.
When data and traffic become huge, sharding helps distribute load and storage.

## 🏠 Real-life analogy
Think of a giant library.
Instead of one room with all books, books are split across many rooms.
Each room handles a subset, so crowd and search time are reduced.

## ⚙️ How does it work?
1. Choose a shard key (for example, user_id).
2. Apply a strategy to decide where each record goes.
3. Route reads/writes to correct shard.
4. Aggregate results across shards if needed.

### Sharding strategies
1. **Range-based sharding**  
   Example: users `1-1M` in shard A, `1M+1-2M` in shard B.
2. **Hash-based sharding**  
   Example: `hash(user_id) % N` picks shard.
3. **Directory-based sharding**  
   A lookup service maps key to shard.

```mermaid
flowchart LR
    A[App] --> R[Shard Router]
    R --> S1[(Shard 1)]
    R --> S2[(Shard 2)]
    R --> S3[(Shard 3)]
```

## 💻 Technical Example
Hash routing pseudo-code:
```pseudo
function get_shard(user_id, shard_count):
    return hash(user_id) % shard_count
```

Directory routing pseudo-code:
```pseudo
shard_id = shard_directory.lookup(user_id)
query(shard_id, sql)
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Handles very large data volume.
- Improves write and read scalability.
- Reduces pressure on single machine.

### ❌ Cons
- More complex queries (cross-shard joins).
- Rebalancing shards can be hard.
- Operational complexity increases.

## 🧠 When to use it?
- Data size and throughput exceed single DB limits.
- Growth trend is steep and predictable.
- Team can manage higher operational complexity.

> 🌟 **Pro Tip:** Choose shard key carefully. A bad key causes hotspot shards and poor balance.

## 🔗 Related concepts
- [Replication](04-replication.md)
- [CAP Theorem](05-cap-theorem.md)
- [Consistent Hashing](../04-high-level-components/05-consistent-hashing.md)
- [Design Uber](../05-real-world-systems/05-design-uber.md)

## 📝 Quick Revision
- Sharding splits data across multiple DBs.
- Common strategies are range, hash, and directory.
- It improves scalability but adds complexity.
- Shard key quality is critical.
- Cross-shard operations are the main challenge.

## 🎯 Interview Questions
1. **What is sharding?**  
   Splitting a large database into multiple smaller shards.
2. **Range vs hash sharding?**  
   Range is simple but can hotspot; hash balances better.
3. **What is a shard key?**  
   A field used to decide shard placement.
4. **Biggest risk in sharding?**  
   Uneven data distribution and complex cross-shard queries.
5. **When should we avoid sharding?**  
   When data size is still manageable on one well-tuned DB.
