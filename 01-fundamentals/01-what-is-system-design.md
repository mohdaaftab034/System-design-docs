# 01 - What Is System Design?

## 🔍 What is it?
System design is the art of planning how different software parts work together.
It is like drawing a blueprint before building a house, but for apps and services.

## 🤔 Why do we need it?
Without system design, an app may work for 100 users but fail for 1 million users.
We need it to keep systems fast, reliable, and affordable as traffic grows.

## 🏠 Real-life analogy
Think of organizing a school annual event.
You need entry gates, ticket counters, seating plans, water stations, and security.
If 5,000 people come but you planned for 200, everything becomes chaos.
System design is that planning step.

## ⚙️ How does it work?
A simple system design process:
1. Understand the problem and requirements.
2. Estimate scale (users, requests per second, storage).
3. Choose main components (client, server, database, cache, queue).
4. Define data flow between components.
5. Identify bottlenecks and improve with scaling/caching/replication.
6. Discuss trade-offs: speed vs cost, consistency vs availability.

### 🌍 What happens when you type google.com?
Let us follow the full journey in simple steps:
1. You type `google.com` in your browser.
2. Browser checks local cache: “Do I already know this IP?”
3. If not found, your device asks a DNS resolver.
4. DNS resolver may ask root DNS -> `.com` DNS -> Google authoritative DNS.
5. DNS returns an IP address, like `142.250.x.x`.
6. Browser opens a TCP connection to that IP (usually port 443).
7. Browser and server do TLS handshake (for HTTPS security).
8. Browser sends HTTP request: `GET /`.
9. Request may hit CDN and load balancer first.
10. Backend services process request and prepare response.
11. Server returns HTML/CSS/JS/images.
12. Browser renders page and fetches more assets.

```mermaid
sequenceDiagram
    participant U as User Browser
    participant D as DNS
    participant LB as Load Balancer/CDN
    participant S as Google Server

    U->>D: Resolve google.com
    D-->>U: IP Address
    U->>LB: TCP + TLS + HTTP Request
    LB->>S: Forward Request
    S-->>LB: Response
    LB-->>U: HTML/CSS/JS
```

## 💻 Technical Example
Pseudo-design for a simple web app:
```text
Client App -> API Server -> Cache -> Database
                       -> Queue -> Worker -> Email Service
```

Pseudo-request flow:
```pseudo
if cache.has(user_id):
    return cache.get(user_id)
else:
    data = database.read(user_id)
    cache.set(user_id, data, ttl=300)
    return data
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Helps avoid scaling surprises.
- Improves reliability and user experience.
- Makes team communication easier.

### ❌ Cons
- Takes extra planning time.
- Early assumptions may be wrong.
- More components can increase complexity.

## 🧠 When to use it?
- Before building any product expected to grow.
- During redesign when performance is poor.
- In interviews when you must think beyond code.

## 🔗 Related concepts
- [Client Server Model](02-client-server-model.md)
- [Networking Basics](03-networking-basics.md)
- [Latency vs Throughput](04-latency-vs-throughput.md)
- [Vertical vs Horizontal Scaling](../02-scalability/01-vertical-vs-horizontal-scaling.md)

## 📝 Quick Revision
- System design is planning software architecture for scale and reliability.
- It focuses on components, data flow, and trade-offs.
- Typing a URL involves DNS, TCP/TLS, HTTP, and backend processing.
- Good design avoids bottlenecks early.
- There is no perfect design, only better trade-offs for a context.

## 🎯 Interview Questions
1. **What is system design?**  
   It is the process of defining architecture, components, and data flow for scalable systems.
2. **Why discuss trade-offs in interviews?**  
   Because real systems balance cost, speed, consistency, and availability.
3. **What happens when we type a URL?**  
   DNS resolution, TCP/TLS handshake, HTTP request, server processing, and response rendering.
4. **Why estimate scale first?**  
   Scale affects every design choice: database type, caching, and infrastructure.
