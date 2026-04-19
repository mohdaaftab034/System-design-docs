# 02 - API Gateway

## 🔍 What is it?
An API Gateway is a single entry point for client requests to backend services.
It routes requests, handles auth, and applies cross-cutting policies.

## 🤔 Why do we need it?
Without gateway, clients talk to many services directly, increasing complexity and security risk.
Gateway centralizes common concerns.

## 🏠 Real-life analogy (Security guard)
Think of an office building security guard.
Everyone enters through one gate. Guard checks ID, directs visitors, and blocks unauthorized entry.
API Gateway does similar work for APIs.

## ⚙️ How does it work?
1. Client sends request to gateway.
2. Gateway authenticates token.
3. Applies rate limit, logging, and request validation.
4. Routes to correct microservice.
5. Aggregates response if needed.
6. Returns response to client.

```mermaid
flowchart LR
    C[Client] --> G[API Gateway]
    G --> A[Auth Service]
    G --> U[User Service]
    G --> O[Order Service]
    G --> P[Payment Service]
```

## 💻 Technical Example
Gateway policy pseudo-code:
```pseudo
if not valid_jwt(request.token):
    return 401

if rate_limit_exceeded(request.user_id):
    return 429

target = route(request.path)
return forward(target, request)
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Centralized security and auth.
- Simplified client integration.
- Unified monitoring and rate limiting.

### ❌ Cons
- Can become bottleneck if not scaled.
- Extra latency hop.
- Misconfiguration can affect all APIs.

## 🧠 When to use it?
- Multi-service backends.
- Need centralized auth and policies.
- Need API versioning and observability.

> 🌟 **Pro Tip:** Keep business logic in services, not in gateway. Gateway should stay thin and focused.

## 🔗 Related concepts
- [Load Balancing](../02-scalability/02-load-balancing.md)
- [Rate Limiting](04-rate-limiting.md)
- [Microservices vs Monolith](03-microservices-vs-monolith.md)
- [Design Instagram](../05-real-world-systems/02-design-instagram.md)

## 📝 Quick Revision
- API Gateway is the single entry point for APIs.
- It handles auth, routing, throttling, and logging.
- It simplifies clients in microservice architectures.
- It must be highly available and scalable.
- Keep gateway logic lightweight.

## 🎯 Interview Questions
1. **What problem does API Gateway solve?**  
   It centralizes routing, auth, and policy management for multiple services.
2. **Is gateway same as load balancer?**  
   Not exactly; LB distributes traffic, gateway also handles app-level concerns.
3. **What are common gateway features?**  
   Authentication, rate limiting, logging, routing, and API versioning.
4. **Main risk of API Gateway?**  
   It can become a bottleneck or single point of failure if not designed well.
