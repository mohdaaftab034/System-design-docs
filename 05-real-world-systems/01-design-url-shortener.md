# 01 - Design URL Shortener

## 🔍 What is it?
A URL shortener converts a long URL into a short and easy link, like turning a huge sentence into a tiny code.
When users open the short link, the system redirects them to the original long URL.

## 🤔 Why do we need it?
Long URLs are hard to share in chat, email, and social media posts.
Short links also allow click analytics, expiration rules, and custom aliases.

## 🏠 Real-life analogy
Think of cloakroom tokens at an event.
You give your coat (long URL), and you receive a small token (short code).
Later, the token gets your exact coat back.

## ⚙️ How does it work?
1. User sends long URL to shortener service.
2. Service validates URL.
3. Service generates unique short code.
4. Service stores mapping: short code -> long URL.
5. Service returns short link.
6. On short link open, service looks up mapping and redirects.

```mermaid
flowchart LR
    U[User] --> A[URL Shortener API]
    A --> D[(URL Database)]
    A --> C[(Cache)]
    U --> R[GET short URL]
    R --> C
    C --> D
    R --> O[301/302 Redirect to Long URL]
```

## 💻 Technical Example
Create short URL (pseudo-code):
```pseudo
POST /api/v1/urls
input: { long_url: "https://example.com/very/long/path" }

id = id_generator.next_id()
code = base62_encode(id)
db.insert(code, long_url, created_at, expires_at)
return "https://sho.rt/" + code
```

Redirect flow:
```pseudo
GET /{code}
url = cache.get(code)
if not url:
    url = db.find(code)
    cache.set(code, url, ttl=3600)
if not url:
    return 404
return 302 Location: url
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Easy sharing.
- Click tracking and analytics.
- Better user experience in mobile chats.

### ❌ Cons
- Abuse risk (spam/phishing links).
- Hot keys can overload a single node.
- Redirection adds one extra network step.

## 🧠 When to use it?
- Marketing campaigns.
- Social media sharing.
- Products needing analytics and custom branded links.

## 🔗 Related concepts
- [Caching](../02-scalability/03-caching.md)
- [Load Balancing](../02-scalability/02-load-balancing.md)
- [Consistent Hashing](../04-high-level-components/05-consistent-hashing.md)
- [Rate Limiting](../04-high-level-components/04-rate-limiting.md)

---

## 1. 📌 Requirements
### Functional Requirements
- Create short URL from long URL.
- Redirect short URL to original URL.
- Optional custom alias (`/my-campaign`).
- Optional link expiration.
- Basic analytics: click count, timestamp, country/device (optional).

### Non-Functional Requirements
- Very high read traffic (redirects are much more than writes).
- Low latency redirection (target: < 50 ms server-side for cache hit).
- High availability.
- Durable mapping storage.
- Abuse prevention.

## 2. 📊 Capacity Estimation
Assume:
- 100 million new short links per month.
- Read:Write ratio = 100:1.
- Average 10k writes/sec peak bursts, 1M+ reads/sec possible globally.

Storage estimate:
- Per record (rough): code(8B) + long URL(300B avg) + metadata(100B) ~ 408B.
- Monthly storage: $100,000,000 * 408 \approx 40.8$ GB raw.
- With indexes + replication + overhead, practical monthly could be 2-3x.

Bandwidth:
- Redirect response is small, but request volume is huge.
- CDN + edge caching can reduce origin load for hot links.

## 3. 🏗️ High-Level Design
Main components:
- API service for create/read.
- ID generator (Snowflake or DB sequence).
- Base62 encoder.
- Cache (Redis) for hot short codes.
- Primary DB (SQL/NoSQL key-value style).
- Analytics pipeline (queue + workers + OLAP store).
- Abuse detection service.

```mermaid
flowchart TD
    Client --> LB[Load Balancer]
    LB --> API[URL API Service]
    API --> ID[ID Generator]
    API --> CACHE[(Redis Cache)]
    API --> DB[(URL Mapping DB)]
    API --> MQ[(Event Queue)]
    MQ --> W[Analytics Worker]
    W --> OLAP[(Analytics Store)]
```

## 4. 🔬 Deep Dive Into Components
### Short code generation
- Use numeric unique ID then convert to Base62.
- Base62 uses `a-zA-Z0-9`, creating compact links.
- Example: `125 -> cb` (illustrative).

### DB choice
- Key-value access pattern is dominant (`code -> longURL`).
- SQL with proper index or NoSQL key-value can both work.
- For strict custom alias uniqueness, SQL unique constraints are useful.

### Caching
- Cache hot codes to reduce DB reads.
- TTL can be long for non-expiring links.
- Use negative caching for invalid codes to reduce repeated misses.

### Analytics
- Do not write analytics synchronously in redirect path.
- Publish click events to queue.
- Workers aggregate into analytics tables periodically.

### Security and abuse control
- URL reputation checks.
- Domain allow/deny lists.
- Rate limiting per IP/user/API key.
- Optional interstitial warning page for suspicious links.

## 5. 🗄️ Database Schema
```sql
CREATE TABLE short_urls (
  id BIGINT PRIMARY KEY,
  code VARCHAR(16) UNIQUE NOT NULL,
  long_url TEXT NOT NULL,
  user_id BIGINT NULL,
  custom_alias VARCHAR(64) UNIQUE NULL,
  created_at TIMESTAMP NOT NULL,
  expires_at TIMESTAMP NULL,
  is_active BOOLEAN DEFAULT TRUE
);

CREATE INDEX idx_short_urls_code ON short_urls(code);
CREATE INDEX idx_short_urls_expires_at ON short_urls(expires_at);
```

Analytics table (simplified):
```sql
CREATE TABLE click_events (
  code VARCHAR(16),
  clicked_at TIMESTAMP,
  country VARCHAR(4),
  device_type VARCHAR(16)
);
```

## 6. 🔌 API Design
### Create
```http
POST /api/v1/urls
Content-Type: application/json

{
  "long_url": "https://example.com/a/very/long/path",
  "custom_alias": "sale2026",
  "expires_at": "2026-12-31T00:00:00Z"
}
```

Response:
```json
{
  "short_url": "https://sho.rt/sale2026",
  "code": "sale2026"
}
```

### Redirect
```http
GET /{code}
```
Response:
- `302 Found` with `Location` header.
- `404 Not Found` if code missing.

### Analytics
```http
GET /api/v1/urls/{code}/stats
```

## 7. ⚠️ Edge Cases and Bottlenecks
- Code collision: enforce unique index and retry generation.
- Hot keys (viral link): cache heavily, optionally edge caching.
- DB hotspot: partition by hash(code).
- Expired links: quick check and return `410 Gone` or `404` policy.
- Abuse/spam waves: strict rate limit + bot detection.
- Redirect loops: reject short URLs pointing to own domain path.

## 8. 🧱 Final Architecture Diagram
```mermaid
flowchart LR
    U[User] --> E[Edge/CDN]
    E --> LB[Load Balancer]
    LB --> R[Redirect Service]
    R --> RC[(Redis Cache)]
    R --> DB[(Primary DB + Replicas)]
    R --> Q[(Click Event Queue)]
    Q --> AW[Analytics Workers]
    AW --> AS[(Analytics DB)]
    LB --> CW[Create URL Service]
    CW --> IDG[ID Generator]
    CW --> DB
```

> 🌟 **Pro Tip:** Keep redirect path minimal. Every extra check adds latency, so push non-critical work (analytics, enrichment) to async workers.

## 📝 Quick Revision
- URL shortener maps short code to long URL and redirects quickly.
- Reads are much higher than writes, so caching is critical.
- Base62 + unique IDs is a common short code strategy.
- Async analytics keeps redirect latency low.
- Abuse prevention and rate limiting are must-have for production.

## 🎯 Interview Questions
1. **How would you generate unique short codes at scale?**  
   Use globally unique numeric IDs (like Snowflake) and Base62 encoding, with uniqueness checks.
2. **Why is cache important in URL shortener?**  
   Redirect path is read-heavy, and cache avoids repeated DB lookups.
3. **How do you handle viral hot links?**  
   Use edge caching/CDN, Redis caching, and horizontally scaled redirect services.
4. **Where should analytics be processed?**  
   Asynchronously via message queues and worker pipelines.
5. **How do you prevent malicious usage?**  
   Domain reputation checks, throttling, blacklists, and abuse detection.
