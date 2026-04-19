# 05 - CAP Theorem

## 🔍 What is it?
CAP theorem says distributed systems can guarantee only two of these three at the same time:
- **C**onsistency
- **A**vailability
- **P**artition tolerance

## 🤔 Why do we need it?
In real networks, partitions (communication failures) can happen.
CAP helps us decide which trade-off is better for our product.

## 🏠 Real-life analogy
Imagine two school offices in different buildings keeping same student data.
If phone line breaks (partition), they must choose:
- Stop updates until sync (consistency first), or
- Continue serving updates separately (availability first).

## ⚙️ How does it work?
### Definitions
- **Consistency:** every read gets latest write.
- **Availability:** every request gets a response (success/failure).
- **Partition tolerance:** system keeps operating despite network split.

In distributed systems, partition tolerance is usually mandatory.
So practical choice is often between **CP** and **AP** during partition.

```mermaid
flowchart TD
    C[Consistency]
    A[Availability]
    P[Partition Tolerance]
    C --- A
    A --- P
    P --- C
```

Simple triangle view:
```text
      Consistency
        /    \
       /      \
Partition ---- Availability
   Tolerance
```

### CP vs AP examples
- **CP-oriented:** banking ledger, inventory correctness.
- **AP-oriented:** social feed counters, likes during network splits.

## 💻 Technical Example
Pseudo-choice during partition:
```pseudo
if partition_detected:
    if system_mode == "CP":
        reject_or_delay_requests_until_sync()
    else if system_mode == "AP":
        accept_requests_and_reconcile_later()
```

## ✅ Pros and ❌ Cons
### CP style
✅ Strong correctness  
✅ Easier to reason for critical data  
❌ Lower availability during partition

### AP style
✅ Better uptime and responsiveness  
✅ Good for user-facing non-critical operations  
❌ Eventual consistency complexity

## 🧠 When to use it?
- Choose **CP** for payments, banking, and strict correctness.
- Choose **AP** for feeds, analytics, and tolerant user interactions.
- Many systems mix both for different features.

> 🌟 **Pro Tip:** CAP is about behavior during partition, not normal operation.

## 🔗 Related concepts
- [Replication](04-replication.md)
- [Sharding](03-sharding.md)
- [Message Queues](../04-high-level-components/01-message-queues.md)
- [Design Uber](../05-real-world-systems/05-design-uber.md)

## 📝 Quick Revision
- CAP has Consistency, Availability, Partition tolerance.
- During partition, you typically pick CP or AP behavior.
- Partition tolerance is usually non-negotiable in distributed systems.
- CP fits strict correctness use cases.
- AP fits always-on user experience with eventual consistency.

## 🎯 Interview Questions
1. **State CAP theorem simply.**  
   In partitioned distributed systems, you can strongly guarantee only consistency or availability, not both.
2. **Is partition tolerance optional?**  
   In real distributed networks, usually no.
3. **Give one CP example.**  
   Banking transaction ledger.
4. **Give one AP example.**  
   Social media likes/comments counters.
5. **Does CAP apply when there is no partition?**  
   CAP trade-off is mainly about partition scenarios.
