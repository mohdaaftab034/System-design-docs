# 01 - How To Approach System Design Interviews

## 🔍 What is it?
This is a step-by-step framework to answer almost any system design interview question clearly.
It helps you stay structured, calm, and confident.

## 🤔 Why do we need it?
Many candidates know concepts but fail interviews because they jump randomly between ideas.
A framework shows interviewer that you think like a real engineer.

## 🏠 Real-life analogy
Think of planning a school trip.
You do not start with bus color. You first ask: how many students, budget, destination, and safety rules.
System design interviews are the same: requirements first, details later.

## ⚙️ How does it work?
Use this simple 8-step framework in order.

```mermaid
flowchart LR
    A[1 Clarify Requirements] --> B[2 Estimate Scale]
    B --> C[3 Define APIs/Data Model]
    C --> D[4 High-Level Design]
    D --> E[5 Deep Dive Bottlenecks]
    E --> F[6 Scale + Reliability]
    F --> G[7 Security + Observability]
    G --> H[8 Summarize Trade-offs]
```

## 💻 Technical Example
Question: "Design a URL shortener"

Your flow can sound like this:
```text
1) Clarify: custom alias needed? analytics needed?
2) Estimate: RPS, storage growth, read/write ratio.
3) API: POST /shorten, GET /{code}.
4) HLD: LB + app + cache + DB.
5) Deep dive: code generation, collision handling.
6) Scale: sharding + CDN + multi-region.
7) Security: rate limit, abuse detection.
8) Trade-offs: SQL vs NoSQL, strong vs eventual consistency.
```

---

## 📌 Step-by-Step Framework

## 1) Clarify requirements (3-5 minutes)
Ask smart questions:
- Functional: what features are required?
- Non-functional: latency, availability, consistency, security?
- Constraints: budget, geo-region, compliance?

Example clarifying questions:
- Do we need real-time updates?
- Is data loss acceptable?
- Expected daily active users?

## 2) Capacity estimation (3-5 minutes)
Do rough math aloud:
- DAU/MAU
- Requests per second
- Storage per day/month/year
- Read:write ratio

Keep arithmetic simple. Interviewers care about method, not perfect numbers.

## 3) API and data model (3-5 minutes)
Define endpoints and key entities early.
This gives structure to later architecture.

Example checklist:
- Main APIs
- Request/response shape
- Core DB tables or key-value structure

## 4) High-level design (5-7 minutes)
Draw a clean block diagram:
- Client
- API gateway/load balancer
- Services
- Cache
- Database
- Queue/worker if needed

Explain request flow from user to storage and back.

## 5) Deep dive bottlenecks (8-12 minutes)
Pick 1-2 critical areas, not everything.
Examples:
- Feed fan-out
- Message ordering
- Cache invalidation
- Sharding strategy

## 6) Scale and reliability (5-7 minutes)
Cover:
- Horizontal scaling
- Replication and failover
- Partitioning/sharding
- Backpressure and rate limiting
- Multi-region strategy (if needed)

## 7) Security and observability (3-5 minutes)
Interviewers like this because many candidates skip it.
Mention:
- AuthN/AuthZ
- Encryption in transit/at rest
- Abuse prevention
- Logging, metrics, tracing, alerts

## 8) Summarize trade-offs (2-3 minutes)
End with:
- Why your design fits requirements
- What you postponed due to time
- Alternatives and their cost

This ending feels professional and complete.

## ✅ Pros and ❌ Cons
### ✅ Pros
- Keeps your answer organized.
- Prevents missing important topics.
- Shows strong communication and prioritization.

### ❌ Cons
- Can sound robotic if memorized word-by-word.
- Time pressure may force shortcuts.
- Over-detailing one area can block full coverage.

## 🧠 When to use it?
- Every system design interview.
- Mock interviews.
- Architecture discussions at work.

> 🌟 **Pro Tip:** Speak in checkpoints: “First I’ll clarify requirements, then estimate scale, then draw architecture.” It makes interviewers comfortable immediately.

## 🔗 Related concepts
- [Common Mistakes](02-common-mistakes.md)
- [Cheatsheet](03-cheatsheet.md)
- [Design URL Shortener](../05-real-world-systems/01-design-url-shortener.md)
- [Design Instagram](../05-real-world-systems/02-design-instagram.md)

## 📝 Quick Revision
- Start with requirements before architecture.
- Estimate scale early to guide design choices.
- Define APIs/data model before deep dive.
- Cover reliability, security, and monitoring.
- End with trade-offs and clear summary.

## 🎯 Interview Questions
1. **What is the first step in a system design interview?**  
   Clarify functional and non-functional requirements.
2. **Why do capacity estimates matter?**  
   They drive architecture choices like DB type, cache, and scaling plan.
3. **How much detail is enough in deep dive?**  
   Focus on 1-2 critical bottlenecks and explain trade-offs clearly.
4. **Should I discuss security if not asked?**  
   Yes, briefly. It shows mature engineering thinking.
5. **How should I end my answer?**  
   Summarize design fit, trade-offs, and potential improvements.
