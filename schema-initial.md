# Initial NoSQL Schema Design — E-Commerce Application

## Database Choice: MongoDB (Document-Based)

Why MongoDB:
- Flexible document model fits e-commerce entities well
- Built-in full-text search indexes for product catalog
- Native sharding and replication for scalability
- High write throughput with support for thousands of TPS

## Key Entities & Collections

### 1. `users`

```json
{
  "_id": ObjectId,
  "email": "string (unique, indexed)",
  "name": "string",
  "password_hash": "string",
  "addresses": [
    {
      "label": "string",
      "street": "string",
      "city": "string",
      "zip": "string",
      "country": "string",
      "is_default": "boolean"
    }
  ],
  "created_at": "ISODate",
  "updated_at": "ISODate"
}
```

**Indexes:** `email` (unique)

---

### 2. `products`

```json
{
  "_id": ObjectId,
  "name": "string",
  "slug": "string (unique, indexed)",
  "description": "string",
  "category_id": "ObjectId (indexed)",
  "tags": ["string (indexed multi-key)"],
  "price": "Number",
  "currency": "string",
  "stock": "Number",
  "images": ["string"],
  "attributes": { "key": "value" },
  "rating_avg": "Number",
  "rating_count": "Number",
  "created_at": "ISODate",
  "updated_at": "ISODate"
}
```

**Indexes:**
- `slug` (unique)
- `category_id`
- `tags` (multi-key)
- **Text index** on `name`, `description`, `tags` — enables full-text search for product browsing
- Compound index on `(category_id, price)` — supports filtered browsing

---

### 3. `categories`

```json
{
  "_id": ObjectId,
  "name": "string",
  "slug": "string (unique, indexed)",
  "parent_id": "ObjectId (indexed, nullable)",
  "path": "string",
  "created_at": "ISODate"
}
```

**Indexes:** `slug` (unique), `parent_id`

---

### 4. `orders`

```json
{
  "_id": ObjectId,
  "order_number": "string (unique, indexed)",
  "user_id": "ObjectId (indexed)",
  "status": "string (indexed)",
  "shipping_address": {
    "street": "string",
    "city": "string",
    "zip": "string",
    "country": "string"
  },
  "items": [
    {
      "product_id": "ObjectId",
      "product_name": "string",
      "unit_price": "Number",
      "quantity": "Number",
      "subtotal": "Number"
    }
  ],
  "subtotal": "Number",
  "tax": "Number",
  "shipping_cost": "Number",
  "total": "Number",
  "payment_status": "string (indexed)",
  "delivery_status": "string (indexed)",
  "delivery_estimated": "ISODate",
  "delivered_at": "ISODate",
  "created_at": "ISODate",
  "updated_at": "ISODate"
}
```

**Indexes:**
- `order_number` (unique)
- `user_id` — fast lookup of user order history
- `status` — filter orders by status
- Compound index on `(status, created_at)` — efficient admin queries
- `delivery_status` — track delivery pipeline

## Design Decisions

### Query Pattern Support

| Query Pattern | Index / Strategy |
|---|---|
| Browse/search products | Text index on name, description, tags |
| Filter by category + price | Compound index on (category_id, price) |
| View order history | Index on user_id |
| Track order status | Compound index on (status, created_at) |
| Admin dashboard by status | Index on status |

### Scalability

- **Write scalability:** Orders are insert-heavy; documents allow atomic writes per order. MongoDB handles thousands of writes/second on a single replica set.
- **Read scalability:** Product catalog is read-heavy; indexes and in-memory working sets keep reads fast.
- **Denormalization:** Product name and price are embedded in order items to preserve historical snapshot and avoid joins.

### Consistency

- Orders use **single-document atomicity** — all items, totals, and status in one document guarantees ACID within a single order.
- Product stock updates use **atomic operators** (`$inc`) to prevent overselling.
- Default read concern is **majority** for orders (strong consistency), **available** for products (eventual consistency = faster reads).

### Throughput (Thousands of TPS)

- MongoDB replica sets can handle 5k–15k writes/second with appropriate hardware.
- Adding secondary read replicas distributes read load for the product catalog.
- Write-heavy order collection can be sharded across `user_id` when the replica set is saturated.
