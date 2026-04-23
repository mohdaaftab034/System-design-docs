# 02 - Load Balancing 

## 🔍 What is it?
A load balancer is a traffic manager.
It distributes incoming requests across multiple servers so no single server gets overloaded.

## 🤔 Why do we need it?
If all traffic goes to one server, that server can crash.
Load balancers improve speed, stability, and uptime.

## 🏠 Real-life analogy
Think of airport security lines.
A staff member sends people to shorter lines to avoid one huge queue.
That staff member is your load balancer.

## ⚙️ How does it work?
1. Client sends request to one public endpoint.
2. Load balancer checks backend health.
3. It chooses a healthy server using a strategy.
4. Request is forwarded.
5. If one server is down, traffic goes to others.

### Types of load balancers
- **Layer 4 (Transport):** routes by IP/port (fast, less smart).
- **Layer 7 (Application):** routes by URL, headers, cookies (more control).

### Common algorithms
- Round Robin
- Least Connections
- Weighted Round Robin
- IP Hash

```mermaid
flowchart TD
    U[Users] --> LB[Load Balancer]
    LB --> A[App Server A]
    LB --> B[App Server B]
    LB --> C[App Server C]

    H[Health Checks] --> LB
```

ASCII quick view:
```text
Requests --> [LB] --> [S1]
                 |--> [S2]
                 |--> [S3]
```

## 💻 Technical Example
Nginx style config (conceptual):
```nginx
upstream app_cluster {
    server app1:8080 weight=2;
    server app2:8080;
    server app3:8080;
}

server {
    listen 80;
    location / {
        proxy_pass http://app_cluster;
    }
}
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Prevents single server overload.
- Improves fault tolerance.
- Enables horizontal scaling.

### ❌ Cons
- Adds extra infrastructure cost.
- Wrong config can create bottlenecks.
- A single LB can become failure point (fix with redundant LBs).

## 🧠 When to use it?
- More than one app server.
- Need high availability.
- Need smart routing (by path, region, or user type).

> 🌟 **Pro Tip:** Use health checks and at least two load balancers (active-passive or active-active) for production reliability.

## 🔗 Related concepts
- [Vertical vs Horizontal Scaling](01-vertical-vs-horizontal-scaling.md)
- [Latency vs Throughput](../01-fundamentals/04-latency-vs-throughput.md)
- [API Gateway](../04-high-level-components/02-api-gateway.md)
- [CDN](04-cdn.md)

## 📝 Quick Revision
- Load balancer distributes traffic across servers.
- It improves reliability and scalability.
- Layer 4 is fast routing; Layer 7 is smart routing.
- Common algorithms include round robin and least connections.
- Always combine with health checks and redundancy.

## 🎯 Interview Questions
1. **What problem does a load balancer solve?**  
   It prevents single-server overload and improves availability.
2. **Layer 4 vs Layer 7 LB?**  
   L4 routes at transport level; L7 routes using app-level info.
3. **Why health checks are important?**  
   They ensure traffic only goes to healthy servers.
4. **Can load balancer be a bottleneck?**  
   Yes, so deploy redundant load balancers.
5. **Which algorithm is easiest to start with?**  
   Round robin for simple equal distribution.
