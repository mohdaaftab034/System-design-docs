# 03 - Design WhatsApp

## 🔍 What is it?
WhatsApp is a real-time messaging system for one-to-one and group communication.
It must deliver messages quickly, reliably, and securely across mobile networks worldwide.

## 🤔 Why do we need it?
Designing WhatsApp teaches real-time systems, connection management, message delivery guarantees, and end-to-end encryption.

## 🏠 Real-life analogy
Think of a courier network with receipts:
- You hand over a package (message).
- Courier center routes it to destination.
- Receiver signs when delivered.
- You get status updates: sent, delivered, read.

## ⚙️ How does it work?
1. Client opens persistent connection to chat gateway.
2. User sends message.
3. Gateway validates auth and forwards to message service.
4. Message is stored and queued for delivery.
5. If recipient is online, push immediately.
6. If offline, keep message in queue and send push notification.
7. Delivery/read acknowledgments update status.

```mermaid
sequenceDiagram
    participant S as Sender App
    participant G as Chat Gateway
    participant M as Message Service
    participant Q as Queue
    participant R as Receiver App

    S->>G: Send Message
    G->>M: Validate + Persist
    M->>Q: Enqueue for Delivery
    Q->>R: Deliver if Online
    R-->>M: Delivery Ack
    M-->>S: Status Update
```

## 💻 Technical Example
Pseudo-code for message send:
```pseudo
function send_message(sender, receiver, text, msg_id):
    if dedupe_store.exists(msg_id):
        return already_processed

    save_message(sender, receiver, text, status="SENT")
    enqueue_delivery(receiver, msg_id)
    dedupe_store.put(msg_id)
    return ok
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Real-time communication with strong user engagement.
- Async queues improve reliability under network issues.
- Acknowledgments improve trust and UX.

### ❌ Cons
- Persistent connections are expensive at huge scale.
- Message ordering and duplicates are hard problems.
- Encryption key management increases complexity.

## 🧠 When to use it?
These patterns are useful for chat apps, collaboration tools, gaming chat, customer support systems, and notification backbones.

## 🔗 Related concepts
- [Message Queues](../04-high-level-components/01-message-queues.md)
- [Rate Limiting](../04-high-level-components/04-rate-limiting.md)
- [Replication](../03-databases/04-replication.md)
- [Latency vs Throughput](../01-fundamentals/04-latency-vs-throughput.md)

---

## 1. 📌 Requirements
### Functional Requirements
- One-to-one messaging.
- Group messaging.
- Message status: sent, delivered, read.
- Media sharing (image/audio/video/document).
- Online/offline presence.
- Push notifications for offline users.

### Non-Functional Requirements
- Very low latency delivery.
- High availability and reliability.
- Ordered messages per conversation.
- Secure communication (end-to-end encryption).
- Efficient battery and bandwidth use on mobile.

## 2. 📊 Capacity Estimation
Assumptions:
- Daily active users: 1B.
- Average messages per active user/day: 40.
- Total daily messages: 40B.

Average message payload (text):
- Message body + metadata around 300 bytes (rough).
- Storage/day text only: 40B * 300B = 12 TB raw/day.
- With indexes, replicas, backups: much higher.

Connection scale:
- Tens to hundreds of millions of concurrent socket connections possible globally.
- Requires many gateway nodes and region-based routing.

## 3. 🏗️ High-Level Design
Core components:
- Connection Gateway (WebSocket/TCP long connection)
- Auth Service
- Message Service
- Delivery Queue
- Presence Service
- Notification Service
- Media Service
- Conversation Store

```mermaid
flowchart LR
    A[Sender App] --> GW[Gateway]
    GW --> AUTH[Auth]
    GW --> MSG[Message Service]
    MSG --> DB[(Message Store)]
    MSG --> Q[(Delivery Queue)]
    Q --> DG[Delivery Worker/Gateway]
    DG --> B[Receiver App]
    MSG --> P[(Presence Store)]
    MSG --> PN[Push Notification Service]
```

## 4. 🔬 Deep Dive Into Components
### A) Connection Management
- Clients keep persistent connection to closest region.
- Heartbeats detect dead connections.
- Sticky sessions help route user to same gateway when possible.

### B) Message IDs and Ordering
- Use sortable IDs (`conversation_id + timestamp + sequence`).
- Per-conversation ordering guarantee is practical.
- Global ordering is unnecessary and expensive.

### C) Offline Delivery
- If receiver offline, keep undelivered messages in queue/storage.
- On reconnect, fetch pending messages in order.
- Use ack mechanism to mark delivery and remove from pending queue.

### D) Exactly-once vs At-least-once
True exactly-once is expensive.
Practical pattern:
- Deliver at least once.
- Use client/server deduplication by `msg_id`.
- Make operations idempotent.

### E) End-to-End Encryption (E2EE)
- Server should not read plaintext messages.
- Clients encrypt with recipient keys.
- Server routes ciphertext only.

This increases privacy but limits server-side moderation/search features.

## 5. 🗄️ Database Schema
Conversation metadata in SQL:
```sql
CREATE TABLE conversations (
  id BIGINT PRIMARY KEY,
  type VARCHAR(16) NOT NULL,
  created_at TIMESTAMP NOT NULL
);

CREATE TABLE conversation_members (
  conversation_id BIGINT NOT NULL,
  user_id BIGINT NOT NULL,
  joined_at TIMESTAMP NOT NULL,
  PRIMARY KEY (conversation_id, user_id)
);
```

Message store (wide-column/NoSQL style):
```text
Partition key: conversation_id
Clustering key: message_timestamp/message_id
Columns: sender_id, ciphertext_blob, status, created_at
```

Presence store (in-memory):
```text
user_id -> {is_online, gateway_id, last_seen}
```

## 6. 🔌 API Design
### Send Message
```http
POST /api/v1/messages
{
  "conversation_id": "c123",
  "message_id": "m-uuid-1",
  "ciphertext": "...",
  "type": "text"
}
```

### Sync Messages
```http
GET /api/v1/conversations/{id}/messages?after=cursor&limit=100
```

### Ack Message
```http
POST /api/v1/messages/{messageId}/ack
{
  "status": "DELIVERED"
}
```

## 7. ⚠️ Edge Cases and Bottlenecks
- Duplicate sends due to retries.
  Fix: idempotency key + dedupe table.
- Out-of-order delivery on unstable networks.
  Fix: sequence numbers + reorder buffer on client.
- Massive group messages (thousands of users).
  Fix: batched fan-out and async delivery workers.
- Gateway node failure.
  Fix: reconnect to another node; session recovery.
- Regional outage.
  Fix: multi-region active-active with data replication.

## 8. 🧱 Final Architecture Diagram
```mermaid
flowchart TD
    Client1[Sender] --> Edge[Regional Edge]
    Edge --> GW1[Chat Gateway Cluster]
    GW1 --> Auth[Auth]
    GW1 --> MsgSvc[Message Service]
    MsgSvc --> MsgDB[(Message DB)]
    MsgSvc --> Queue[(Delivery Queue)]
    Queue --> Deliver[Delivery Workers]
    Deliver --> GW2[Receiver Gateway Cluster]
    GW2 --> Client2[Receiver]
    MsgSvc --> Presence[(Presence Cache)]
    MsgSvc --> Push[Push Notification Service]
    MsgSvc --> Key[Key Directory Service]
```

> 🌟 **Pro Tip:** Keep chat payload small and move heavy work (media processing, analytics) to async workers to protect message latency.

## 📝 Quick Revision
- WhatsApp-like systems are connection-heavy and latency-sensitive.
- Queue + ack model enables reliable delivery.
- Ordering is usually guaranteed per conversation, not globally.
- End-to-end encryption changes server responsibilities.
- Idempotency is essential to handle retries safely.

## 🎯 Interview Questions
1. **How do you guarantee message order?**  
   Use per-conversation sequencing and ordered reads by message ID/timestamp.
2. **How do you handle offline users?**  
   Store pending messages and push them when user reconnects.
3. **Exactly-once delivery possible?**  
   Practically we do at-least-once with deduplication for near exactly-once behavior.
4. **Why persistent connections?**  
   They reduce handshake overhead and enable low-latency real-time delivery.
5. **How does E2EE affect architecture?**  
   Server routes encrypted blobs and cannot inspect plaintext content.
