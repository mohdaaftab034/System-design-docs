# 04 - Rate Limiting

## 🔍 What is it?
Rate limiting controls how many requests a user/client can make in a time window.
It protects APIs from abuse and traffic spikes.

## 🤔 Why do we need it?
Without limits, one user or bot can overload your system.
Rate limiting improves fairness and protects resources.

## 🏠 Real-life analogy
Imagine a water tank with a tap.
Water drips in steadily, and you can take water only if tokens (water) are available.
That is the token bucket idea.

## ⚙️ How does it work?
### Token Bucket Algorithm
1. Bucket has max capacity `B` tokens.
2. Tokens are added at rate `r` per second.
3. Each request consumes 1 token.
4. If token available -> allow request.
5. If empty -> reject (429 Too Many Requests).

```mermaid
flowchart LR
    F[Token Refill r/sec] --> B[(Bucket)]
    R[Incoming Request] --> C{Token available?}
    C -->|Yes| A[Allow]
    C -->|No| D[Reject 429]
    A --> B
```

Common strategies:
- Token bucket
- Leaky bucket
- Fixed window
- Sliding window log/counter

## 💻 Technical Example
Pseudo-code token bucket:
```pseudo
bucket.capacity = 100
bucket.refill_rate = 10 tokens/sec

function allow_request(user_id):
    bucket.refill()
    if bucket.tokens >= 1:
        bucket.tokens -= 1
        return true
    return false
```

HTTP response on rejection:
```http
HTTP/1.1 429 Too Many Requests
Retry-After: 10
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Prevents abuse and DDoS amplification.
- Fairness between users.
- Predictable backend load.

### ❌ Cons
- Wrong limits can block legitimate users.
- Distributed counters need careful consistency.
- Adds extra processing at gateway/service edge.

## 🧠 When to use it?
- Public APIs.
- Login, OTP, password reset endpoints.
- Expensive operations (AI generation, file conversion).

> 🌟 **Pro Tip:** Use different limits by endpoint and user plan (free vs premium).

## 🔗 Related concepts
- [API Gateway](02-api-gateway.md)
- [Load Balancing](../02-scalability/02-load-balancing.md)
- [Message Queues](01-message-queues.md)
- [Design URL Shortener](../05-real-world-systems/01-design-url-shortener.md)

## 📝 Quick Revision
- Rate limiting caps request volume per user/client.
- Token bucket allows bursts while enforcing average rate.
- Protects against abuse and overload.
- Return 429 when limits exceed.
- Tune limits carefully to avoid blocking real users.

## 🎯 Interview Questions
1. **Why use rate limiting?**  
   To protect services from abuse and maintain fairness.
2. **How token bucket works?**  
   Tokens refill over time; each request consumes token.
3. **What HTTP code is used when limited?**  
   `429 Too Many Requests`.
4. **Where should rate limiting be applied?**  
   API gateway, edge proxy, and sometimes service-level.
5. **How to set limits for premium users?**  
   Use higher token capacity/refill rates per tier.
