# 02 - Database Indexing

## 🔍 What is it?
An index is a data structure that helps database queries find data faster.
Without index, DB may scan every row.

## 🤔 Why do we need it?
As tables grow to millions of rows, full scans become slow.
Indexes improve query speed dramatically for selected columns.

## 🏠 Real-life analogy (Phone book)
A phone book is sorted by name.
To find "Rahul", you jump to R section instead of reading every page.
That shortcut is like an index.

## ⚙️ How does it work?
Most relational databases use **B-Tree indexes**.

Simple idea:
1. Data keys are organized in a tree.
2. Root points to internal nodes.
3. Internal nodes guide search path.
4. Leaf nodes contain references to actual rows.

This gives near-logarithmic lookup time.

```mermaid
flowchart TD
    R[Root: keys 20|50] --> A[Node: 5|12|18]
    R --> B[Node: 25|32|44]
    R --> C[Node: 55|70|90]
```

### Index types (common)
- Primary index (on primary key)
- Secondary index (on other columns)
- Composite index (multiple columns)
- Unique index (enforces uniqueness)

## 💻 Technical Example
Without index:
```sql
SELECT * FROM users WHERE email = 'aisha@example.com';
```
DB may scan all rows.

With index:
```sql
CREATE INDEX idx_users_email ON users(email);
```
Now lookup becomes much faster.

Composite index example:
```sql
CREATE INDEX idx_orders_user_created ON orders(user_id, created_at);
```
Useful for queries like:
```sql
SELECT * FROM orders
WHERE user_id = 42
ORDER BY created_at DESC;
```

## ✅ Pros and ❌ Cons
### ✅ Pros
- Fast read queries.
- Better filtering and sorting performance.
- Can enforce uniqueness.

### ❌ Cons
- Extra storage cost.
- Slower writes (insert/update/delete must update index).
- Too many indexes can hurt overall performance.

## 🧠 When to use it?
- Columns used in `WHERE`, `JOIN`, `ORDER BY`.
- High-read workloads.
- Avoid indexing very low-cardinality fields unless needed.

> 🌟 **Pro Tip:** Start with essential indexes from slow query logs, then tune gradually.

## 🔗 Related concepts
- [SQL vs NoSQL](01-sql-vs-nosql.md)
- [Caching](../02-scalability/03-caching.md)
- [Sharding](03-sharding.md)
- [Design Instagram](../05-real-world-systems/02-design-instagram.md)

## 📝 Quick Revision
- Index is a shortcut structure for fast lookup.
- B-Tree index behaves like a sorted search map.
- Great for reads, but writes become a little slower.
- Index columns used in filtering/sorting/joining.
- Use query logs to pick practical indexes.

## 🎯 Interview Questions
1. **What is a database index?**  
   A structure that speeds up data retrieval.
2. **Why not index every column?**  
   Because indexes consume space and slow writes.
3. **What is B-Tree index?**  
   A balanced tree structure enabling fast searches.
4. **What is composite index?**  
   An index across multiple columns, useful for common query patterns.
5. **How to find missing indexes?**  
   Analyze slow query logs and execution plans.
