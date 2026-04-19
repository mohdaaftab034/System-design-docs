# 02 - Client Server Model

## 🔍 What is it?
The client-server model is a way apps communicate.
A **client** (browser, mobile app) sends a request, and a **server** processes it and sends a response.

## 🤔 Why do we need it?
We separate user interface from data and business logic.
This makes systems easier to manage, secure, and scale.

## 🏠 Real-life analogy
Think of a restaurant:
- You are the client.
- Waiter is the network.
- Kitchen is the server.
You place an order, the kitchen prepares food, then it comes back to you.

## ⚙️ How does it work?
1. Client sends request (for example, login or fetch profile).
2. Request travels over internet protocols.
3. Server validates request and processes logic.
4. Server reads/writes data from storage if needed.
5. Server sends response (JSON/HTML) back to client.
6. Client shows output to user.

```mermaid
flowchart LR
    C[Client: Browser/Mobile] -->|HTTP Request| S[Server/API]
    S -->|Query| DB[(Database)]
    DB --> S
    S -->|HTTP Response| C
```

### Common client-server patterns
- **1-tier:** Everything in one machine (rare for modern apps).
- **2-tier:** Client app + database server.
- **3-tier:** Client + app server + database (very common).

## 💻 Technical Example
Simple API example:
```http
GET /api/users/42 HTTP/1.1
Host: example.com
Authorization: Bearer <token>
```

Server response:
```json
{
  "id": 42,
  "name": "Aisha",
  "role": "student"
}
```

Pseudo-code:
```pseudo
route GET /api/users/{id}:
    user = db.find_user(id)
    if user is null:
        return 404
    return 200, user
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Clear separation of concerns.
- Centralized security and data control.
- Easy to update server without forcing client reinstall (for web).

### ❌ Cons
- Server can become bottleneck or single point of failure.
- Network issues can break user experience.
- High server load increases cost.

## 🧠 When to use it?
Use client-server almost always for web and mobile apps.
Add load balancers, caching, and replication when traffic grows.

## 🔗 Related concepts
- [Networking Basics](03-networking-basics.md)
- [Load Balancing](../02-scalability/02-load-balancing.md)
- [Caching](../02-scalability/03-caching.md)
- [API Gateway](../04-high-level-components/02-api-gateway.md)

## 📝 Quick Revision
- Client requests, server responds.
- It separates UI from backend logic and data.
- Restaurant analogy helps understand roles.
- Common architecture is 3-tier.
- Bottlenecks can be solved with scaling and caching.

## 🎯 Interview Questions
1. **What is the client-server model?**  
   A communication model where clients request services and servers provide them.
2. **Why is separation important?**  
   It improves maintainability, security, and scalability.
3. **What is a common bottleneck?**  
   The application server under high traffic.
4. **How do we reduce server bottleneck?**  
   Use caching, load balancing, and horizontal scaling.
