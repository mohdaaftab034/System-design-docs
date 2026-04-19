# 01 - Message Queues

## 🔍 What is it?
A message queue is a buffer between services.
Producers send messages, and consumers process them later.

## 🤔 Why do we need it?
Direct service-to-service calls can fail when receiver is busy or down.
Queues decouple services and smooth traffic spikes.

## 🏠 Real-life analogy (Restaurant orders)
In a busy restaurant, waiter puts orders into an order queue.
Kitchen picks orders one by one. Customers are not blocked by kitchen speed.
Queue prevents chaos.

## ⚙️ How does it work?
1. Producer publishes message to queue/topic.
2. Queue stores message durably (depending on setup).
3. Consumer reads and processes message.
4. Consumer acknowledges success.
5. Failed messages can be retried or sent to dead-letter queue.

```mermaid
flowchart LR
    P[Producer Service] --> Q[(Message Queue)]
    Q --> C1[Consumer Worker 1]
    Q --> C2[Consumer Worker 2]
    C1 --> DB[(Database)]
    C2 --> DB
```

### Kafka vs RabbitMQ (simple)
- **Kafka:** high-throughput event streaming, durable logs, replay support.
- **RabbitMQ:** flexible routing, queues/exchanges, easy for task distribution.

## 💻 Technical Example
Pseudo-producer:
```pseudo
message = {"order_id": 101, "event": "payment_success"}
queue.publish("orders", message)
```

Pseudo-consumer:
```pseudo
while true:
    msg = queue.consume("orders")
    try:
        process(msg)
        queue.ack(msg)
    except:
        queue.retry_or_dead_letter(msg)
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Decouples services.
- Handles spikes using buffering.
- Enables async workflows.

### ❌ Cons
- Added operational complexity.
- Eventual consistency challenges.
- Message ordering and duplicates need careful handling.

## 🧠 When to use it?
- Email sending, notifications, order processing.
- Any async job not required in immediate API response.
- Systems with bursty workloads.

> 🌟 **Pro Tip:** Make consumers idempotent so repeated messages do not break data.

## 🔗 Related concepts
- [Caching](../02-scalability/03-caching.md)
- [CAP Theorem](../03-databases/05-cap-theorem.md)
- [Rate Limiting](04-rate-limiting.md)
- [Design Uber](../05-real-world-systems/05-design-uber.md)

## 📝 Quick Revision
- Queue is a buffer between producer and consumer.
- It improves resilience and spike handling.
- Kafka is strong for streaming; RabbitMQ is strong for task routing.
- Retries and dead-letter queues are important.
- Idempotent consumers prevent duplicate side effects.

## 🎯 Interview Questions
1. **Why use message queues?**  
   To decouple services and process tasks asynchronously.
2. **Kafka vs RabbitMQ quickly?**  
   Kafka for high-throughput streams, RabbitMQ for flexible queue routing.
3. **What is dead-letter queue?**  
   A queue for messages that fail after retries.
4. **What is idempotency in consumers?**  
   Processing same message multiple times gives same final result.
