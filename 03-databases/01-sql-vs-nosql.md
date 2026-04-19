# 01 - SQL vs NoSQL

## 🔍 What is it?
- **SQL databases** store structured data in tables with fixed schema.
- **NoSQL databases** store flexible data models (document, key-value, column, graph).

## 🤔 Why do we need it?
Different products have different data needs.
No single database type is best for every case.

## 🏠 Real-life analogy
Think of school records:
- SQL is like a strict form with fixed columns (name, class, roll number).
- NoSQL is like a flexible notebook where different pages can have different fields.

## ⚙️ How does it work?
### SQL basics
1. Define schema.
2. Insert rows into tables.
3. Use joins for relationships.
4. Strong consistency and ACID transactions.

### NoSQL basics
1. Store semi-structured/unstructured data.
2. Scale horizontally more easily in many systems.
3. Schema can evolve faster.
4. Often tuned for specific access patterns.

```mermaid
flowchart LR
    A[App] --> B{Need strict relations?}
    B -->|Yes| C[SQL]
    B -->|No/Flexible| D[NoSQL]
```

## 💻 Technical Example
SQL query:
```sql
SELECT u.id, u.name, o.total
FROM users u
JOIN orders o ON u.id = o.user_id
WHERE u.id = 42;
```

NoSQL document (JSON):
```json
{
  "userId": 42,
  "name": "Aisha",
  "orders": [
    {"id": "o1", "total": 210},
    {"id": "o2", "total": 99}
  ]
}
```

### Decision table: When SQL, when NoSQL?
| Scenario | Better Choice | Why |
|---|---|---|
| Banking transactions | SQL | Strong ACID and consistency |
| E-commerce product catalog | NoSQL (Document) | Flexible fields, easy evolution |
| Complex joins/reporting | SQL | Powerful query language |
| Huge write scale logs/events | NoSQL (Column/Key-Value) | Horizontal scaling pattern |
| Social feed timelines | NoSQL + cache | Fast reads/writes at scale |

## ✅ Pros and ❌ Cons
### SQL
✅ Strong consistency and transactions  
✅ Mature query language and tooling  
✅ Great for relational data  
❌ Schema changes can be slower  
❌ Horizontal scaling can be harder

### NoSQL
✅ Flexible schema  
✅ Often easier horizontal scaling  
✅ Good for specific high-scale use cases  
❌ Can have weaker consistency models  
❌ Query patterns can be limited depending on type

## 🧠 When to use it?
- Use SQL when data integrity and relationships are critical.
- Use NoSQL when schema changes quickly or scale patterns demand it.
- Many real systems use both (polyglot persistence).

> 🌟 **Pro Tip:** Choose database based on access patterns first, not hype.

## 🔗 Related concepts
- [Database Indexing](02-database-indexing.md)
- [Sharding](03-sharding.md)
- [Replication](04-replication.md)
- [CAP Theorem](05-cap-theorem.md)

## 📝 Quick Revision
- SQL is structured and relation-friendly.
- NoSQL is flexible and often scale-friendly.
- There is no universal winner.
- Pick based on consistency, query needs, and growth pattern.
- Many production systems combine SQL and NoSQL.

## 🎯 Interview Questions
1. **SQL vs NoSQL in short?**  
   SQL favors structure and joins; NoSQL favors flexibility and scale patterns.
2. **When choose SQL?**  
   Financial systems, strict integrity, and relational workloads.
3. **When choose NoSQL?**  
   Rapidly changing schema, massive scale, and denormalized access patterns.
4. **Can we use both in one product?**  
   Yes, very common in real-world architectures.
5. **What is polyglot persistence?**  
   Using multiple database types for different needs in one system.
