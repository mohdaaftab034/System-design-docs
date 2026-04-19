# 05 - Consistent Hashing

## 🔍 What is it?
Consistent hashing is a way to distribute keys across servers so that adding/removing a server moves only a small portion of keys.
It is widely used in caches and distributed storage.

## 🤔 Why do we need it?
Normal modulo hashing (`hash(key) % N`) causes massive remapping when server count changes.
Consistent hashing reduces this disruption.

## 🏠 Real-life analogy
Imagine assigning students to buses arranged in a circle.
Each student sits in next available bus clockwise from their ticket number.
If one new bus is added, only nearby students move, not everyone.

## ⚙️ How does it work?
1. Create a hash ring from `0` to max hash value.
2. Place servers on ring based on hashed server IDs.
3. Hash each key and move clockwise to find owning server.
4. On server changes, only neighboring key ranges remap.

### Virtual nodes (important)
Each physical server is placed multiple times on ring as virtual nodes.
This balances data better, especially with uneven server sizes.

```mermaid
flowchart TD
    R[Hash Ring]
    R --> S1[Server A - vnodes]
    R --> S2[Server B - vnodes]
    R --> S3[Server C - vnodes]
    K[Key hash] --> N[Next clockwise vnode owner]
```

ASCII ring idea:
```text
0 ---- A1 ---- B1 ---- C1 ---- A2 ---- B2 ---- C2 ---- (wrap)
         ^ key hashes here, goes clockwise to owner
```

## 💻 Technical Example
Pseudo-code:
```pseudo
ring = sorted_list_of_virtual_nodes()

function get_server(key):
    h = hash(key)
    node = first_node_with_hash_greater_or_equal(h)
    if node is null:
        node = ring.first()
    return node.server_id
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Minimal key movement on topology change.
- Better cache hit stability during scaling.
- Works well for distributed systems.

### ❌ Cons
- More complex than simple modulo hashing.
- Needs careful virtual node tuning.
- Rebalancing and monitoring still required.

## 🧠 When to use it?
- Distributed cache clusters.
- Key-value stores.
- Systems where nodes are added/removed frequently.

> 🌟 **Pro Tip:** Use more virtual nodes for smoother load distribution, but monitor memory and metadata overhead.

## 🔗 Related concepts
- [Sharding](../03-databases/03-sharding.md)
- [Caching](../02-scalability/03-caching.md)
- [Load Balancing](../02-scalability/02-load-balancing.md)
- [Design URL Shortener](../05-real-world-systems/01-design-url-shortener.md)

## 📝 Quick Revision
- Consistent hashing maps keys to servers on a ring.
- It reduces remapping when nodes change.
- Virtual nodes improve balance.
- Useful in distributed caches and storage.
- Better stability than modulo hashing in dynamic clusters.

## 🎯 Interview Questions
1. **Why not use hash(key) % N always?**  
   Because adding/removing server remaps most keys.
2. **What does consistent hashing improve?**  
   It minimizes key movement during scaling changes.
3. **What are virtual nodes?**  
   Multiple positions of one physical server on ring for better balance.
4. **Where is it used?**  
   Distributed caches, key-value stores, partitioned systems.
5. **Main trade-off?**  
   Better stability with higher implementation complexity.
