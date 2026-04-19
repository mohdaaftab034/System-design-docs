# 01 - Vertical vs Horizontal Scaling

## 🔍 What is it?
Scaling means increasing system capacity when traffic grows.
- **Vertical scaling:** make one machine stronger (more CPU/RAM).
- **Horizontal scaling:** add more machines and share load.

## 🤔 Why do we need it?
When users increase, one server can become slow or crash.
Scaling helps us keep performance stable during growth.

## 🏠 Real-life analogy (Pizza restaurant)
Imagine your pizza shop gets very popular.

- **Vertical scaling:** buy one super oven and hire one super chef.
- **Horizontal scaling:** open multiple branches in the city.

Vertical is easy at first, but one kitchen can fail.
Horizontal is harder to manage, but can serve many more customers.

## ⚙️ How does it work?
### Vertical scaling steps
1. Stop or migrate server.
2. Upgrade CPU/RAM/storage.
3. Restart services.
4. Gain more capacity on same node.

### Horizontal scaling steps
1. Create multiple app server instances.
2. Put a load balancer in front.
3. Use shared data stores or distributed cache.
4. Monitor and auto-scale during peaks.

```mermaid
flowchart TD
    A[Users] --> B{Scaling Type}
    B --> C[Vertical: Bigger Server]
    B --> D[Horizontal: More Servers]
    D --> E[Load Balancer]
    E --> F1[App 1]
    E --> F2[App 2]
    E --> F3[App 3]
```

## 💻 Technical Example
Auto-scaling pseudo-policy:
```pseudo
if avg_cpu > 70% for 5 minutes:
    add_instance()
if avg_cpu < 30% for 10 minutes:
    remove_instance()
```

Vertical upgrade example:
```text
Old: 4 vCPU, 16 GB RAM
New: 16 vCPU, 64 GB RAM
```

## ✅ Pros and ❌ Cons
### Vertical scaling
✅ Simple architecture changes  
✅ Easier data consistency on one node  
❌ Hardware limit exists  
❌ Downtime risk during upgrade  
❌ Single point of failure

### Horizontal scaling
✅ Better fault tolerance  
✅ High growth support  
✅ Cloud-friendly and elastic  
❌ More complexity (load balancing, distributed state)  
❌ Harder debugging

## 🧠 When to use it?
- Startups early stage: vertical scaling is often enough.
- Growing or global products: move to horizontal scaling.
- Critical systems: prefer horizontal for availability.

> 🌟 **Pro Tip:** Many companies start vertical, then gradually shift to horizontal as traffic grows.

## 🔗 Related concepts
- [Load Balancing](02-load-balancing.md)
- [Caching](03-caching.md)
- [Sharding](../03-databases/03-sharding.md)
- [Replication](../03-databases/04-replication.md)

## 📝 Quick Revision
- Scaling handles traffic growth safely.
- Vertical means bigger machine; horizontal means more machines.
- Pizza shop analogy: bigger kitchen vs more branches.
- Horizontal scaling improves reliability but increases complexity.
- Most systems use both at different growth stages.

## 🎯 Interview Questions
1. **Vertical vs horizontal in one sentence?**  
   Vertical adds power to one node; horizontal adds more nodes.
2. **Why does horizontal scaling improve availability?**  
   If one node fails, others still serve traffic.
3. **What extra components are needed for horizontal scaling?**  
   Load balancer, shared state strategy, and better monitoring.
4. **When is vertical scaling still useful?**  
   Early-stage products with low-to-medium traffic.
