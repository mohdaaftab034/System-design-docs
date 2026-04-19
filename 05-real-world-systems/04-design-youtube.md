# 04 - Design YouTube

## 🔍 What is it?
YouTube is a large-scale video platform for upload, processing, storage, search, recommendation, and streaming.
It must deliver smooth playback globally while handling massive media and traffic volumes.

## 🤔 Why do we need it?
This design teaches core ideas for media systems:
- Upload and transcoding pipelines
- Global content delivery with CDN
- Read-heavy scale and recommendation traffic
- Bandwidth and storage optimization

## 🏠 Real-life analogy
Think of a global movie distribution company:
- Filmmakers submit raw films.
- Studio converts films into many formats.
- Warehouses store copies.
- Local theaters receive suitable versions for local audience devices.

## ⚙️ How does it work?
1. Creator uploads a raw video.
2. System stores raw file in durable object storage.
3. Transcoding workers create multiple resolutions/bitrates.
4. Metadata, thumbnails, captions are stored.
5. CDN caches popular video chunks globally.
6. Viewer app requests playback manifest and streams chunks adaptively.

```mermaid
flowchart TD
    C[Creator] --> U[Upload Service]
    U --> OR[(Raw Object Storage)]
    U --> Q[(Transcode Queue)]
    Q --> T[Transcode Workers]
    T --> OP[(Processed Video Storage)]
    T --> M[(Metadata DB)]
    V[Viewer] --> P[Playback API]
    P --> M
    V --> CDN[CDN Edge]
    CDN --> OP
```

## 💻 Technical Example
Adaptive bitrate manifest idea:
```text
video_1080p.m3u8
video_720p.m3u8
video_480p.m3u8
video_360p.m3u8
```

Playback pseudo-flow:
```pseudo
manifest = playback_api.get_manifest(video_id)
while playing:
    bandwidth = measure_network()
    quality = select_best_quality(bandwidth)
    chunk = cdn.fetch(manifest[quality].next_chunk)
    player.append(chunk)
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- High scalability with object storage and CDN.
- Better user experience via adaptive bitrate streaming.
- Async processing pipeline isolates heavy transcoding.

### ❌ Cons
- Very high storage and transfer costs.
- Complex pipelines for encoding, thumbnails, captions, and moderation.
- Recommendation systems need large ML infrastructure.

## 🧠 When to use it?
These patterns apply to any video platform: education portals, OTT services, live replay apps, and enterprise video sharing.

## 🔗 Related concepts
- [CDN](../02-scalability/04-cdn.md)
- [Caching](../02-scalability/03-caching.md)
- [Message Queues](../04-high-level-components/01-message-queues.md)
- [Sharding](../03-databases/03-sharding.md)

---

## 1. 📌 Requirements
### Functional Requirements
- Upload videos.
- Process videos into multiple resolutions.
- Stream videos to users.
- Like/comment/subscribe.
- Search videos and channels.
- Recommendations and related videos.

### Non-Functional Requirements
- Smooth playback with low buffering.
- Global low-latency delivery.
- High durability for media.
- Availability during traffic spikes.
- Cost-efficient storage tiers.

## 2. 📊 Capacity Estimation
Assumptions:
- 1M video uploads/day.
- Average raw upload size 500 MB.
- Raw data/day: 500 PB/day (illustrative large-scale estimate for learning).

Processed variants:
- Each video may have multiple encoded versions.
- Total stored data can be multiple times raw size depending on policy.

Streaming traffic:
- If 100M users watch 30 min/day with average bitrate 2 Mbps:
- Per user/day ~ 450 MB.
- Total egress/day is enormous (tens of EB at hyperscale).

Takeaway:
- CDN and caching are absolutely required.
- Storage lifecycle rules (hot/warm/cold) are key for cost control.

## 3. 🏗️ High-Level Design
Key services:
- Upload Service
- Transcoding Service
- Metadata Service
- Playback Service
- Search/Recommendation Services
- Interaction Service

Data systems:
- Object storage for media files.
- Relational/NoSQL for metadata.
- Search index for text queries.
- Redis for hot metadata cache.
- Event bus for async workflows.

```mermaid
flowchart LR
    Creator --> Upload[Upload API]
    Upload --> Raw[(Raw Storage)]
    Upload --> Bus[(Event Bus)]
    Bus --> Transcode[Transcode Cluster]
    Transcode --> Enc[(Encoded Storage)]
    Transcode --> Meta[(Metadata DB)]

    Viewer --> Play[Playback API]
    Play --> Meta
    Play --> Cache[(Redis Cache)]
    Viewer --> CDN[Global CDN]
    CDN --> Enc
```

## 4. 🔬 Deep Dive Into Components
### A) Upload and Ingest
- Use resumable uploads for unstable networks.
- Validate format, size, and policy rules.
- Store raw video first to avoid data loss.

### B) Transcoding Pipeline
- Triggered asynchronously through queue.
- Convert to multiple codecs and bitrates.
- Generate thumbnail sprites and preview clips.
- Produce streaming manifests (HLS/DASH).

### C) Playback and ABR
Adaptive Bitrate (ABR) player chooses quality dynamically.
If network drops, player switches to lower bitrate quickly.
This prevents buffering and improves user satisfaction.

### D) Caching Strategy
- CDN caches video chunks near users.
- App caches metadata for popular videos.
- Search cache for hot queries.

### E) Recommendations
- Event stream captures watch time, likes, skips.
- Offline + online ranking models generate recommendations.
- Candidate generation + ranking is common two-stage approach.

### F) Moderation and Safety
- Content policy scanning on upload.
- AI models detect unsafe content.
- Human review for edge cases.

## 5. 🗄️ Database Schema
Simplified metadata schema:
```sql
CREATE TABLE videos (
  id BIGINT PRIMARY KEY,
  channel_id BIGINT NOT NULL,
  title VARCHAR(255) NOT NULL,
  description TEXT,
  duration_seconds INT,
  visibility VARCHAR(16) NOT NULL,
  created_at TIMESTAMP NOT NULL
);

CREATE TABLE video_assets (
  video_id BIGINT NOT NULL,
  quality VARCHAR(16) NOT NULL,
  codec VARCHAR(16) NOT NULL,
  manifest_url TEXT NOT NULL,
  PRIMARY KEY (video_id, quality, codec)
);

CREATE TABLE subscriptions (
  subscriber_id BIGINT NOT NULL,
  channel_id BIGINT NOT NULL,
  created_at TIMESTAMP NOT NULL,
  PRIMARY KEY (subscriber_id, channel_id)
);
```

## 6. 🔌 API Design
### Upload Init
```http
POST /api/v1/videos/upload/init
```
Returns resumable upload session info.

### Publish Video
```http
POST /api/v1/videos/{videoId}/publish
```

### Get Playback Manifest
```http
GET /api/v1/videos/{videoId}/playback
```

### Search
```http
GET /api/v1/search?q=system+design&cursor=...
```

## 7. ⚠️ Edge Cases and Bottlenecks
- Transcoding backlog during upload spikes.
  Fix: autoscaling workers and priority queues.
- Viral video creates CDN cache churn.
  Fix: proactive cache warming and regional replication.
- Slow startup time on weak networks.
  Fix: small initial chunks + lower default bitrate.
- Metadata DB hotspots.
  Fix: shard by video/channel ID and cache aggressively.
- Recommendation service latency.
  Fix: pre-compute candidate sets and online lightweight ranking.

## 8. 🧱 Final Architecture Diagram
```mermaid
flowchart TD
    CreatorApp --> Edge1[API Edge + WAF]
    Edge1 --> UploadSvc[Upload Service]
    UploadSvc --> RawStore[(Raw Object Storage)]
    UploadSvc --> Events[(Event Bus)]
    Events --> Transcoder[Transcode Workers]
    Transcoder --> EncStore[(Encoded Video Storage)]
    Transcoder --> MetaDB[(Video Metadata DB)]
    Transcoder --> SearchIdx[(Search Index)]

    ViewerApp --> Edge2[Playback Edge]
    Edge2 --> PlaybackSvc[Playback API]
    PlaybackSvc --> MetaDB
    PlaybackSvc --> RecSvc[Recommendation Service]
    RecSvc --> FeatStore[(Feature Store)]

    ViewerApp --> CDN[Global CDN]
    CDN --> EncStore
```

> 🌟 **Fun Fact:** A tiny reduction in average video bitrate can save huge bandwidth cost at global scale.

## 📝 Quick Revision
- YouTube-like systems are media, bandwidth, and cache heavy.
- Upload and transcoding should be asynchronous.
- ABR streaming improves playback on changing networks.
- CDN is the backbone of global video delivery.
- Recommendation and moderation become major subsystems at scale.

## 🎯 Interview Questions
1. **Why transcode videos into multiple resolutions?**  
   To support different devices and network speeds with adaptive streaming.
2. **What is ABR and why important?**  
   Adaptive bitrate picks quality dynamically to reduce buffering.
3. **Why is object storage preferred for video files?**  
   It is durable, scalable, and cost-effective for large blobs.
4. **How do you reduce streaming latency globally?**  
   Use CDN edges, smart chunking, and regional caching.
5. **Biggest bottleneck in video systems?**  
   Usually media processing throughput and delivery bandwidth cost.
