# 03 - Caching

## 🔍 What is it?
Caching means storing frequently used data in a fast storage layer.
This helps us avoid repeated expensive operations.

## 🤔 Why do we need it?
Databases are slower and more expensive per request compared to in-memory cache.
Caching reduces response time and lowers database load.

## 🏠 Real-life analogy
Think of your study desk.
You keep your most-used books on the desk (cache), not in a far storage room (database).
This saves time every day.

## ⚙️ How does it work?
1. User requests data.
2. App checks cache first.
3. If data is found, it is a **cache hit**.
4. If not found, it is a **cache miss**.
5. On miss, app fetches from database and stores result in cache for future requests.

```mermaid
flowchart LR
    U[User Request] --> C{Cache?}
    C -->|Hit| R1[Return fast]
    C -->|Miss| DB[(Database)]
    DB --> S[Store in Cache]
    S --> R2[Return result]
```

### Cache hit vs cache miss example
- User profile for user `42` requested 100 times.
- First request: cache miss -> DB read.
- Next 99 requests: cache hit -> very fast.

### Redis vs Memcached
| Feature | Redis | Memcached |
|---|---|---|
| Data Types | Strings, lists, sets, hashes, streams | Key-value strings mostly |
| Persistence | Yes (optional disk persistence) | No (memory only) |
| Replication | Supported | Limited |
| Advanced Features | Pub/Sub, TTL, Lua scripts | Simpler cache operations |
| Best For | Rich features + caching | Very simple high-speed cache |

## 💻 Technical Example
Pseudo-code:
```pseudo
key = "user:42"
value = cache.get(key)

if value is not null:
    return value  # cache hit

value = db.get_user(42)
cache.set(key, value, ttl=300)
return value
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Faster responses.
- Lower DB load and cost.
- Better user experience.

### ❌ Cons
- Stale data risk.
- Cache invalidation is hard.
- Extra infrastructure to manage.

## 🧠 When to use it?
- Read-heavy systems (news feeds, product pages).
- Expensive computations.
- Data that can be slightly stale for short time.

> 🌟 **Pro Tip:** Start by caching hot read endpoints with short TTL, then expand carefully.

## 🔗 Related concepts
- [Load Balancing](02-load-balancing.md)
- [CDN](04-cdn.md)
- [Database Indexing](../03-databases/02-database-indexing.md)
- [Design Instagram](../05-real-world-systems/02-design-instagram.md)

## 📝 Quick Revision
- Cache stores frequently used data in fast memory.
- Cache hit is fast; cache miss goes to database.
- Caching improves speed and reduces backend load.
- Redis offers richer features than Memcached.
- Watch out for stale data and invalidation strategy.

## 🎯 Interview Questions
1. **What is cache hit vs cache miss?**  
   Hit means data found in cache; miss means fallback to database.
2. **Why is cache invalidation difficult?**  
   Because data updates must sync correctly across cache and DB.
3. **Redis vs Memcached in short?**  
   Redis is feature-rich; Memcached is simpler and lightweight.
4. **Where should we cache first?**  
   Hot, read-heavy endpoints with stable data.
5. **Can cache replace database?**  
   No, cache is usually temporary and not the source of truth.
