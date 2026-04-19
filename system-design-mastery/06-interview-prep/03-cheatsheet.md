# 03 - One-Page System Design Cheatsheet

## 🔍 What is it?
This is your quick revision sheet for system design interviews.
Use it before mock interviews or real interview rounds.

## 🤔 Why do we need it?
Interviews are time-limited. You need a compact memory guide for:
- key formulas
- common numbers
- architecture checklist
- decision shortcuts

## 🏠 Real-life analogy
Think of this like a cricket scoreboard card.
You do not read full rule books during a match. You keep key numbers in front of you.

## ⚙️ How does it work?
1. Start with interview framework.
2. Use key number table for rough calculations.
3. Use architecture checklist to avoid missing topics.
4. End with trade-offs.

```mermaid
flowchart LR
    A[Requirements] --> B[Estimation]
    B --> C[HLD]
    C --> D[Deep Dive]
    D --> E[Reliability + Security]
    E --> F[Trade-offs Summary]
```

## 💻 Technical Example
Mini estimation template:
```text
Given DAU = X
Requests/user/day = Y
RPS ≈ (X * Y) / 86400
Storage/day = writes/day * bytes per item
Monthly storage ≈ storage/day * 30
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Fast recall under pressure.
- Helps avoid blank moments.
- Encourages structured answers.

### ❌ Cons
- Not a replacement for deep understanding.
- Memorizing blindly can sound robotic.

## 🧠 When to use it?
- 10 minutes before interview.
- During mock practice.
- Weekly revision.

## 🔗 Related concepts
- [How To Approach Interviews](01-how-to-approach-interviews.md)
- [Common Mistakes](02-common-mistakes.md)
- [CAP Theorem](../03-databases/05-cap-theorem.md)

---

## 📐 Core Framework (Remember This Order)
1. Clarify requirements.
2. Estimate scale.
3. Define APIs and data model.
4. Draw high-level architecture.
5. Deep dive bottlenecks.
6. Add reliability/scaling/security.
7. Summarize trade-offs.

## 🔢 Key Numbers to Remember
Approximate and interview-friendly values:

### Latency (order of magnitude)
- L1 cache reference: ~1 ns
- RAM reference: ~100 ns
- SSD random read: ~100 us
- Disk seek (HDD): ~10 ms
- Intra-region network call: ~0.5-2 ms
- Cross-region network call: ~50-150 ms
- Typical DB query (simple): ~1-10 ms

### Throughput and network quick hints
- 1 Gbps network link theoretical max: ~125 MB/s
- 10 Gbps: ~1.25 GB/s
- Always assume practical throughput < theoretical due to overhead.

### Storage units
- 1 KB = 1024 bytes
- 1 MB = 1024 KB
- 1 GB = 1024 MB
- 1 TB = 1024 GB
- 1 PB = 1024 TB

### Time conversions
- 1 day = 86,400 seconds
- 1 month (approx) = 30 days
- 1 year = 365 days

### Request conversion
If daily requests are `N`:
- Average RPS ≈ `N / 86,400`
- Peak RPS can be 3x to 10x average (assumption-based)

## 🧱 Architecture Checklist
Before ending your design, confirm you covered:
- API endpoints
- Data model/schema
- Read/write path
- Cache strategy
- DB scaling (index/shard/replica)
- Async processing (queue/workers)
- Failure handling and retries
- Rate limiting and abuse prevention
- Monitoring/alerts/tracing
- Cost and trade-offs

## 🧠 Fast Decision Table
| Problem | Good First Choice | Why |
|---|---|---|
| Read-heavy low-latency | Cache + replicas | Faster reads |
| Write-heavy event stream | Queue + append log | Smooth spikes |
| Large binary media | Object storage + CDN | Scalable delivery |
| Strong relational consistency | SQL | ACID + joins |
| Flexible evolving schema | NoSQL document | Easy schema evolution |
| Global low-latency reads | CDN + geo routing | User-near data |

## 🔺 CAP Quick Memory
- **C**: Consistency (all nodes see same data now)
- **A**: Availability (every request gets response)
- **P**: Partition tolerance (works despite network split)

In distributed systems, when partition happens, you usually choose between C and A.

```mermaid
graph TD
    C[Consistency] --- A[Availability]
    A --- P[Partition Tolerance]
    P --- C
```

## 🧰 Common Patterns by Use Case
- URL Shortener: key-value DB + cache + redirect service.
- Chat App: persistent connections + queue + message store.
- Social Feed: fan-out strategy + timeline cache.
- Video Platform: object storage + transcoding + CDN.
- Ride Hailing: geo index + dispatch + trip state machine.

## 📋 Final 60-Second Closing Template
Use this to end interview strongly:

```text
We designed for X scale and Y latency goal.
Core architecture uses A, B, and C.
Main bottlenecks are M and N; we handle them with P and Q.
Trade-off: we chose option 1 over option 2 for reason R.
If we had more time, we would improve with ...
```

> 🌟 **Pro Tip:** If you forget a number, state a reasonable assumption and continue. Calm thinking is valued more than perfect memory.

## 📝 Quick Revision
- Follow one clear framework every time.
- Use rough math early to guide architecture.
- Keep key latency/storage conversions in memory.
- Always discuss reliability, security, and bottlenecks.
- End with a concise trade-off summary.

## 🎯 Interview Questions
1. **Which numbers are most useful to memorize?**  
   Basic latency orders, storage units, and RPS conversion from daily traffic.
2. **What if I forget exact latency values?**  
   Use order-of-magnitude assumptions and explain them clearly.
3. **Why include trade-offs in closing?**  
   It shows engineering judgment, not just memorized architecture.
4. **How do I avoid missing key parts?**  
   Use architecture checklist before final summary.
5. **Is this cheatsheet enough for preparation?**  
   No, it is a fast refresher; practice full designs separately.
