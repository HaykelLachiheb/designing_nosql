# Reflection Report — NoSQL Schema Refactor

## Challenges During Schema Refactor

The primary challenge was reconciling the analytical query requirements with the operational (OLTP) schema. The initial schema was optimized for point lookups — find a product, fetch an order — not for scanning millions of documents to compute aggregate trends. Introducing a separate time-series collection (`sales_events`) meant duplicating data and managing eventual consistency between the OLTP and analytics paths.

Another challenge was deciding the shard key for orders. A poor choice could create hot spots or cross-shard queries. `user_id` was selected because it collocates a user's orders on one shard, but it risks uneven distribution if some users generate vastly more orders than others. Similarly, choosing `category_id` for products could skew if one category dominates sales.

Managing denormalization complexity was also difficult. Pre-aggregated collections must be kept in sync with raw data, requiring scheduled batch jobs and raising the possibility of stale dashboards.

## Impact of New Requirements on Design Decisions

The analytics requirement forced a shift from a purely normalized document design to a polyglot approach: operational data stays in MongoDB documents, while analytics data is duplicated into time-series and pre-aggregated collections. This introduced a clear **trade-off**: increased storage and write amplification in exchange for dramatically faster analytical queries (milliseconds instead of minutes for range scans).

The high-availability requirement pushed the system toward the **AP side of CAP**. The initial design used `majority` read concern for strong consistency everywhere. The refactored design relaxes this: products and sales events use eventual consistency, while only critical order status data keeps strong guarantees. Multi-data-center replication with a factor of 3 ensures the system survives entire data center failures.

## How the Refactor Improved the System

- **Scalability**: Sharding distributes data across nodes horizontally. Each collection's shard key was chosen to match its dominant query pattern, avoiding cross-shard operations.
- **Availability**: Multi-DC replication with a factor of 3 ensures the application stays online even if two data centers fail. Reads can be served from any replica in any DC.
- **Query Performance**: Pre-aggregated collections reduce dashboard queries from full-table scans spanning terabytes to single-document lookups. Time-series sales events support efficient range-based analytics without impacting the operational order collection.
- **Write Throughput**: Relaxed write concerns (`w:1`) for analytics data and append-only inserts eliminate lock contention, supporting the required thousands of TPS.
