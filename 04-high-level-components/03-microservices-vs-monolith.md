# 03 - Microservices vs Monolith

## 🔍 What is it?
- **Monolith:** one large application containing all features.
- **Microservices:** many small services, each owning one business capability.

## 🤔 Why do we need it?
Architecture choice affects team speed, deployment, and scaling.
There is no one-size-fits-all solution.

## 🏠 Real-life analogy
Monolith is like one huge supermarket where everything is managed together.
Microservices are like separate specialized shops (bakery, pharmacy, electronics) connected in one market area.

## ⚙️ How does it work?
### Monolith
1. One codebase.
2. One deployment unit.
3. Shared database often common.

### Microservices
1. Split by domain (user, payment, catalog).
2. Independent deployment per service.
3. Service-to-service communication via APIs/events.
4. Often each service owns its data.

```mermaid
flowchart LR
    subgraph Monolith
      M[Single App + Shared DB]
    end

    subgraph Microservices
      U[User Service] --> DB1[(User DB)]
      O[Order Service] --> DB2[(Order DB)]
      P[Payment Service] --> DB3[(Payment DB)]
    end
```

### Real company examples
- **Netflix:** moved to microservices for independent scaling and resilience.
- **Amazon:** service-oriented architecture allows teams to ship features independently.

## 💻 Technical Example
Monolith endpoint:
```pseudo
POST /checkout
# internally handles cart, payment, inventory in same app
```

Microservices flow:
```pseudo
POST /checkout -> Order Service
Order Service -> Payment Service
Order Service -> Inventory Service
Order Service -> Notification Queue
```

## ✅ Pros and ❌ Cons
### Monolith pros/cons
✅ Easier to start and debug initially  
✅ Simpler local development  
❌ Harder to scale specific modules  
❌ Slow deployments as codebase grows

### Microservices pros/cons
✅ Independent scaling and deployment  
✅ Better team ownership by domain  
✅ Fault isolation  
❌ Distributed complexity  
❌ Harder testing, tracing, and operations

## 🧠 When to use it?
- Early product, small team: monolith is often best.
- Large product, many teams, different scale needs: microservices.
- You can start monolith, then extract services gradually.

> 🌟 **Pro Tip:** Bad microservices can be worse than a clean monolith. Split only when real pain appears.

## 🔗 Related concepts
- [API Gateway](02-api-gateway.md)
- [Message Queues](01-message-queues.md)
- [Rate Limiting](04-rate-limiting.md)
- [Design Instagram](../05-real-world-systems/02-design-instagram.md)

## 📝 Quick Revision
- Monolith is single deployable unit; microservices are many small services.
- Monolith is simpler early; microservices scale teams and systems better.
- Microservices need stronger DevOps and observability.
- Netflix/Amazon use service-based architectures at scale.
- Start simple and evolve architecture as needed.

## 🎯 Interview Questions
1. **Monolith vs microservices in short?**  
   Monolith is one app; microservices are independently deployable domain services.
2. **Why do companies move to microservices?**  
   Team autonomy, independent scaling, and resilience.
3. **What are major microservice challenges?**  
   Distributed debugging, data consistency, and operational overhead.
4. **Should startups begin with microservices?**  
   Usually no; a well-structured monolith is often better at first.
