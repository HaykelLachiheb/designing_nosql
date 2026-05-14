# Refactored NoSQL Schema — Analytics + High Availability

## New Requirements

1. **Analytics**: Large-scale queries on product trends and sales data
2. **High Availability & Partition Tolerance**: Growing user base demands AP from CAP theorem

## Changes Overview

| Concern | Initial Design | Refactored Design |
|---|---|---|
| Consistency | Strong (majority read/write) | Relaxed for analytics; eventual for catalog |
| Availability | High (replica set) | Higher (multi-DC replication + sharding) |
| Analytics | Not supported | Time-series events + pre-aggregated collections |
| Scalability | Vertical + limited horizontal | Full horizontal sharding |

## Schema Additions & Changes

### A. Time-Series Sales Events Collection (New)

Append-only collection for raw analytics data, sharded by timestamp.

```json
{
  "_id": ObjectId,
  "event_type": "string (indexed)",
  "product_id": "ObjectId (indexed)",
  "user_id": "ObjectId",
  "order_id": "ObjectId",
  "quantity": "Number",
  "unit_price": "Number",
  "total": "Number",
  "category_id": "ObjectId",
  "source": "string",
  "timestamp": "ISODate (indexed)"
}
```

**Shard key:** `timestamp` (range-based sharding for time-series)
**Indexes:** Compound on `(event_type, timestamp)`, compound on `(product_id, timestamp)`

---

### B. Daily Product Aggregations (New — Denormalized)

Pre-computed aggregates updated via scheduled batch jobs (e.g., hourly or daily).

```json
{
  "_id": ObjectId,
  "product_id": "ObjectId (indexed)",
  "date": "string 'YYYY-MM-DD' (indexed)",
  "total_units_sold": "Number",
  "total_revenue": "Number",
  "order_count": "Number",
  "avg_unit_price": "Number",
  "unique_customers": "Number",
  "by_hour": {
    "00": { "units": 0, "revenue": 0 },
    "01": { "units": 0, "revenue": 0 }
  },
  "created_at": "ISODate"
}
```

**Shard key:** `product_id`
**Indexes:** Compound on `(date, product_id)`, compound on `(product_id, date)`

---

### C. Global Dashboard Aggregations (New — Denormalized)

```json
{
  "_id": ObjectId,
  "date": "string 'YYYY-MM-DD' (unique, indexed)",
  "total_revenue": "Number",
  "total_orders": "Number",
  "total_products_sold": "Number",
  "new_users": "Number",
  "top_categories": [
    { "category_id": "ObjectId", "revenue": "Number", "units_sold": "Number" }
  ],
  "top_products": [
    { "product_id": "ObjectId", "revenue": "Number", "units_sold": "Number" }
  ],
  "created_at": "ISODate"
}
```

---

### D. Orders Collection — Refactored for Sharding

Updated to support sharding as the primary high-availability strategy.

```json
{
  "_id": ObjectId,
  "order_number": "string (unique, indexed)",
  "user_id": "ObjectId",
  "status": "string",
  "shipping_address": { ... },
  "items": [ ... ],
  "subtotal": "Number",
  "tax": "Number",
  "shipping_cost": "Number",
  "total": "Number",
  "payment_status": "string",
  "delivery_status": "string",
  "delivery_estimated": "ISODate",
  "delivered_at": "ISODate",
  "created_at": "ISODate",
  "updated_at": "ISODate"
}
```

**Shard key:** `user_id` (ensures all orders for a user land on the same shard, enabling efficient user-order queries)
**Replication:** Factor = 3 across 3 availability zones (multi-DC)

---

### E. Products Collection — Refactored for Replication

Product catalog is read-mostly; scaled via read replicas.

**Replication:** Factor = 3; primary handles writes, secondaries serve reads.
**Read preference:** `secondaryPreferred` — offload reads to replicas, preserving primary write capacity.
**Shard key:** `category_id` (distributes product catalog evenly across shards)

---

### F. New Indexes for Analytics Queries

| Collection | Index | Purpose |
|---|---|---|
| `sales_events` | `(event_type, timestamp)` | Filter event type over date range |
| `sales_events` | `(product_id, timestamp)` | Product trend over time |
| `daily_product_agg` | `(date, product_id)` | Daily snapshot lookups |
| `orders` | `(created_at, status)` | Sales trend extraction |

## Scalability & Availability Strategy

### Sharding

| Collection | Shard Key | Rationale |
|---|---|---|
| `orders` | `user_id` | Collocates user's orders on one shard |
| `products` | `category_id` | Even distribution across categories |
| `sales_events` | `timestamp` | Range queries on time windows hit minimal shards |

### Replication

- Replication factor = 3 across 3 data centers (active-active)
- **Read concern** `available` for analytics and product catalog (eventual consistency)
- **Write concern** `majority` for orders (durability guarantee)
- **Write concern** `w: 1` for sales_events (high write throughput, acceptable loss)

### Consistency Trade-offs

| Data | Consistency Level | Rationale |
|---|---|---|
| Orders | Strong (majority) | Customer trust requires accurate status |
| Products | Eventual (read from secondaries) | Small propagation delay is acceptable |
| Sales events | Eventual (w:1) | Analytics tolerate some loss/delay |
| Aggregations | Tunable (eventual) | Recalculated nightly if needed |
