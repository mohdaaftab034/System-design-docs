# 04 - CDN (Content Delivery Network)

## 🔍 What is it?
A CDN is a global network of servers that stores copies of static content closer to users.
It reduces distance between users and content.

## 🤔 Why do we need it?
If all users fetch images/videos from one central server, distant users face high latency.
CDN improves speed and reduces load on origin servers.

## 🏠 Real-life analogy
Think of a popular book sold from one warehouse.
Delivery is slow for far cities. So we place local mini-warehouses in many cities.
Customers get faster delivery from nearest warehouse.

## ⚙️ How does it work?
1. User requests static asset (image, CSS, JS, video segment).
2. Request goes to nearest CDN edge location.
3. If asset is cached at edge, return immediately.
4. If not cached, edge fetches from origin server.
5. Edge stores it and serves user.
6. Future nearby users get faster responses.

```mermaid
flowchart LR
    U[User in India] --> E1[CDN Edge: Mumbai]
    U2[User in Brazil] --> E2[CDN Edge: Sao Paulo]
    E1 --> O[Origin Server: US]
    E2 --> O
```

### Netflix-style example
Netflix serves video worldwide.
Instead of streaming all content from one data center, it places content on many edge servers globally.
So when you watch in your country, much data comes from a nearby edge, reducing buffering.

## 💻 Technical Example
Cache-control headers:
```http
Cache-Control: public, max-age=3600
ETag: "img-v3-abc123"
```

Meaning:
- Browser/CDN can cache for 1 hour.
- `ETag` helps validate if file changed.

Pseudo-flow:
```pseudo
if edge_cache.has(asset_key):
    return edge_cache.get(asset_key)
else:
    asset = origin.fetch(asset_key)
    edge_cache.set(asset_key, asset, ttl=3600)
    return asset
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Faster content delivery globally.
- Lower origin server bandwidth and load.
- Better availability during traffic spikes.

### ❌ Cons
- Added complexity in cache invalidation.
- Dynamic personalized content is harder to cache.
- Extra cost for CDN providers.

## 🧠 When to use it?
- Global user base.
- Heavy static assets (images, JS, CSS, videos).
- Need lower latency and higher availability.

> 🌟 **Pro Tip:** Use CDN for static content first. Keep dynamic API responses on backend unless safe caching rules are defined.

## 🔗 Related concepts
- [Caching](03-caching.md)
- [Load Balancing](02-load-balancing.md)
- [Networking Basics](../01-fundamentals/03-networking-basics.md)
- [Design YouTube](../05-real-world-systems/04-design-youtube.md)

## 📝 Quick Revision
- CDN stores content closer to users.
- It reduces latency and origin load.
- Edge cache hit is fast; miss fetches from origin.
- Great for static assets and video delivery.
- Netflix-style global delivery relies heavily on CDN.

## 🎯 Interview Questions
1. **What is a CDN in one line?**  
   A distributed network that serves cached content from nearby edge servers.
2. **What kind of content is best for CDN?**  
   Static assets like images, CSS, JS, and video chunks.
3. **What is cache invalidation in CDN?**  
   Removing/updating stale content across edge nodes.
4. **Does CDN replace backend servers?**  
   No, it complements them by offloading static delivery.
