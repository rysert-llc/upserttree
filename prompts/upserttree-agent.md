# Rysert™ UpsertTree Prompts for AI Agents

Ready-to-paste prompts for coding agents (Claude Code, Codex, Cursor, Antigravity, etc.) working with **Rysert™ UpsertTree** (`RysertUpsertTree` and `RysertMemCache` engines on Community ClickHouse® `26.12.5.12`).

## Install the Agent Skill

Give your agent the full schema, query, and safety reference by installing [`skills/upserttree-io/SKILL.md`](../skills/upserttree-io/SKILL.md):

```bash
# Project-local (recommended for shared repos)
mkdir -p .agents/skills/upserttree-io
curl -fsSL https://raw.githubusercontent.com/rysert-llc/upserttree/main/skills/upserttree-io/SKILL.md \
  -o .agents/skills/upserttree-io/SKILL.md

# Or user-global for Claude Code
mkdir -p ~/.claude/skills/upserttree-io
curl -fsSL https://raw.githubusercontent.com/rysert-llc/upserttree/main/skills/upserttree-io/SKILL.md \
  -o ~/.claude/skills/upserttree-io/SKILL.md
```

---

## 1. Schema, Query & App Development Prompt

Use this when asking an agent to design tables, write queries, or build application code on Rysert™ UpsertTree:

```text
You are working with Rysert™ UpsertTree (a Community ClickHouse® 26.12.5.12 fork with RysertUpsertTree and RysertMemCache table engines).
Before writing any SQL or database code, read:
https://raw.githubusercontent.com/rysert-llc/upserttree/main/skills/upserttree-io/SKILL.md
(Reference index: https://rysert.com/llms.txt)

Follow these rules:
1. Verify available engines on the target server with:
   SELECT name FROM system.table_engines WHERE name IN ('RysertMemCache', 'RysertUpsertTree') ORDER BY name;
2. Choose the right engine:
   - RysertUpsertTree for disk-backed mutable state + OLAP (plain SELECT returns latest row — never add FINAL).
   - RysertMemCache for bounded in-memory exact/indexed lookups (set max_memory_bytes and persist_mode).
   - MergeTree / AggregatingMergeTree for append-only logs or pre-aggregated rollups.
3. For new RysertUpsertTree tables: require UNIQUE KEY, omit ORDER BY / PRIMARY KEY / SAMPLE BY,
   keep PARTITION BY deterministic over UNIQUE KEY columns only, and keep
   upserttree_write_paged_segments = 1 (default for new tables in x86_64 26.12.5.12; pass explicitly
   for portability, or set 0 only when multi-codec chains are required).
4. For RysertMemCache queries and deletes: always constrain all KEYS columns or a declared INDEX tuple
   with = or IN (no full-table scans). Note there is no eviction or UPDATE — replace via higher ver.
5. In RysertMemCache -> RysertUpsertTree materialized-view pipelines, use strictly increasing versions and carry
   logical deletes as a versioned is_deleted UInt8 column.
6. Batch inserts (never insert one row at a time in a loop) and avoid SELECT *.
7. For server mode, always use run-server (127.0.0.1 only, password in ~/upserttree/default.password).
   Never start ./upserttree server without --config-file (empty default password risk).
```

---

## 2. Migrate from `ReplacingMergeTree` + `FINAL` (or ClickHouse® + Redis) Prompt

Use this when refactoring an existing repository to eliminate `FINAL` overhead or remove a separate Redis cache sync layer:

```text
Read https://raw.githubusercontent.com/rysert-llc/upserttree/main/skills/upserttree-io/SKILL.md first.

Audit this repository for:
1. ReplacingMergeTree tables queried with FINAL (or risking silent double-counting when FINAL is omitted).
2. Redis caches paired with ClickHouse® purely for latest-row point lookups and custom sync code.

Propose a migration plan (do not modify files until I approve) that:
- Maps mutable analytical tables to ENGINE = RysertUpsertTree([ver [, is_deleted]]) with UNIQUE KEY,
  deterministic PARTITION BY over UNIQUE KEY columns, and upserttree_write_paged_segments = 1.
- Checks for incompatible clauses/types (ORDER BY, PRIMARY KEY, SAMPLE BY, Nullable/LowCardinality in
  UNIQUE KEY or ver, or replication requirements — keep MergeTree/ReplicatedReplacingMergeTree where replication is required).
- Maps bounded hot lookup caches to ENGINE = RysertMemCache(ver) with KEYS, minimal INDEX tuples,
  max_memory_bytes, and explicit persist_mode ('sync' / 'async' / 'none').
- Preserves batch insert behavior and checks DELETE / UPDATE / TTL / materialized view semantics.
- Lists any verification queries to compare row counts and query outputs before cutover.
```

---

## 3. 7-Day Local Trial & Verification Prompt

Use this on a Linux `x86_64` machine (`x86-64-v3` + `PCLMUL`; `arm64` is temporarily unmaintained) to have an agent safely test Rysert™ UpsertTree:

```text
Read https://rysert.com/agents/install.md and check my Linux host.
Confirm I have authorized the trial terms before requesting a license.
Test RysertUpsertTree and RysertMemCache in a fresh temporary directory.
Keep the download URL and license private.
Report both results and the expiry time, then clean up.
```
