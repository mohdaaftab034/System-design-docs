# 02 - Common Mistakes in System Design Interviews

## 🔍 What is it?
This file lists common mistakes candidates make and how to avoid them.
We will cover the top 10 issues interviewers notice most often.

## 🤔 Why do we need it?
Knowing mistakes is a shortcut to improvement.
Many candidates fail not because they lack knowledge, but because they communicate poorly under pressure.

## 🏠 Real-life analogy
Think of a driving test.
You might know how to drive, but missing mirrors, lane checks, or signals can still fail you.
System design interviews are similar: process matters as much as raw knowledge.

## ⚙️ How does it work?
For each mistake:
1. What the mistake looks like.
2. Why it is harmful.
3. Simple fix you can apply immediately.

```mermaid
flowchart TD
    A[Mistake Happens] --> B[Interviewer Loses Confidence]
    B --> C[Score Drops]
    C --> D[Hire Risk]
    A --> E[Apply Framework + Fix]
    E --> F[Clearer Design]
    F --> G[Score Improves]
```

## 💻 Technical Example
Bad answer style:
```text
"I will use Kafka, Redis, Cassandra, Kubernetes, gRPC, GraphQL..."
```

Better answer style:
```text
"Given read-heavy traffic and low latency requirement, I will use Redis cache.
For asynchronous analytics, Kafka helps decouple write path."
```

## ✅ Pros and ❌ Cons
### ✅ Pros of studying mistakes
- Faster improvement in mock interviews.
- Better clarity and confidence.
- Fewer avoidable rejections.

### ❌ Cons
- Can feel uncomfortable to review weaknesses.
- Over-focusing on mistakes may increase anxiety.

## 🧠 When to use it?
- Before interview prep sessions.
- After each mock interview (self-review checklist).
- As a last-day revision resource.

## 🔗 Related concepts
- [How To Approach Interviews](01-how-to-approach-interviews.md)
- [Cheatsheet](03-cheatsheet.md)
- [Latency vs Throughput](../01-fundamentals/04-latency-vs-throughput.md)

---

## 🔟 Top 10 Mistakes and Fixes

## 1) Jumping to solution without requirements
Mistake: You start drawing architecture immediately.
Why bad: You may solve the wrong problem.
Fix: Ask 4-6 requirement questions first.

## 2) No scale estimation
Mistake: No numbers, only generic words like “large traffic.”
Why bad: Design choices become random.
Fix: Estimate DAU, RPS, storage, read/write ratio.

## 3) Over-engineering too early
Mistake: Multi-region, event sourcing, 20 services from minute one.
Why bad: Ignores MVP practicality and trade-offs.
Fix: Start simple, then scale step-by-step.

## 4) Ignoring trade-offs
Mistake: Present one option as perfect.
Why bad: Real systems always involve trade-offs.
Fix: Compare 2 options briefly and justify choice.

## 5) No data model discussion
Mistake: Only services, no schema/entity thinking.
Why bad: Data model drives system behavior and scaling.
Fix: Show tables/keys/indexes early.

## 6) Weak communication structure
Mistake: Jumping between topics randomly.
Why bad: Interviewer cannot follow your thinking.
Fix: Use clear sequence: requirements -> estimate -> HLD -> deep dive.

## 7) Skipping bottlenecks and failure modes
Mistake: Architecture looks perfect on whiteboard only.
Why bad: Production systems fail; you must show resilience thinking.
Fix: Discuss hot keys, outages, retries, idempotency.

## 8) Forgetting security and abuse controls
Mistake: No mention of auth, rate limits, encryption.
Why bad: Real products need protection.
Fix: Add one short security pass near the end.

## 9) Not managing interview time
Mistake: 25 minutes on one component, no full design coverage.
Why bad: Incomplete signal.
Fix: Allocate time blocks and check progress aloud.

## 10) Defending wrong assumptions stubbornly
Mistake: You refuse to adapt when interviewer gives constraints.
Why bad: Collaboration signal drops.
Fix: Acknowledge and adjust design gracefully.

## 🧪 Quick Self-Check Template
Before ending your answer, ask yourself:
- Did I clarify requirements?
- Did I estimate scale with numbers?
- Did I explain data model?
- Did I cover reliability + security?
- Did I summarize trade-offs?

## 📝 Quick Revision
- Most failures come from process, not lack of concepts.
- Start with requirements and estimates always.
- Keep architecture simple, then scale.
- Discuss bottlenecks, reliability, and security.
- Communicate clearly and manage time actively.

## 🎯 Interview Questions
1. **What is the most common system design interview mistake?**  
   Jumping to architecture without clarifying requirements.
2. **Why is over-engineering harmful?**  
   It increases complexity without proving it is needed.
3. **How do I show trade-off thinking quickly?**  
   Compare two options and explain why one fits requirements better.
4. **What if interviewer changes constraints mid-way?**  
   Adapt calmly and revise architecture openly.
5. **How can I improve fast?**  
   Record mock sessions and review against a checklist of these mistakes.
