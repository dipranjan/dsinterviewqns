---
description: "Prepare for SQL database design and distributed data interviews: normalization, star vs. snowflake schemas, sharding, partitioning, and CAP theorem."
---

# Database Design & Distributed Data

When most folks picture data science, they imagine sleek neural nets and fancy dashboards—not arguing over whether a table belongs in Third Normal Form. Yet in real-world jobs (especially at startups or lean analytics teams), data scientists regularly design schemas, tune sluggish tables, and reason about distributed storage. Knowing how databases work under the hood will save you from writing queries that accidentally melt a production cluster—and it shows up frequently in interviews!

---

## Keys & Referential Integrity

Relational databases stay organized by splitting entities into separate tables and linking them with **keys**.

* **Primary Key (PK):** A column (or combination of columns, called a **composite key**) that uniquely identifies every single row in a table.
  * Cannot contain `NULL`s or duplicates.
  * A table can have **at most one** primary key.
  * Usually indexed automatically by the database engine.
  * **Traits of a great primary key:**
    1. **Uniqueness:** No two rows ever share the same key.
    2. **Stability:** It shouldn't change over time (an immutable `user_id` beats an `email` address or `username`).
    3. **Irreducibility (Minimality):** If it's a composite key, removing any column from it breaks uniqueness.
* **Foreign Key (FK):** A column (or set of columns) in a *child* table that points to the primary key (or a unique candidate key) in a *parent* table.
  * Can appear multiple times (duplicates allowed) and can be `NULL` unless constrained otherwise.
  * A table can have zero, one, or many foreign keys.
  * **Referential Integrity:** The rule that every non-null foreign key value must match an existing primary key in the parent table. It prevents "orphan" records (like an order belonging to a deleted customer) using constraints such as `ON DELETE RESTRICT` or `ON DELETE CASCADE`.

| Property | Primary Key | Foreign Key |
|---|---|---|
| Can consist of multiple columns? | Yes (composite key) | Yes |
| Duplicate values allowed? | No | Yes |
| `NULL` values allowed? | No | Yes (unless `NOT NULL`) |
| Uniquely identifies rows in its table? | Always | Not necessarily |
| Max allowed per table | 1 | 0 or more |
| Automatically indexed? | Usually yes | Usually no (you should add one if you join on it!) |

### Cardinality (Table Relationships)

When linking a parent table and a child table, relationships fall into four flavors:

| Relationship | Meaning | Example | How It's Modeled |
|---|---|---|---|
| **One-to-One (1:1)** | 1 parent row $$\leftrightarrow$$ at most 1 child row | `users` $$\leftrightarrow$$ `user_passports` | `UNIQUE` foreign key on child |
| **One-to-Many (1:N)** | 1 parent row $$\leftrightarrow$$ many child rows | `users` $$\leftrightarrow$$ `orders` | FK `user_id` on `orders` |
| **Many-to-One (N:1)** | Mirror image of 1:N from the child's viewpoint | `orders` $$\leftrightarrow$$ `users` | Same FK `user_id` on `orders` |
| **Many-to-Many (M:N)** | Many rows on both sides | `students` $$\leftrightarrow$$ `courses` | A **bridge/junction table** (`enrollments`) holding FKs to both |

---

## Normalization vs. Denormalization

**Normalization** is the art of organizing tables to eliminate redundant data and prevent insert, update, and delete anomalies. Think of it as the "store every fact in exactly one place" rule.

The three classic normal forms build on each other like nesting dolls:

1. **First Normal Form (1NF) — Atomic Cells:** Every column holds a single atomic value (no comma-separated lists or nested arrays), and every row is unique.
   * *Violation:* `order_id = 10, items = "mug, hoodie"`
   * *Fix:* One row per `(order_id, item)` pair.
2. **Second Normal Form (2NF) — No Partial Dependencies:** Already in 1NF, and every non-key column depends on the **entire** primary key (relevant when you have a composite primary key).
   * *Violation:* In `(order_id, product_id) -> (quantity, product_name)`, `product_name` depends only on `product_id`, not on `order_id`.
   * *Fix:* Move `product_name` to a `products` table keyed by `product_id`.
3. **Third Normal Form (3NF) — No Transitive Dependencies:** Already in 2NF, and no non-key column depends on another non-key column ("the key, the whole key, and nothing but the key").
   * *Violation:* In `orders(order_id, customer_id, customer_city)`, `customer_city` depends on `customer_id`, not directly on `order_id`.
   * *Fix:* Move `customer_city` into a `customers` table keyed by `customer_id`.

### The Denormalization Trade-off

If normalization is so clean, why doesn't everyone stop at 3NF and call it a day? **Join cost.**

* **Normalized (OLTP / App Backends):** Fast, safe writes (updating a user's city touches one row in `customers`), minimal duplicate storage, strong integrity. Downside: analytical queries have to stitch together 5–10 tables with expensive `JOIN`s.
* **Denormalized (OLAP / Analytics Warehouses):** Deliberately duplicates columns (e.g., storing `category_name` or `customer_country` directly on a wide fact table) to eliminate joins and turbocharge read queries. Storage is cheap; compute and analyst patience are expensive!

---

## Indexes: Clustered vs. Non-Clustered

Without an index, finding a row in a 100-million-row table forces a **full table scan**—$$O(N)$$ time, like flipping through a textbook page by page to find the word "eigenvalue." An **index** is typically a **B-tree** structure built on selected columns that shrinks lookups down to $$O(\log N)$$ time (usually just 4–5 tree hops for millions of rows).

### Clustered vs. Non-Clustered

| Feature | Clustered Index | Non-Clustered Index |
|---|---|---|
| **Physical Storage** | Sorts and stores the **actual table rows** on disk in index order | Stored **separately** from the table; holds key values + pointers (row locators) to the actual rows |
| **Count per Table** | **Only 1** (rows can only be physically sorted one way) | **Many** (e.g., indexes on `email`, `signup_date`, `city`) |
| **Read Speed** | Fastest for range queries & primary-key lookups (no extra hop) | Slightly slower (requires an extra lookup step via pointer, unless it's a covering index) |
| **Storage Footprint** | No separate copy of the table | Consumes extra disk/memory for each index |
| **Write Impact** | `INSERT`/`UPDATE` on the key may require shifting physical rows (page splits) | Must update the separate B-tree on every write |

### Write vs. Read Trade-offs

Indexes are not free lunch—they trade **write speed and disk space** for **read speed**:

* **Write-heavy (OLTP):** Every `INSERT`, `UPDATE`, or `DELETE` must update not just the table, but *every* index attached to it. Over-indexing slows writes to a crawl.
* **Read-heavy (OLAP / Reporting):** Data is loaded in batches and queried constantly with `WHERE`, `JOIN`, `GROUP BY`, and `ORDER BY`. Generous indexing on filter and join keys pays massive dividends.

---

## Views & Materialized Views

* **View (Virtual Table):** A saved SQL `SELECT` query with a name. It stores **no data on disk**—every time you query the view, the database runs the underlying query fresh.
  * *Why use it?* Abstracts complex multi-table joins, enforces row/column security (e.g., hiding `ssn` or `salary` from analysts), and avoids duplicating logic across dashboards.
* **Materialized View:** A view whose query results are **physically stored on disk** like a cached table.
  * *Trade-off:* Reads are instantaneous because heavy joins and aggregations are precomputed, but it consumes storage and can serve **stale data** until you refresh it (on a schedule or trigger).

---

## ACID, BASE & the CAP Theorem

When data lives across multiple servers—or supports thousands of concurrent users—you need clear guarantees about correctness and availability.

### ACID (Relational / OLTP Gold Standard)

1. **Atomicity:** All-or-nothing. Either every step in a transaction succeeds, or the whole thing rolls back (no half-completed bank transfers!).
2. **Consistency:** Every committed transaction moves the database from one valid state to another, respecting all types, constraints, and foreign keys.
3. **Isolation:** Concurrent transactions don't step on each other's toes—intermediate uncommitted states stay hidden according to the chosen isolation level.
4. **Durability:** Once committed, data survives crashes and power outages (thanks to write-ahead logs on disk).

### The CAP Theorem

In a distributed data store, you can guarantee at most **two** of the following three properties simultaneously:

* **Consistency (C):** Every read returns the most recent write (all nodes agree on the same truth).
* **Availability (A):** Every request to a non-failing node receives a valid (non-error) response, even if it might be slightly stale.
* **Partition Tolerance (P):** The cluster keeps operating even when network links between nodes drop or delay messages.

Because network partitions *will* eventually happen in distributed systems, the real architectural choice is between **CP** and **AP**:

* **Choose CP (Consistency > Availability):** Financial ledgers or payment apps (like Venmo/WhatsApp Pay). Better to reject a transfer with "Please retry" than allow someone to double-spend \$100 across two partitioned nodes.
* **Choose AP (Availability > Consistency):** Social media feeds and like counts (like Instagram). Showing a post with 57,486 likes instead of 57,598 for a few seconds won't hurt anyone—keeping the feed snappy matters far more.
* **CA systems** (traditional single-node PostgreSQL/MySQL) prioritize consistency and availability on one machine, without distributed partition tolerance.

### BASE (NoSQL Consistency Model)

The laid-back cousin of ACID used by many distributed NoSQL systems:

* **Basically Available:** The system always responds (no hangs during partial outages), though data might be slightly stale.
* **Soft State:** Data state may shift over time even without new user writes as background syncs catch up.
* **Eventual Consistency:** Once writes stop, all replicas will *eventually* converge to the same value—just with no strict millisecond deadline.

---

## Relational (SQL) vs. NoSQL Databases

| Dimension | Relational (SQL) | NoSQL |
|---|---|---|
| **Examples** | PostgreSQL, MySQL, SQL Server | MongoDB, Redis, Cassandra, Neo4j |
| **Schema** | Fixed, predefined tables & columns | Flexible / schema-on-read (varies by family) |
| **Consistency** | Strong (ACID) | Tunable, often BASE / eventual consistency |
| **Scaling** | Great at vertical scaling; harder to shard horizontally | Built for horizontal scaling across commodity nodes |
| **Best For** | Structured data, complex joins, transactions | Rapidly evolving schemas, unstructured data, massive write throughput, graphs |

### The Four Flavors of NoSQL

1. **Key-Value Stores (e.g., Redis, DynamoDB):** Giant distributed hash maps. Blazing $$O(1)$$ lookups by key—great for caching, sessions, and counters.
2. **Document Stores (e.g., MongoDB):** Each record is a self-contained JSON/BSON document supporting nested arrays and varying fields across records.
3. **Columnar / Wide-Column Stores (e.g., Cassandra, Bigtable):** Group data by column families rather than rows, making writes fast and column-level scans super efficient.
4. **Graph Databases (e.g., Neo4j):** Store entities (nodes) and their relationships (edges) as first-class citizens with direct pointers—no agonizing multi-hop self-joins for friend-of-a-friend or fraud-ring queries.

---

## Scaling, Sharding & MapReduce

### Vertical vs. Horizontal Scaling

* **Vertical Scaling (Scaling Up):** Buy a beefier machine with more CPU, RAM, and faster SSDs.
  * *Pros:* Zero code or architecture changes.
  * *Cons:* Hits hardware ceilings fast and gets eye-wateringly expensive at the top end; single point of failure.
* **Horizontal Scaling (Scaling Out):** Add more commodity machines (nodes) to a cluster.
  * *Pros:* Cheaper hardware, near-limitless scale, better fault tolerance.
  * *Cons:* Distributed systems headaches—network latency, node failures, and keeping data consistent.

### Sharding (Horizontal Partitioning)

**Sharding** splits a giant table's rows across multiple independent nodes (**shards**). Every shard keeps the same columns/schema, but each holds a disjoint subset of rows. Common routing strategies:

* **Range Sharding:** E.g., `user_id` 1–1M on Shard 1, 1M–2M on Shard 2 (or A–M vs. N–Z). Simple, but prone to **hotspots** (far more words start with `S` than `X`, and new signups all hammer the latest ID range!).
* **Hash Sharding:** Compute `hash(key) % num_shards` to spread rows evenly. Great load balance, *until* you add a new server—changing `num_shards` forces reshuffling almost every row!
* **Consistent Hashing:** Maps both keys and nodes onto a logical hash ring so adding or removing a node only moves roughly $$\frac{1}{k}$$ of the keys instead of everything.
* **Lookup Table:** A directory mapping keys to shard IDs. Super flexible, but the lookup service itself can become a bottleneck.

### MapReduce & Distributed Processing

**MapReduce** is a batch-processing paradigm for crunching massive datasets across a cluster in four steps:

1. **Split:** Slice the raw dataset into chunks and spread them across worker nodes.
2. **Map:** Each worker transforms its local chunk into `<key, value>` pairs (e.g., `("data", 1)` for every word).
3. **Shuffle (The Secret Sauce!):** Redistribute pairs across the network so **every pair with the exact same key lands on the same worker node**. Why does this matter? It maximizes **data locality** so reducers don't have to chatter across the network mid-aggregation.
4. **Reduce:** Each worker aggregates the values for its assigned keys locally (e.g., summing all `1`s for `"data"`).

In practice, **Hadoop** pairs **HDFS** (distributed storage & replication), **MapReduce** (disk-based batch compute), and **YARN** (cluster resource scheduling). **Apache Spark** evolved this model by keeping intermediate data in **RAM** and executing workflows as Directed Acyclic Graphs (**DAGs**)—dramatically faster for iterative analytics and ML workloads, at the cost of higher memory requirements.

---

## Questions

<details>

<summary>[FACEBOOK] Database Views vs. Tables</summary>

What is a database view, and what advantages do views offer compared to standard tables?

**Answer**

A **view** is essentially a saved `SELECT` query that behaves like a virtual table. Unlike a physical table, a standard view does **not** store rows on disk—whenever you query it, the database executes the underlying `SELECT` statement on the fly against the base tables. (If the base tables change, querying the view immediately reflects those updates.)

**Three key advantages over duplicating data into new tables:**

1. **Abstraction & Cleaner Workflows:** You can hide gnarly 5-table joins, filter rules, and business metric definitions (e.g., `active_subscribers_view`) behind a single clean interface so analysts don't reinvent logic—or introduce subtle bugs—in every query.
2. **Data Security & Access Control:** Views let you expose only specific columns or filtered rows (for example, sharing `user_id` and `country` while masking `email` and `phone_number`) without granting direct access to the raw underlying table.
3. **Minimal Storage Overhead:** Because standard views store only the query definition rather than a full physical copy of the data, they save disk space and never drift out of sync with the source tables. *(Note: If a view's query is too slow to recompute on every read, you can upgrade to a **materialized view**, trading extra disk space and periodic refreshes for fast cached reads.)*

</details>

<details>

<summary>[EXPEDIA] Indexing Trade-offs in Write-Heavy vs. Read-Heavy Systems</summary>

Suppose you manage a database where most queries are `INSERT`s, `UPDATE`s, and `DELETE`s. How would that shape your indexing strategy? How would your answer change if the workload were mostly `SELECT`s and `JOIN`s instead?

**Answer**

An index is like the index at the back of a textbook: it makes finding a topic super fast, *unless* someone keeps inserting and deleting paragraphs on every page and you have to rewrite the back of the book every single time!

1. **Write-Heavy Workloads (OLTP — `INSERT` / `UPDATE` / `DELETE`):**
   * Every time a row is added, modified, or removed, the database must update **both** the base table **and** every index referencing the affected columns (updating B-tree pointers, handling page splits, etc.).
   * **Decision:** Keep indexes **lean**. Stick to essential primary key, unique, and critical foreign key/lookup indexes, and drop unused or redundant indexes so write latency stays low.
2. **Read-Heavy Workloads (OLAP / Analytics — `SELECT` / `JOIN`):**
   * Writes happen infrequently (often in scheduled batches), while analysts and dashboards constantly filter, sort, and join large tables.
   * **Decision:** Add indexes **generously** on columns frequently used in `WHERE` filters, `JOIN` keys, `GROUP BY`, and `ORDER BY` clauses. Turning an $$O(N)$$ full table scan into an $$O(\log N)$$ index lookup dramatically speeds up queries, and the minor extra write overhead during batch loads is well worth it.

</details>

<details>

<summary>[MICROSOFT] What Makes a Good Primary Key?</summary>

What is a primary key in a relational database, and what characteristics define a good primary key?

**Answer**

A **primary key** is a column (or minimal combination of columns, known as a **composite primary key**) that uniquely identifies each row in a table. By definition, primary key values cannot be duplicated and cannot be `NULL`.

**Three hallmarks of a good primary key:**

1. **Uniqueness:** Every row must have a distinct value—otherwise you can't reliably reference, update, or join a specific record.
2. **Stability (Immutability):** A primary key should never change over the lifetime of a row. Using something mutable like `email` or `phone_number` means updating it ripples through every foreign key referencing it. Surrogate keys (like auto-incrementing integers or UUIDs) excel here.
3. **Irreducibility (Minimality):** If the key is composite (made of multiple columns), every column in it must be strictly necessary. If you can drop a column and the remaining columns still uniquely identify every row, the original key was bloated and harder to index/join efficiently.

*(Bonus interview point: Keep primary keys **compact**, such as `BIGINT` rather than long strings, since foreign keys in child tables and non-clustered indexes store copies of the primary key!)*

</details>

<details>

<summary>[AMAZON] Relational (SQL) vs. NoSQL Databases</summary>

Compare the advantages and disadvantages of relational (SQL) databases versus NoSQL databases.

**Answer**

Choosing between SQL and NoSQL is really choosing between **strict structure + strong guarantees** versus **schema flexibility + horizontal scale**.

| Dimension | Relational (SQL) | NoSQL |
|---|---|---|
| **Pros** | - **Strong data integrity:** Predefined schemas, foreign keys, and **ACID** transactions prevent bad/partial data.<br>- **Rich querying:** Standardized SQL makes complex multi-table `JOIN`s and ad-hoc analytics straightforward.<br>- **Great for structured data** and vertical scaling early on. | - **Flexible schemas:** Easily store nested, semi-structured, or rapidly changing data (e.g., JSON documents) without painful migrations.<br>- **Built for horizontal scale:** Sharding across cheap commodity servers is native.<br>- **High availability & speed** for simple key/document/graph lookups. |
| **Cons** | - **Rigid schema:** Altering columns on billion-row tables can cause locks/downtime.<br>- **Harder to scale horizontally:** Distributed joins and cross-shard ACID transactions are complex and slow. | - **Weaker consistency:** Many follow **BASE** (eventual consistency), so reads may lag slightly behind writes.<br>- **Limited ad-hoc querying:** Most lack full SQL `JOIN`s, pushing join/aggregation logic into application code.<br>- **Fragmented tooling:** Every NoSQL engine has its own query API. |

**Rule of thumb:** Default to **SQL** for transactional business data, financial records, and analytics where relationships and consistency matter. Reach for **NoSQL** when dealing with massive write scale, evolving/nested payloads, caching (key-value), or deeply connected networks (graph).

</details>

<details>

<summary>[CAPITAL ONE] Random Data Shuffling with MapReduce</summary>

Suppose you want to build a MapReduce job that acts as a random shuffle operator—taking a dataset as input and outputting the exact same rows in a random order. Describe the algorithm's steps at a high level.

**Answer**

MapReduce naturally groups records by **key** during its shuffle phase—so the clever trick is to slap a **random key** onto every row during the Map step!

**Step-by-step MapReduce pipeline:**

1. **Split:** The distributed file system splits the input dataset into chunks across worker nodes.
2. **Map:** For each input `row`, generate a random key—for example, a random integer $$r \in \{1, 2, \dots, k\}$$ (where $$k$$ is the number of reducers, or a large random float/UUID for finer-grained mixing)—and emit `(r, row)`.
3. **Shuffle & Sort:** MapReduce routes all pairs sharing the same random key `r` to the corresponding reducer node (sorting by `r` along the way). Because keys were assigned uniformly at random, rows from all over the original file are thoroughly mixed together!
4. **Reduce:** Each reducer receives `(r, [rows...])` and simply emits each `row` without modifying it (dropping the temporary random key `r`).

*(Pro tip: Assigning each row a random float in $$[0, 1)$$ or random UUID as the key ensures that even *within* a single reducer, rows are ordered randomly by the shuffle's key-sort rather than staying in their original arrival order!)*

</details>

<details>

<summary>[KPMG] Foreign Keys, Primary Keys & Cardinality</summary>

Explain what a foreign key is, how it relates to a primary key, and why cardinality matters when setting them up.

**Answer**

A **foreign key (FK)** is a column (or group of columns) in a **child** table that points directly to the **primary key (PK)** (or a unique candidate key) in a **parent** table.

* **How they work together:** Suppose `users` has primary key `user_id`, and `orders` has a `user_id` column marked as a foreign key referencing `users(user_id)`. The database enforces **referential integrity**: you cannot insert an order for a `user_id` that doesn't exist in `users`, and you can't accidentally delete a user who still has orders (unless configured with `ON DELETE CASCADE` or `SET NULL`).
* **Why cardinality matters:** Cardinality describes how many rows on one side map to rows on the other, which dictates **where** the foreign key lives:
  1. **One-to-One (1:1):** E.g., `users` and `user_profiles`. Place the FK on one table *and* add a `UNIQUE` constraint on it so a parent row can't be referenced twice.
  2. **One-to-Many (1:N) / Many-to-One (N:1):** E.g., one user places many orders. The FK *always* goes on the **"many" (child)** side (`orders.user_id`), pointing to the **"one" (parent)** side (`users.user_id`).
  3. **Many-to-Many (M:N):** E.g., `users` can belong to many `groups`, and `groups` have many `users`. Neither table can hold a single FK cleanly, so you introduce a **junction/bridge table** (e.g., `group_memberships`) containing *two* foreign keys—one to `users` and one to `groups`.

</details>

<details>

<summary>[MICROSOFT] Clustered vs. Non-Clustered Indexes</summary>

What are clustered and non-clustered indexes, and how do they compare?

**Answer**

Both use B-tree structures to avoid slow full-table scans, but they differ in **where the actual table rows live**:

* **Clustered Index:** Physically sorts and stores the **table's actual data rows on disk** in the order of the index key (much like a dictionary sorted alphabetically by word).
  * **One per table:** Data rows can only be physically arranged in one order.
  * **Fastest reads & range scans:** Once the B-tree reaches the leaf level, you're holding the actual row—no extra hop needed! Range queries (`WHERE created_at BETWEEN ...`) fly because adjacent keys sit next to each other on disk.
* **Non-Clustered Index:** A **separate** sorted structure containing copies of the indexed column(s) plus a **pointer** (row ID or clustered key) back to the actual row in the table (just like the index at the back of a textbook pointing to page numbers).
  * **Many per table:** You can create multiple non-clustered indexes for different query patterns (`email`, `city`, `status`).
  * **Extra storage & lookup hop:** Takes additional disk space, and queries usually pay one extra lookup step to follow the pointer back to the full row (unless all requested columns are already included in the index—a *covering index*).
  * **Write behavior:** Inserts/updates don't force physical reordering of the main table rows, though the separate index tree still has to be maintained.

</details>

<details>

<summary>[FACEBOOK] Mutual Friends Count Using MapReduce</summary>

Given the entire Facebook social graph (each user paired with their list of friends), how would you use MapReduce to compute the number of mutual friends for every pair of users?

**Answer**

To find mutual friends between users $$X$$ and $$Y$$, we need the intersection of $$X$$'s friend list and $$Y$$'s friend list. In MapReduce, any two records that need to meet in the Reduce step must emit the **exact same sorted key** during the Map step!

**Toy example:** Suppose $$A$$ has friends `[B, C, D]` and $$B$$ has friends `[A, C]`.

1. **Map Step:**
   For each user $$u$$ and each friend $$v$$ in `friends(u)`, construct a **canonical (alphabetically/numerically sorted) pair key** `(min(u, v), max(u, v))` so `(B, A)` becomes `(A, B)`, and emit `(pair_key, friends(u))`:
   * From $$A$$: emits `((A, B), [B, C, D])`, `((A, C), [B, C, D])`, `((A, D), [B, C, D])`
   * From $$B$$: emits `((A, B), [A, C])`, `((B, C), [A, C])`
2. **Shuffle Step:**
   All values with the key `(A, B)` are routed to the same reducer:
   * `(A, B) -> [[B, C, D], [A, C]]`
3. **Reduce Step:**
   Each reducer receives a pair `(u, v)` and the two friend lists (if they are friends; or all pairs if computing across non-friends too—see note below). It takes the **set intersection** of the two lists and outputs the count:
   * $$\{B, C, D\} \cap \{A, C\} = \{C\}$$ $$\implies$$ `(A, B) -> 1` mutual friend!

*(Note: This classic formulation finds mutual friend counts for every **existing friendship pair** `(u, v)` in $$O(\sum_u \text{deg}(u))$$ emitted records. If you needed mutual friends for **non-friends** too, you'd instead map each friend $$w$$ to all pairs of $$w$$'s friends `((u, v), 1)` and sum the `1`s in the reducer!)*

</details>

<details>

<summary>[GOOGLE] Designing a Distributed Search Query Frequency Tracker</summary>

You are asked to design a large-scale system that tracks search query strings and how often each query is searched. How would you architect it, and what trade-offs would you consider?

**Answer**

At Google scale, a single database server won't survive billions of daily searches—even if you max out CPU and RAM (**vertical scaling**), you'll hit hardware ceilings, eye-watering costs, and a single point of failure. So the system needs **horizontal scaling**: distributing data across a cluster of commodity machines (**shards**).

1. **Data Model:** At its core, each entry maps a `query_string` (key) to a `frequency` count (value)—a natural fit for a distributed **key-value store** or sharded counter service.
2. **Sharding Strategy Trade-offs:**
   * **Range Sharding (e.g., alphabetical A–Z):** Simple to route (`"apple"` $$\to$$ Shard `A`, `"zebra"` $$\to$$ Shard `Z`), but creates severe **data skew / hotspots** (`S` and `C` shards get slammed while `X` and `Z` sit mostly idle).
   * **Modulo Hash Sharding (`hash(query) % N`):** Spreads queries evenly across all $$N$$ nodes, eliminating alphabetical skew. **Catch:** Adding or removing servers changes $$N$$, forcing almost all keys to migrate to new shards!
   * **Consistent Hashing:** Places both nodes and hashed query strings on a virtual ring. When you add or remove a server, only $$\approx \frac{1}{N}$$ of the keys need to move—making cluster scaling painless.
3. **Additional Scale Trade-offs:**
   * **Hot-Key Problem:** Ultra-popular queries (like `"weather"` or `"youtube"`) still hit a single shard disproportionately. Fix this with **local in-memory aggregation / write-batching** at edge servers before flushing increments, or **salted keys** (splitting `"weather#1"`, `"weather#2"`, ... across shards and summing on read).
   * **ACID vs. BASE:** Exact real-time synchronization across replicas slows writes down. For search trend analytics, **eventual consistency (BASE)** with asynchronous replication and periodic batch rollups keeps write latency tiny while staying plenty accurate.

</details>

---

## Related Chapters

* [SQL Indexes](index.md)
* [SQL Performance Tuning](performance-tuning.md)
* [SQL Practice Problems](problems.md)
