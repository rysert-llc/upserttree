---
name: upserttree-io
description: Rysert™ UpsertTree database patterns for real-time upserts without FINAL (RysertUpsertTree engine), bounded in-memory point lookups (RysertMemCache engine), ClickHouse® 26.12.5.12 analytics, and safe server setup. Use when designing Rysert™ UpsertTree schemas, writing queries, migrating from ReplacingMergeTree + FINAL or Redis, or troubleshooting slow queries and engine errors.
metadata:
  origin: rysert-llc/upserttree
---

# Rysert™ UpsertTree Patterns

Patterns for real-time upserts, bounded in-memory state lookups, and high-performance OLAP on Rysert™ UpsertTree — a Community ClickHouse® `26.12.5.12` fork adding two native C++ table engines (`RysertUpsertTree` and `RysertMemCache`).

## When to Activate

- Designing table schemas on Rysert™ UpsertTree (`RysertUpsertTree` vs `RysertMemCache` vs `MergeTree` / `AggregatingMergeTree`)
- Replacing `ReplacingMergeTree` + `FINAL` queries with plain `SELECT` queries
- Replacing a separate Redis cache + sync pipeline with built-in `RysertMemCache` lookups
- Building `RysertMemCache` -> `RysertUpsertTree` pipelines with `MATERIALIZED VIEW`
- Writing analytical queries, bulk inserts, deletes, or updates against Rysert™ UpsertTree
- Setting up or reviewing a local/server Rysert™ UpsertTree deployment (including `run-server` password safety)

## Overview

Rysert™ UpsertTree keeps full compatibility with Community ClickHouse® `26.12.5.12` (Linux `x86_64`; `arm64` is temporarily unmaintained) — standard SQL, functions, `MergeTree` family tables, client drivers, and TCP/HTTP protocols all follow [ClickHouse® Documentation](https://clickhouse.com/docs) — while adding two native engines in the same process:

- **`RysertUpsertTree`**: Disk-backed columnar storage with RocksDB-backed per-segment primary key indexes, Roaring delete bitmaps, and synchronous merge-on-write deduplication. Plain `SELECT` returns one winning row per `UNIQUE KEY` within each partition — no `FINAL` required.
- **`RysertMemCache`**: Bounded in-memory latest-state table with composite `KEYS`, declared exact lookup `INDEX` tuples, scalar lookup functions (`overwriteCacheGet`, `overwriteCacheGetOrNull`), and local segment persistence by default (`persist_mode = 'async'`).

Always run this read-only check before creating tables on a target server:

```sql
SELECT name
FROM system.table_engines
WHERE name IN ('RysertMemCache', 'RysertUpsertTree')
ORDER BY name;
```

## Engine Selection Guide

| Workload | Recommended Engine | Why |
| :--- | :--- | :--- |
| Mutable entities, orders, balances, AI agent state + OLAP | `RysertUpsertTree` | Synchronous merge-on-write; plain `SELECT` returns latest row without `FINAL` |
| Hot bounded latest-state cache & exact point lookups | `RysertMemCache` | Served directly from RAM with composite `KEYS` and exact `INDEX` tuples |
| Immutable append-only logs / event streams | `MergeTree` | Standard ClickHouse® storage with `ORDER BY`, projections, and replication |
| Pre-aggregated real-time rollups (hourly/daily metrics) | `AggregatingMergeTree` | Stores `AggregateFunction` states for `sumMerge` / `uniqMerge` rollups |
| External data integration (`Kafka`, `PostgreSQL`, `S3`, etc.) | Native integration engines | Included in `x86_64` `26.12.5.12` (90 engines total; see caveats below) |

## Table Design Patterns

### `RysertUpsertTree` Without Version (Latest Commit Wins)

```sql
CREATE TABLE user_profiles
(
    user_id    UInt64,
    plan       LowCardinality(String),
    updated_at DateTime
)
ENGINE = RysertUpsertTree
UNIQUE KEY user_id
SETTINGS upserttree_write_paged_segments = 1;

INSERT INTO user_profiles VALUES (1, 'free', '2026-01-01 01:01:01');
INSERT INTO user_profiles VALUES (1, 'pro',  '2026-01-01 00:00:00');

-- Plain SELECT returns the most recently committed row: ('pro')
SELECT user_id, plan, updated_at
FROM user_profiles
WHERE user_id = 1;
```

### `RysertUpsertTree(ver)` With Version Column & Partitioning

```sql
CREATE TABLE agent_session_state
(
    tenant_id   UInt64,
    trace_id    UInt64,
    version     UInt64,
    status      String,
    tokens_used UInt32
)
ENGINE = RysertUpsertTree(version)
PARTITION BY tenant_id
UNIQUE KEY (tenant_id, trace_id)
SETTINGS upserttree_write_paged_segments = 1;

INSERT INTO agent_session_state VALUES (1, 42, 1, 'RUNNING', 120);
INSERT INTO agent_session_state VALUES (1, 42, 2, 'COMPLETED', 480);
-- Out-of-order older version is ignored automatically
INSERT INTO agent_session_state VALUES (1, 42, 1, 'STALE', 50);

-- Plain SELECT — latest winning row per key, no FINAL needed
SELECT status, tokens_used
FROM agent_session_state
WHERE tenant_id = 1 AND trace_id = 42;
-- Returns: 'COMPLETED', 480
```

**Schema rules for `RysertUpsertTree`:**
- `UNIQUE KEY` is **required** on new `CREATE TABLE` statements.
- **Do not** specify `ORDER BY`, `PRIMARY KEY`, or `SAMPLE BY` on new `RysertUpsertTree` tables (rejected with `BAD_ARGUMENTS`).
- Uniqueness is enforced **per partition**. Every `PARTITION BY` expression must be deterministic and use only `UNIQUE KEY` columns — never partition by a changing update timestamp.
- Accepted `UNIQUE KEY` types: `Int8`–`Int256`, `UInt8`–`UInt256` (including `Bool`), `String`, `FixedString(N)`, `Date`, `Date32`, `DateTime`, `DateTime64(P)`, `UUID`. `Nullable(...)` and `LowCardinality(...)` are rejected in `UNIQUE KEY`.
- Accepted `ver` types: stored (physical or `MATERIALIZED`, non-`ALIAS`) unqualified column of `Int8`–`Int256`, `UInt8`–`UInt256`, `Date`, `Date32`, `DateTime`, or `DateTime64`. `Nullable`, `LowCardinality`, `Time`, and `Time64` are rejected for `ver`.

### `RysertUpsertTree(ver, is_deleted)` With Logical Deletion Tombstones

```sql
CREATE TABLE orders
(
    order_id   Int64,
    status     String,
    event_time DateTime,
    is_deleted UInt8
)
ENGINE = RysertUpsertTree(event_time, is_deleted)
UNIQUE KEY order_id
SETTINGS upserttree_write_paged_segments = 1;

INSERT INTO orders VALUES (1, 'paid', '2026-01-01 01:01:01', 0);
INSERT INTO orders VALUES (1, 'paid', '2026-01-01 01:01:01', 1);

-- Hidden from ordinary SELECT while keeping the version floor against late inserts
SELECT order_id, status FROM orders WHERE order_id = 1;
-- 0 rows in set.

-- Discard tombstones when you no longer need the version floor
OPTIMIZE TABLE orders FINAL CLEANUP;
```

`is_deleted` requires `ver`, must be an exact stored `UInt8` column (`0` = active, non-zero = tombstone), and must be distinct from `ver` and outside `UNIQUE KEY`.

### `RysertMemCache(ver)` Bounded In-Memory State Table

```sql
CREATE TABLE latest_state
(
    website_type    UInt8,
    user_id         UInt64,
    tag             LowCardinality(String),
    version         DateTime64(3),
    source_sequence UInt64,
    value           String
)
ENGINE = RysertMemCache(version)
KEYS (website_type, user_id, tag)
INDEX (tag), (website_type), (website_type, tag)
SETTINGS
    max_memory_bytes = 1073741824,
    equal_version_tiebreak_columns = 'source_sequence',
    persist_mode = 'sync';

INSERT INTO latest_state VALUES (1, 42, 'risk', '2026-01-01 00:00:01.000', 10, 'old');
INSERT INTO latest_state VALUES (1, 42, 'risk', '2026-01-01 00:00:02.000', 1,  'new');
INSERT INTO latest_state VALUES (1, 42, 'risk', '2026-01-01 00:00:01.500', 99, 'late-ignored');

-- Exact primary-key lookup from RAM
SELECT user_id, version, value
FROM latest_state
WHERE website_type = 1 AND user_id = 42 AND tag = 'risk';
-- Returns: 42, '2026-01-01 00:00:02.000', 'new'

-- Declared secondary INDEX lookup
SELECT user_id, value
FROM latest_state
WHERE website_type = 1 AND tag = 'risk';
```

**Schema & winner rules for `RysertMemCache`:**
- Both `ver` and a nonempty `KEYS (...)` tuple are **required**; `ver` cannot appear in `KEYS (...)`.
- Winner selection: strictly greater `ver` wins -> smaller `ver` is ignored -> equal `ver` breaks ties by `equal_version_tiebreak_columns` in order -> full tie keeps the **already stored row** (counted in `OverwriteCacheEqualVersionTies`).
- Every column in an `INDEX (...)` tuple must belong to `KEYS`. Composite indexes do **not** implicitly index individual prefix/suffix columns, and the full `KEYS` tuple must not be repeated in `INDEX`.
- Add or drop lookup families online:
  ```sql
  ALTER TABLE latest_state ADD INDEX (user_id);
  ALTER TABLE latest_state DROP INDEX (user_id);
  ```
- Key `SETTINGS`:
  - `persist_mode`: `'async'` (default), `'sync'` (wait for durability), or `'none'` (volatile RAM-only; forced for temporary tables).
  - `disk`: storage disk name (default `'default'`; ignored when `persist_mode = 'none'`).
  - `max_memory_bytes`: hard engine-accounted cap (default unlimited). **Rejects** new inserts at the limit — no automatic eviction. Only setting changeable via `ALTER TABLE ... MODIFY SETTING`.
  - `compress_segments`: `0` (default) or `1` to compress payload columns in RAM (version/tie-break columns stay uncompressed).
  - `equal_version_tiebreak_columns`: comma-separated stored comparable columns.
  - Tuning settings: `max_pending_insert_bytes`, `max_concurrent_insert_preparations`, `max_insert_publication_threads`, `background_compaction_target_segment_bytes`, `background_compaction_min_segment_count`, `background_compaction_min_interval_ms`.

### `RysertMemCache` -> `RysertUpsertTree` Pipeline via `MATERIALIZED VIEW`

```sql
CREATE TABLE live_state
(
    id         UInt64,
    version    UInt64,
    value      String,
    is_deleted UInt8
)
ENGINE = RysertMemCache(version)
KEYS (id)
SETTINGS max_memory_bytes = 1073741824, persist_mode = 'sync';

CREATE TABLE durable_state
(
    id         UInt64,
    version    UInt64,
    value      String,
    is_deleted UInt8
)
ENGINE = RysertUpsertTree(version, is_deleted)
UNIQUE KEY id
SETTINGS upserttree_write_paged_segments = 1;

CREATE MATERIALIZED VIEW live_state_to_durable TO durable_state AS
SELECT id, version, value, is_deleted FROM live_state;

-- Carry deletes as versioned tombstones (DELETE does not propagate through MVs)
INSERT INTO live_state VALUES (42, 1, 'old', 0);
INSERT INTO live_state VALUES (42, 2, 'new', 0);
INSERT INTO live_state VALUES (42, 3, '', 1);
```

- Always use **strictly increasing versions** across both engines: on equal versions, `RysertMemCache` keeps the existing row while `RysertUpsertTree` takes the later commit.
- Materialized views forward every incoming insert block (including rows that lose winner selection), do **not** forward `DELETE` or `TRUNCATE`, and are not atomic across source and target tables.

### Standard `MergeTree` & `AggregatingMergeTree`

Use standard ClickHouse® engines for append-only event logs or pre-aggregated rollups:

```sql
CREATE TABLE market_stats_hourly (
    hour          DateTime,
    market_id     String,
    total_volume  AggregateFunction(sum, UInt64),
    total_trades  AggregateFunction(count, UInt32),
    unique_users  AggregateFunction(uniq, String)
) ENGINE = AggregatingMergeTree()
PARTITION BY toYYYYMM(hour)
ORDER BY (hour, market_id);
```

## Query & Lookup Optimization Patterns

### Avoid `FINAL` on `RysertUpsertTree`

```sql
-- PASS: GOOD: Plain SELECT reads deduplicated snapshot directly
SELECT tenant_id, status, sum(tokens_used) AS total_tokens
FROM agent_session_state
WHERE tenant_id = 1
GROUP BY tenant_id, status;

-- FAIL: BAD: Using ReplacingMergeTree + FINAL forces heavy read-time merges
-- (On RysertUpsertTree, SELECT ... FINAL uses the same snapshot path as SELECT,
--  so omit FINAL for clean, portable queries.)
SELECT tenant_id, status, sum(tokens_used) AS total_tokens
FROM legacy_replacing_table FINAL
WHERE tenant_id = 1
GROUP BY tenant_id, status;
```

### Paged Segments on `RysertUpsertTree`

Paged 8,192-row segments (`upserttree_write_paged_segments = 1`) are **on by default for new tables** in `x86_64` `26.12.5.12` (persisted automatically on `CREATE TABLE`). Existing tables attached or restored without the setting and tables reset with `RESET SETTING upserttree_write_paged_segments` keep whole-column segments (`0`) unless enabled explicitly:

```sql
-- New table on x86_64 26.12.5.12 (paged segments enabled by default; shown explicitly for portability)
CREATE TABLE events
(
    event_id   UInt64,
    event_time DateTime,
    payload    String
)
ENGINE = RysertUpsertTree
UNIQUE KEY event_id
SETTINGS upserttree_write_paged_segments = 1;

-- Existing or legacy table (new segments paged; run OPTIMIZE TABLE ... FINAL to rewrite old ones)
ALTER TABLE events MODIFY SETTING upserttree_write_paged_segments = 1;
```

- Paged columns support a single compression codec: `LZ4` (default), `ZSTD`, or `NONE`. Set `upserttree_write_paged_segments = 0` explicitly if you need codec chains such as `CODEC(Delta, LZ4)`.

### Skipping Indexes & Aggregate Projections on `RysertUpsertTree`

```sql
-- Skipping indexes: minmax, set, bloom_filter
ALTER TABLE agent_session_state ADD INDEX status_idx status TYPE set(100) GRANULARITY 1;
ALTER TABLE agent_session_state MATERIALIZE INDEX status_idx;

-- Aggregate projections only (normal SELECT * projections are rejected)
ALTER TABLE agent_session_state ADD PROJECTION by_status (SELECT status, count() GROUP BY status);
ALTER TABLE agent_session_state MATERIALIZE PROJECTION by_status;

EXPLAIN SELECT status, count() FROM agent_session_state GROUP BY status;
```

- Do not mix `MATERIALIZE INDEX` with row mutations in one `ALTER`.
- Aggregate projections apply only to eligible filterless queries when every active segment has a matching projection and delete-mask cardinality. Upserts/deletes can invalidate a segment's projection until `MATERIALIZE PROJECTION` or compaction rebuilds it; query results remain exact.

### Exact & Scalar Lookups on `RysertMemCache`

```sql
-- PASS: GOOD: Constrain all KEYS columns or a declared INDEX tuple with = or IN
SELECT status FROM latest_state
WHERE website_type = 1 AND user_id = 42 AND tag = 'risk';

SELECT user_id, value FROM latest_state
WHERE website_type = 1 AND tag = 'risk';

-- PASS: GOOD: Direct scalar key lookups (keys in KEYS(...) order)
SELECT
    overwriteCacheGet('latest_state', 'value', toUInt8(1), toUInt64(42), 'risk') AS hit,
    overwriteCacheGetOrNull('latest_state', 'value', toUInt8(1), toUInt64(999), 'risk') AS miss;

-- FAIL: BAD: Full-table scan or unindexed partial-key filter (rejected)
SELECT * FROM latest_state;
SELECT * FROM latest_state WHERE value = 'new';
```

Note: `overwriteCacheGet` / `overwriteCacheGetOrNull` reject execution when an effective row policy applies (use `SELECT` instead).

### Efficient Analytics (Standard ClickHouse® SQL)

```sql
-- Specify columns explicitly and use ClickHouse aggregate functions
SELECT
    toStartOfDay(created_at) AS day,
    market_id,
    sum(volume) AS total_volume,
    count() AS total_trades,
    uniq(trader_id) AS unique_traders,
    quantile(0.95)(trade_size) AS p95_size
FROM trades
WHERE created_at >= today() - INTERVAL 7 DAY
GROUP BY day, market_id
ORDER BY day DESC, total_volume DESC;
```

## Data Insertion & Mutation Patterns

### Bulk & Streaming Inserts (`@clickhouse/client`)

```typescript
import { createClient } from '@clickhouse/client'
import { Readable } from 'node:stream'

const client = createClient({
  url: process.env.CLICKHOUSE_URL ?? 'http://127.0.0.1:8123',
  username: process.env.CLICKHOUSE_USER ?? 'default',
  password: process.env.CLICKHOUSE_PASSWORD // from ~/upserttree/default.password
})

// PASS: GOOD: Batch insert
async function bulkInsertState(rows: StateRow[]) {
  await client.insert({
    table: 'agent_session_state',
    values: rows,
    format: 'JSONEachRow'
  })
}

// PASS: GOOD: Streaming insert
async function streamInsertState(source: AsyncIterable<StateRow>) {
  await client.insert({
    table: 'agent_session_state',
    values: Readable.from(source, { objectMode: true }),
    format: 'JSONEachRow'
  })
}

// FAIL: BAD: Single-row insert loop (creates many small segments and heavy write overhead)
async function badLoopInsert(rows: StateRow[]) {
  for (const row of rows) {
    await client.insert({
      table: 'agent_session_state',
      values: [row],
      format: 'JSONEachRow'
    })
  }
}
```

### Whole-Row Replacement, Deletes, Updates & TTL

- **`RysertUpsertTree` inserts** supply a **complete replacement row**; omitted columns receive defaults, not values from the prior version. Multi-block inserts can commit partially if a later block fails.
- **`RysertUpsertTree` `DELETE FROM` / `ALTER ... DELETE`** apply synchronous bitmap masking. Full `UNIQUE KEY` equality or literal `IN` predicates probe segment indexes directly.
- **`RysertUpsertTree` `UPDATE` / `ALTER ... UPDATE`** rewrite matching rows synchronously into staged segments. `UNIQUE KEY`, `ver`, and their transitive `MATERIALIZED` dependencies cannot be mutated.
- **`RysertUpsertTree` `TTL`** supports row expiry, `DELETE WHERE`, and column `TTL` (protects `UNIQUE KEY`, `ver`, `is_deleted`). `TTL ... TO DISK/VOLUME`, `RECOMPRESS`, and `GROUP BY` are unsupported.
- **`RysertMemCache` deletes** apply synchronously and **remove the version floor** (a deleted key can be reinserted with any version). `UPDATE` and partial-column CAS are not supported — insert a full replacement row with a higher `ver`.

## Local Setup & Server Security

- **Always use `~/upserttree/run-server`** (binds `127.0.0.1` only, TCP `9000` / HTTP `8123`, generates a random 32-char password in `~/upserttree/default.password` with mode `600`, and writes its SHA-256 hash into `~/upserttree/server.xml`). Connect with `~/upserttree/run-client`.
- **Never run `./upserttree server` without `--config-file`**: it falls back to an embedded configuration that leaves the `default` user with an **empty password** and `access_management = 1`, with no warning to clients or drivers.
- **Never bind ports to `0.0.0.0` or `::`** without strong authentication and firewall rules.
- **Shared library**: Keep the bundled `libssh.so` in the same directory as the `upserttree` executable (`x86_64` `26.12.5.12`).
- **System requirements**:
  - `x86_64`: `x86-64-v3` with `PCLMUL` (e.g., Intel Haswell+, AMD Zen+, AWS `t3`/`m7i`/`r6i`/`r7i`).
  - `arm64`: Temporarily unmaintained (only historical `26.10.1.1` and earlier releases remain for archival reference).
  - Non-root user; zero outbound telemetry at runtime.
- **Editions**: Personal (unlimited time, 4 vCPUs per proprietary engine, no license), Instant Agent Trial (7 days, 16 vCPUs per proprietary engine, no email), Developer (90 days renewable, 16 vCPUs per proprietary engine). Native ClickHouse® engines are unrestricted on `x86_64` `2026-12-23+` builds.

## Performance Monitoring & Diagnostics

```sql
-- Slow queries in the last hour
SELECT
    query_id,
    user,
    query,
    query_duration_ms,
    read_rows,
    read_bytes,
    memory_usage
FROM system.query_log
WHERE type = 'QueryFinish'
  AND query_duration_ms > 1000
  AND event_time >= now() - INTERVAL 1 HOUR
ORDER BY query_duration_ms DESC
LIMIT 10;

-- Table sizes and row counts
SELECT
    database,
    table,
    formatReadableSize(sum(bytes)) AS size,
    sum(rows) AS rows,
    max(modification_time) AS latest_modification
FROM system.parts
WHERE active
GROUP BY database, table
ORDER BY sum(bytes) DESC;

-- Verify RysertUpsertTree RocksDB checksums and active segments
CHECK TABLE agent_session_state;

-- Check RysertMemCache equal-version tie count
SELECT event, value
FROM system.events
WHERE event = 'OverwriteCacheEqualVersionTies';
```

## Known Limitations & Gotchas

- **Single-node local storage**: Neither `RysertUpsertTree` nor `RysertMemCache` has a replicated variant or automatic failover. MergeTree part operations (`ATTACH PART`, `FREEZE`, `MOVE PARTITION TO DISK/VOLUME/TABLE`) do not apply to `RysertUpsertTree`.
- **`RysertUpsertTree` `PREWHERE`**: Evaluates after loading requested segment columns. Mutations serialize with other writers; large mutations or manual `OPTIMIZE` can delay concurrent inserts.
- **`RysertUpsertTree` `BACKUP` / `RESTORE`**: Captures schema + winning rows (including tombstones). Rejects non-empty targets unless `allow_non_empty_tables` is enabled.
- **`RysertMemCache` memory & deletion**: No eviction at `max_memory_bytes`; `max_memory_bytes` tracks engine-accounted memory, not total process RSS. Deleting a key reclaims segment payload on compaction, but primary-index key bytes and posting IDs are released only by `TRUNCATE` or `DROP`. `RESTORE` requires an empty table; `persist_mode = 'none'` cannot be backed up.
- **`RysertMemCache` float zero keys**: Fixed in `x86_64` `26.12.5.12` update 2 (2026-12-24). Earlier builds returned `BAD_ARGUMENTS` for `Float32`/`Float64` equality or `IN` lookups on `0` / `-0`.
- **Integration engines (`x86_64` `26.12.5.12`)**: `ODBC` and `JDBC` require external bridge programs (`clickhouse-odbc-bridge`; prefer native `PostgreSQL`/`MySQL`/`MongoDB`/`SQLite`/`Redis` engines where possible). `IcebergHDFS` is read-only.
- **Build identification**: `GIT_HASH` in `system.build_options` is empty on `2026-12-24+` builds — verify releases by archive SHA-256 checksum.

## Best Practices

1. Pick **`RysertUpsertTree`** for mutable disk-backed state + OLAP, **`RysertMemCache`** for bounded RAM point lookups, and **`MergeTree`** / **`AggregatingMergeTree`** for append-only logs or pre-aggregations.
2. Keep `upserttree_write_paged_segments = 1` on `RysertUpsertTree` tables (default for new tables in `x86_64` `26.12.5.12`; set it explicitly on legacy/migrated tables) unless you need multi-codec chains.
3. Route every version of a `RysertUpsertTree` key to the same partition; omit `ORDER BY`, `PRIMARY KEY`, and `SAMPLE BY`.
4. Always constrain full `KEYS` or a declared `INDEX` tuple when querying or deleting from `RysertMemCache`.
5. Use strictly increasing versions (and versioned `is_deleted` tombstones) in `RysertMemCache` -> `RysertUpsertTree` materialized-view pipelines.
6. Batch inserts instead of inserting one row at a time, and select only the columns you need.
7. Start server mode exclusively through `run-server` with a generated password bound to `127.0.0.1`.

## Documentation Links

- [Agent docs index (`llms.txt`)](https://rysert.com/llms.txt)
- [Rysert™ UpsertTree Engine Docs](https://rysert.com/docs/rysertupserttree/)
- [RysertMemCache Engine Docs](https://rysert.com/docs/rysertmemcache/)
- [Coding Agent Quick Start](https://rysert.com/docs/agent-quickstart.md)
- [Agent Trial Instructions](https://rysert.com/agents/install.md)
- [ClickHouse® Documentation](https://clickhouse.com/docs)
