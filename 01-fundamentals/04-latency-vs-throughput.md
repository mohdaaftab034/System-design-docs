# 04 - Latency vs Throughput

## 🔍 What is it?
- **Latency** is how long one request takes from start to finish.
- **Throughput** is how many requests a system can handle in a given time.

## 🤔 Why do we need it?
Users feel latency directly (“Why is this page slow?”).
Businesses care about throughput (“Can we serve 100,000 users at once?”).
Good systems balance both.

## 🏠 Real-life analogy
Imagine a highway:
- **Latency** is how long one car takes to reach destination.
- **Throughput** is how many cars pass per minute.
A highway can have low latency at night and high latency during traffic jams.

## ⚙️ How does it work?
Latency includes many small delays:
1. DNS lookup time.
2. Network travel time.
3. Server processing time.
4. Database query time.
5. Response travel back to client.

Throughput depends on:
1. Number of servers.
2. CPU/memory/disk/network capacity.
3. Efficient software and caching.
4. Queueing and concurrency model.

### Relationship
- Lower latency can improve user experience.
- Higher throughput can support more users.
- Sometimes improving one can hurt the other.

```mermaid
flowchart LR
    A[Request In] --> B[Queue]
    B --> C[App Server]
    C --> D[Database]
    D --> C
    C --> E[Response Out]

    F[Latency = total time from A to E]
    G[Throughput = requests served per second]
```

## 💻 Technical Example
Suppose:
- 1 request takes 200 ms on average.
- System serves 500 requests per second.

Then:
- Latency = 200 ms
- Throughput = 500 RPS

Pseudo-metrics collection:
```pseudo
start = now()
process_request()
latency_ms = now() - start
metrics.observe("request_latency_ms", latency_ms)
metrics.increment("requests_total")
```

### Practical optimizations
- Reduce latency: use CDN, cache, DB indexes, avoid chatty APIs.
- Increase throughput: add instances, async processing, load balancing.

## ✅ Pros and ❌ Cons
### ✅ Pros of latency focus
- Better user experience.
- Faster page load and retention.

### ❌ Cons of only latency focus
- Can become expensive (over-optimization).
- May ignore system capacity limits.

### ✅ Pros of throughput focus
- Supports growth and peak traffic.
- Better infrastructure utilization.

### ❌ Cons of only throughput focus
- Individual requests may still feel slow.
- User satisfaction can drop.

## 🧠 When to use it?
- Consumer apps (shopping, social media): optimize both.
- Real-time apps (chat, gaming): prioritize low latency.
- Batch analytics: prioritize throughput.

## 🔗 Related concepts
- [Load Balancing](../02-scalability/02-load-balancing.md)
- [Caching](../02-scalability/03-caching.md)
- [CDN](../02-scalability/04-cdn.md)
- [Rate Limiting](../04-high-level-components/04-rate-limiting.md)

## 📝 Quick Revision
- Latency is per-request delay; throughput is system capacity over time.
- Users notice latency first.
- Businesses feel throughput limits during spikes.
- You should monitor both metrics continuously.
- Great design finds a practical balance, not a perfect number.

## 🎯 Interview Questions
1. **Define latency and throughput.**  
   Latency is request time; throughput is requests handled per unit time.
2. **Can throughput be high while latency is poor?**  
   Yes, if many requests are processed but each takes long.
3. **How do we reduce latency quickly?**  
   Add caching, optimize DB queries, and use CDN.
4. **How do we increase throughput?**  
   Scale horizontally, use queues, and improve concurrency.
