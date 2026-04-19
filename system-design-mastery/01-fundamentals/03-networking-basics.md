# 03 - Networking Basics

## 🔍 What is it?
Networking basics are the core rules that let computers talk to each other.
This includes IP addresses, ports, DNS, TCP/UDP, and HTTP/HTTPS.

## 🤔 Why do we need it?
System design depends on how data moves across networks.
If we do not understand networking, we cannot explain latency, failures, or security.

## 🏠 Real-life analogy
Think of sending a parcel:
- **IP address** is the building address.
- **Port** is the apartment number.
- **DNS** is a phone contact list that maps names to addresses.
- **TCP/UDP** are delivery styles (guaranteed vs fast).

## ⚙️ How does it work?
### 1) IP Address and Port
- IP identifies a device on network (example: `203.0.113.10`).
- Port identifies a service on that device (example: `443` for HTTPS).

### 2) DNS (Domain Name System)
Humans like names (`google.com`), machines use IPs.
DNS converts domain names to IP addresses.

### 3) TCP vs UDP
- **TCP:** reliable, ordered, connection-based.
- **UDP:** faster, no guaranteed delivery.

Analogy:
- TCP is like registered courier with tracking.
- UDP is like shouting updates in a football match: fast, but some words may be missed.

### 4) HTTP vs HTTPS
- **HTTP:** data in plain text.
- **HTTPS:** encrypted using TLS.
Always use HTTPS in production for login, payments, and private data.

```mermaid
flowchart TD
    A[User enters domain] --> B[DNS resolves name to IP]
    B --> C[Connect to IP:Port]
    C --> D{Protocol?}
    D -->|TCP| E[Reliable transport]
    D -->|UDP| F[Fast best-effort transport]
    E --> G[HTTP/HTTPS app data]
    F --> H[Streaming/Game/VoIP data]
```

## 💻 Technical Example
Common ports:
```text
80   -> HTTP
443  -> HTTPS
22   -> SSH
53   -> DNS
3306 -> MySQL
6379 -> Redis
```

Pseudo-code for DNS cache check:
```pseudo
if dns_cache.contains(domain):
    return dns_cache[domain]
else:
    ip = query_dns_resolver(domain)
    dns_cache[domain] = ip
    return ip
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Gives clear understanding of request flow and failures.
- Helps with better debugging and architecture decisions.
- Improves security awareness (HTTPS, ports, firewalls).

### ❌ Cons
- Many protocols can feel confusing at first.
- Network behavior may vary across regions.
- Misconfiguration (DNS/ports/firewall) causes hard-to-debug issues.

## 🧠 When to use it?
Always. Networking knowledge is foundational for backend, cloud, DevOps, and system design interviews.

## 🔗 Related concepts
- [What Is System Design](01-what-is-system-design.md)
- [Client Server Model](02-client-server-model.md)
- [CDN](../02-scalability/04-cdn.md)
- [Design WhatsApp](../05-real-world-systems/03-design-whatsapp.md)

## 📝 Quick Revision
- IP identifies a machine, port identifies a service.
- DNS maps domains to IP addresses.
- TCP is reliable; UDP is fast but best-effort.
- HTTPS is encrypted HTTP and should be default.
- Networking basics help you reason about performance and reliability.

## 🎯 Interview Questions
1. **What is DNS and why is it needed?**  
   DNS maps human-friendly domain names to machine IP addresses.
2. **TCP vs UDP in one line?**  
   TCP is reliable and ordered; UDP is faster with no delivery guarantees.
3. **Why HTTPS instead of HTTP?**  
   HTTPS encrypts traffic, protecting privacy and preventing tampering.
4. **What is a port?**  
   A logical number identifying a specific service on a device.
5. **Give one UDP use case.**  
   Live video calls or online gaming where low latency is critical.
