# 02 - Design Instagram

## 🔍 What is it?
Instagram is a social media system where users upload photos/videos, follow people, and view personalized feeds.
In system design terms, it is a large read-heavy platform with media storage, feed ranking, and real-time interactions.

## 🤔 Why do we need it?
This design teaches how to handle:
- Huge media files (images/videos)
- Massive read traffic (feed scrolling)
- Fan-out challenges (celebrity accounts)
- Fast user experience with global users

## 🏠 Real-life analogy
Think of a newspaper printing and delivery network:
- Reporters create stories (users post media).
- Printing press stores and formats content.
- Distribution team delivers papers to neighborhoods (feed delivery).
- Popular stories appear in many homes quickly (viral content fan-out).

## ⚙️ How does it work?
High-level flow:
1. User uploads media.
2. Media is stored in object storage and processed into multiple sizes.
3. Metadata goes to database.
4. Followers should see post in feed.
5. Feed service fetches ranked posts when user opens app.
6. CDN serves media quickly near the user.

```mermaid
flowchart TD
    U[User App] --> AG[API Gateway]
    AG --> PS[Post Service]
    PS --> MQ[(Queue)]
    PS --> DB[(Metadata DB)]
    MQ --> MP[Media Processor]
    MP --> OBJ[(Object Storage)]
    U --> FS[Feed Service]
    FS --> FC[(Feed Cache)]
    FS --> DB
    U --> CDN[CDN]
    CDN --> OBJ
```

## 💻 Technical Example
Upload API:
```http
POST /api/v1/posts
Content-Type: multipart/form-data
```

Feed read pseudo-code:
```pseudo
function get_feed(user_id, cursor):
    posts = feed_cache.get(user_id, cursor)
    if posts:
        return posts
    candidate_ids = timeline_store.fetch(user_id, cursor, limit=100)
    ranked = ranker.rank(user_id, candidate_ids)
    feed_cache.set(user_id, cursor, ranked, ttl=60)
    return ranked
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Highly engaging product with strong read optimization opportunities.
- CDN and caching can reduce latency dramatically.
- Async media processing keeps upload path stable.

### ❌ Cons
- Feed generation at scale is complex.
- Celebrity fan-out can overload systems.
- Media storage and bandwidth costs are very high.

## 🧠 When to use it?
Design patterns here are useful for media-heavy social apps.

## 🔗 Related concepts
- [Caching](../02-scalability/03-caching.md)
- [CDN](../02-scalability/04-cdn.md)
- [Message Queues](../04-high-level-components/01-message-queues.md)
- [Sharding](../03-databases/03-sharding.md)

---

## 1. 📌 Requirements
### Functional Requirements
- User signup/login.
- Follow/unfollow users.
- Upload photos/videos with captions.
- View home feed.
- Like/comment on posts.
- Search users and hashtags.
- Notifications for likes/comments/follows.

### Non-Functional Requirements
- High availability (24/7 global usage).
- Feed latency should feel instant (< 200 ms for first items).
- Durable media storage.
- Scalable read-heavy architecture.
- Strong security and privacy controls.

## 2. 📊 Capacity Estimation
Assumptions for rough sizing:
- Daily active users: 200M.
- Average 2 uploads/user/day for active uploaders (say 20M uploaders).
- Daily new posts: 40M.
- Average image size: 1 MB after compression.

Storage (images only rough):
- 40M * 1 MB/day = 40 TB/day.
- Per year: ~14.6 PB raw.

Traffic is strongly read-heavy and media delivery dominates bandwidth cost.

## 3. 🏗️ High-Level Design
Main services:
- Auth Service
- User Graph Service (followers/following)
- Post Service
- Media Service (upload + processing)
- Feed Service
- Interaction Service (like/comment)
- Notification Service
- Search Service

Data stores:
- Relational DB for strong consistency metadata.
- NoSQL timeline store for feed pointers.
- Redis cache for feed and hot profiles.
- Object storage for media.
- Kafka for event streaming.

```mermaid
flowchart LR
    APP[Mobile App] --> GW[API Gateway]
    GW --> AUTH[Auth]
    GW --> POST[Post Service]
    GW --> FEED[Feed Service]
    GW --> INT[Like/Comment Service]
    POST --> K[(Kafka)]
    POST --> META[(Post Metadata DB)]
    K --> FAN[FAN-OUT Workers]
    FAN --> TL[(Timeline Store)]
    FEED --> TL
    FEED --> R[(Redis)]
    POST --> OBJ[(Object Storage)]
    APP --> CDN[CDN]
    CDN --> OBJ
```

## 4. 🔬 Deep Dive Into Components
### A) Upload Pipeline
1. Client requests pre-signed upload URL.
2. Client uploads media directly to object storage.
3. Post service saves metadata and emits event.
4. Worker creates thumbnails and different resolutions.
5. CDN cache warms naturally as users view content.

Why this pattern?
- App server does not carry heavy file traffic.
- Upload is safer and scalable.

### B) Feed Generation Strategy
Two classic choices:
- **Fan-out on write:** push post IDs to follower timelines when post is created.
- **Fan-out on read:** compute feed when user opens app.

Hybrid approach:
- Normal users: fan-out on write.
- Celebrities: fan-out on read.

### C) Ranking
Simple ranking can combine:
- Recency score
- Engagement score (likes/comments/saves)
- Relationship score


### D) Caching
Cache layers:
- User profile cache
- Feed page cache for first N items
- Post metadata cache

Use short TTL for feed because freshness matters.

## 5. 🗄️ Database Schema
Relational core (simplified):
```sql
CREATE TABLE users (
  id BIGINT PRIMARY KEY,
  username VARCHAR(64) UNIQUE,
  created_at TIMESTAMP NOT NULL
);

CREATE TABLE posts (
  id BIGINT PRIMARY KEY,
  user_id BIGINT NOT NULL,
  caption TEXT,
  media_url TEXT NOT NULL,
  media_type VARCHAR(16) NOT NULL,
  created_at TIMESTAMP NOT NULL
);

CREATE TABLE follows (
  follower_id BIGINT NOT NULL,
  followee_id BIGINT NOT NULL,
  created_at TIMESTAMP NOT NULL,
  PRIMARY KEY (follower_id, followee_id)
);

CREATE TABLE likes (
  user_id BIGINT NOT NULL,
  post_id BIGINT NOT NULL,
  created_at TIMESTAMP NOT NULL,
  PRIMARY KEY (user_id, post_id)
);
```

Timeline store (NoSQL style):
```text
Key: user_id
Value: ordered list of post_ids + score + timestamp
```

## 6. 🔌 API Design
### Create Post
```http
POST /api/v1/posts
Body: { "caption": "Sunset", "media_ref": "obj://bucket/key" }
```

### Get Feed
```http
GET /api/v1/feed?cursor=abc&limit=20
```

### Like Post
```http
POST /api/v1/posts/{postId}/likes
```

### Follow User
```http
POST /api/v1/users/{userId}/follow
```

## 7. ⚠️ Edge Cases and Bottlenecks
- Celebrity posts produce huge fan-out spikes.
  Fix: hybrid fan-out strategy.
- Viral content causes hot partitions.
  Fix: partition timelines, cache aggressively.
- Slow media processing queue during peak uploads.
  Fix: autoscale workers and prioritize small tasks.

## 8. 🧱 Final Architecture Diagram
```mermaid
flowchart TD
    User --> App[Mobile App]
    App --> Edge[CDN + WAF]
    Edge --> GW[API Gateway]
    GW --> Auth[Auth Service]
    GW --> Post[Post Service]
    GW --> Feed[Feed Service]
    GW --> Social[Graph Service]
    GW --> Notify[Notification Service]

    Post --> Obj[(Object Storage)]
    Post --> Meta[(SQL Metadata DB)]
    Post --> Ev[(Event Bus)]
    Ev --> Fanout[Timeline Fanout Workers]
    Fanout --> TL[(Timeline Store)]
    Feed --> TL
    Feed --> Redis[(Redis Cache)]

    Notify --> Push[Push Provider]
    Edge --> Obj
```

> 🌟 **Fun Fact:** In large social apps, the biggest infrastructure cost is usually media storage + media delivery bandwidth, not just compute.

## 📝 Quick Revision
- Instagram design is read-heavy with huge media delivery needs.
- Use object storage + CDN for media.
- Feed can be fan-out on write, read, or hybrid.
- Queue-based async processing keeps uploads stable.
- Caching and partitioning are key for scale.

## 🎯 Interview Questions
1. **Fan-out on write vs fan-out on read?**  
   Write gives fast reads but heavy write amplification; read reduces write cost but increases read-time compute.
2. **Why direct upload to object storage?**  
   It removes heavy file transfer from app servers and scales better.
3. **How do you handle celebrity accounts?**  
   Use fan-out on read or hybrid feed strategy.
4. **Why is CDN critical here?**  
   It reduces latency and offloads origin bandwidth for global media delivery.
