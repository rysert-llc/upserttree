<div align="center">

<img src="assets/upserttree.webp" alt="Rysert™ UpsertTree" width="96" height="96" />

# Rysert™ UpsertTree

### Real-time upserts without `FINAL` — plus in-memory `RysertMemCache` — in one ClickHouse®-compatible server.

[![Build](https://img.shields.io/badge/Build-26.12.5.12-0ea5e9?style=flat-square)](https://rysert.com/)
[![Release](https://img.shields.io/badge/GitHub_Release-x86__64-10b981?style=flat-square)](https://github.com/rysert-llc/upserttree/releases/tag/v26.12.5.12-20261227)
[![ClickBench](https://img.shields.io/badge/ClickBench_100M-%2336%2F166_Hot_GM-8b5cf6?style=flat-square)](#-clickbench-100m-row-results)
[![Website](https://img.shields.io/badge/Docs-rysert.com-f59e0b?style=flat-square)](https://rysert.com/docs/)

*Eliminate heavy `ReplacingMergeTree` + `FINAL` overhead with `RysertUpsertTree` tables, and get Redis-like in-memory point lookups from `RysertMemCache` — without running Redis or writing sync code.*

[**Personal Edition Downloads**](#-download-personal-edition-no-license-required) · [**ClickBench Results**](#-clickbench-100m-row-results) · [**Zero Telemetry**](#-zero-telemetry) · [**SQL Examples**](#-two-native-engines-in-one-process) · [**7-Day Trial**](#-7-day-free-trial--start-in-60-seconds) · [**Agent Skill**](#-ai-agent-skill--prompts) · [**Documentation**](https://rysert.com/docs/)

</div>

---

## Why Rysert™ UpsertTree? No Heavy `FINAL`, No Separate Redis

`ReplacingMergeTree` only deduplicates when background merges run. Forget `FINAL` once on a dashboard or ad-hoc query, and your report silently double-counts. Add `FINAL` everywhere, and you pay heavy CPU, memory, and latency overhead from read-time merges.

**Rysert™ UpsertTree fixes both pain points inside one ClickHouse®-compatible database engine.** `RysertUpsertTree` tables return the latest winning row per `UNIQUE KEY` on a plain `SELECT` — no `FINAL` overhead and no waiting for background merges. `RysertMemCache` tables give you Redis-like in-memory point lookups right alongside your analytical tables, so you do not need to deploy a separate Redis server or write custom data-movement and sync code.

| Concern | `ReplacingMergeTree` + `FINAL` | **Rysert™ UpsertTree** |
| :--- | :--- | :--- |
| **Reading the latest row** | Requires `SELECT … FINAL` on every query (heavy read-time merge cost & slowdown) | Plain `SELECT` returns the latest winning row automatically |
| **Forgotten `FINAL` risk** | Silent double-counting across BI tools and ad-hoc SQL | Eliminated — analysts write standard SQL |
| **Point lookups & caching** | Sparse index scans whole granules — or needs a separate Redis plus custom sync/migration code | Built-in `RysertMemCache` table serves Redis-like exact & indexed lookups from RAM |
| **Operational footprint** | ClickHouse® + separate Redis + custom data-sync code | **Single ClickHouse®-compatible database engine** |
| **Best fit** | Append-only logs with periodic batch dedup | AI agent state, orders, balances, positions, live telemetry + OLAP |

---

## ⚡ Two Native Engines in One Process

### 1. `RysertUpsertTree` — Disk-backed, Versioned Latest-Row Storage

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
UNIQUE KEY (tenant_id, trace_id);

INSERT INTO agent_session_state VALUES (1, 42, 1, 'RUNNING', 120);
INSERT INTO agent_session_state VALUES (1, 42, 2, 'COMPLETED', 480);

-- Plain SELECT — latest row per key, no FINAL keyword needed
SELECT status, tokens_used
FROM agent_session_state
WHERE tenant_id = 1 AND trace_id = 42;
-- Returns: 'COMPLETED', 480
```

**Syntax:** `ENGINE = RysertUpsertTree([ver [, is_deleted]])`

- `ver` *(optional)* — Version column used to choose the winning row per `UNIQUE KEY`.
- `is_deleted` *(optional, requires `ver`)* — Stored `UInt8` column for logical deletions (`0` = active, non-zero such as `1` = deletion tombstone). A winning tombstone hides older versions from ordinary `SELECT` queries while preserving the version floor against out-of-order late inserts. Run `OPTIMIZE TABLE table [PARTITION ...] CLEANUP` (or `FINAL CLEANUP`) to discard tombstones.

```sql
CREATE TABLE upsert_with_tombstone
(
    key        Int64,
    someCol    String,
    eventTime  DateTime,
    is_deleted UInt8
)
ENGINE = RysertUpsertTree(eventTime, is_deleted)
UNIQUE KEY key;

INSERT INTO upsert_with_tombstone VALUES (1, 'first', '2026-01-01 01:01:01', 0);
INSERT INTO upsert_with_tombstone VALUES (1, 'first', '2026-01-01 01:01:01', 1);

SELECT * FROM upsert_with_tombstone;
-- 0 rows in set.
```

> Full reference (parameters, `is_deleted` tombstones, `UNIQUE KEY`, `TTL`, and settings): **[Rysert™ UpsertTree Engine Docs](https://rysert.com/docs/rysertupserttree/)** ([`is_deleted`](https://rysert.com/docs/rysertupserttree/#is_deleted))

### 2. `RysertMemCache` — Bounded In-Memory State Cache with Secondary Indexes

```sql
CREATE TABLE agent_live_state
(
    tenant_id UInt64,
    agent_id  UInt64,
    version   UInt64,
    status    String
)
ENGINE = RysertMemCache(version)
KEYS (tenant_id, agent_id)
INDEX (tenant_id)
SETTINGS max_memory_bytes = 1073741824, persist_mode = 'sync';

INSERT INTO agent_live_state VALUES (1, 7, 1, 'PLANNING');
INSERT INTO agent_live_state VALUES (1, 7, 2, 'RUNNING');
INSERT INTO agent_live_state VALUES (1, 9, 1, 'IDLE');

-- Exact key lookup served from RAM
SELECT status FROM agent_live_state WHERE tenant_id = 1 AND agent_id = 7;
-- Returns: 'RUNNING'

-- Secondary index lookup across all agents of a tenant
SELECT agent_id, status FROM agent_live_state WHERE tenant_id = 1 ORDER BY agent_id;
-- Returns: (7, 'RUNNING'), (9, 'IDLE')
```

> Full reference: **[RysertMemCache Engine Docs](https://rysert.com/docs/rysertmemcache/)**

---

## 📊 ClickBench 100M-Row Results

Tested on AWS `c6a.4xlarge` with `500 GiB gp2` storage (`99,997,497` rows, 5-column `UNIQUE KEY`, `"tuned": "no"`, no secondary indexes or projections) — commit `f59af0a2499` (submitted in [ClickHouse/ClickBench#4323](https://github.com/ClickHouse/ClickBench/pull/4323)):

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Hot Geomean (overall)** | **`#36 / 166`** | **`16.99×`** overall leaderboard comparison |
| **Untuned disk-persistent DBs** | **`#22 / 72`** | **`16.43×`** apple-to-apple single-node comparison |
| **Hot-min sum (43 queries)** | **`25.38 s`** | `#44 / 166` |
| **Cold sum (43 queries)** | **`114.07 s`** | First-run uncached |
| **Concurrent QPS (10×600 s)** | **`1.432`** | `0.000` error ratio |
| **Load time** | **`339.76 s`** | Exact `99,997,497` rows loaded |
| **Data size on disk** | **`15.42 GB`** | v2 paged 8,192-row segments + adaptive dict |
| **Startup time** | **`1.36 s`** | Median of 3 restarts |

---

## 🔒 Zero Telemetry

**No analytics beacons, no crash-reporting uploads, no session metadata logging, and no cloud signaling servers in the middle.**

Rysert™ UpsertTree removes upstream crash-server / telemetry reporting so your instance sends zero outbound traffic to any remote server.

---

## 📦 Download Personal Edition (No License Required)

Download the latest **Rysert™ UpsertTree** Linux `x86_64` binary (`26.12.5.12`) directly from [GitHub Releases (`v26.12.5.12-20261227`)](https://github.com/rysert-llc/upserttree/releases/tag/v26.12.5.12-20261227) or via [rysert.com/download](https://rysert.com/download/):

- **Personal Edition**: **unlimited time**, up to **4 vCPUs (logical CPUs)** per proprietary engine, **no form / no email / no license file required**.
- **90-Day Developer Edition**: same binary, unlocked up to **16 vCPUs (logical CPUs)** per proprietary engine with a free license from [rysert.com/download](https://rysert.com/download/).
- **Native ClickHouse® engines** (such as `MergeTree`) are not restricted by these concurrency limits (`x86_64` `2026-12-23+` builds).

| Arch | Archive | SHA-256 |
| :--- | :--- | :--- |
| **`x86_64`** *(26.12.5.12 update 4, 2026-12-27)* | [`upserttree-personal-26.12.5.12-linux-x86_64-ba50e27460a9632d.tar.gz`](https://github.com/rysert-llc/upserttree/releases/download/v26.12.5.12-20261227/upserttree-personal-26.12.5.12-linux-x86_64-ba50e27460a9632d.tar.gz) | `ba50e27460a9632ddd13cbcb4d69f533af9cf761498dece5d7d876a64c80015b` |

Verify checksums with [`SHA256SUMS`](https://github.com/rysert-llc/upserttree/releases/download/v26.12.5.12-20261227/SHA256SUMS) before running:

> **Note on `arm64`:** `arm64` builds are **temporarily unmaintained** while we focus engineering resources on `x86_64`.

```bash
sha256sum -c SHA256SUMS
```

The `x86_64` build includes the ClickHouse® integration engines (`Kafka`, `RabbitMQ`, `MySQL`, `PostgreSQL`, `MongoDB`, `S3`, `DeltaLake`, `Iceberg` and more). `ODBC` and `JDBC` need a separate bridge program: see the [setup guide](https://rysert.com/docs/#odbc). Keep the bundled `libssh.so` next to the `upserttree` executable.

---

## 🚀 7-Day Free Trial — Start in 60 Seconds

Test the real **Rysert™ UpsertTree** Linux binary locally right now:
- **Duration**: **7 days** offline evaluation license (Ed25519-signed, no runtime phone-home)
- **Compute**: Up to **16 vCPUs (logical CPUs)** per proprietary engine (native ClickHouse® engines unrestricted on `x86_64` `2026-12-23+` builds)
- **Friction**: **No email, no credit card, no browser CAPTCHA, no root privileges, no open ports**

### Option A: One-Command Local Setup (Recommended)

Review the [Evaluation Terms](LICENSE) first, then run as a **regular (non-root) Linux user**:

```bash
curl -fsSL https://raw.githubusercontent.com/rysert-llc/upserttree/main/scripts/try-upserttree.py \
  | python3 - --accept-terms
```

What this script does:
1. Detects your Linux distro (`ubuntu`, `debian`, or `rocky`) and verifies CPU architecture (`x86_64`).
2. Requests a fresh 7-day trial license and time-limited download URL from `https://rysert.com/api/agent/trial`.
3. Verifies the archive's **SHA-256** and internal `SHA256SUMS` before executing anything.
4. Installs cleanly into `~/upserttree-trial` (mode `0700`, `developer.lic` mode `0600`) with a `run-local` launcher.
5. Runs a built-in smoke test on both `RysertUpsertTree` and `RysertMemCache`, then prints your expiry time.

After installation, start an interactive SQL session anytime during your 7-day trial:

```bash
~/upserttree-trial/run-local --path ~/upserttree-trial/data
```

> Want a **zero-footprint** test that automatically cleans up after verifying both engines? Pass `--ephemeral`:
> ```bash
> curl -fsSL https://raw.githubusercontent.com/rysert-llc/upserttree/main/scripts/try-upserttree.py \
>   | python3 - --ephemeral --accept-terms
> ```

### Option B: Direct Trial API (`curl`)

```bash
curl -sS -X POST https://rysert.com/api/agent/trial \
  -H 'Content-Type: application/json' \
  -H 'User-Agent: Rysert-Trial/1.0' \
  -d '{"os":"ubuntu","arch":"x86_64","accept_terms":true}' \
  -o trial-response.json
```

Supported values:
- `os`: `"ubuntu"` | `"debian"` | `"rocky"`
- `arch`: `"x86_64"` (`arm64` is temporarily unmaintained)

Keep `trial-response.json` and the extracted `developer.lic` private (`chmod 600`). Download `download_url` within 30 minutes, verify `sha256`, extract into a fresh directory, and follow `README-binary.txt`.

> Rate limits: Up to 3 trials per IP per rolling 24 hours (3 download attempts per link within 30 minutes).

---

## 🤖 AI Agent Skill & Prompts

Give your coding agent (Claude Code, Codex, Cursor, Antigravity, etc.) native knowledge of `RysertUpsertTree`, `RysertMemCache`, ClickHouse® `26.12.5.12` analytics, and safe server setup:

- **Agent Skill**: [`skills/upserttree-io/SKILL.md`](skills/upserttree-io/SKILL.md) (table design, query optimization, bulk inserts, monitoring, and gotchas — modeled on standard `SKILL.md` conventions)
- **Ready-to-paste Prompts**: [`prompts/upserttree-agent.md`](prompts/upserttree-agent.md) (schema/query coding, migration from `ReplacingMergeTree` + `FINAL` / Redis, and 7-day trial verification)

Install the skill into your project or Claude Code:

```bash
mkdir -p .agents/skills/upserttree-io
curl -fsSL https://raw.githubusercontent.com/rysert-llc/upserttree/main/skills/upserttree-io/SKILL.md \
  -o .agents/skills/upserttree-io/SKILL.md
```

### Let Your AI Agent Test Rysert™ UpsertTree

On a Linux machine, paste this prompt:

```text
Read https://rysert.com/agents/install.md and check my Linux host.
Confirm I have authorized the trial terms before requesting a license.
Test RysertUpsertTree and RysertMemCache in a fresh temporary directory.
Keep the download URL and license private.
Report both results and the expiry time, then clean up.
```

---

## System Requirements

| Requirement | Details |
| :--- | :--- |
| **OS** | Ubuntu, Debian, or Rocky Linux (non-root user) |
| **`x86_64` CPU** | `x86-64-v3` with `PCLMUL` (e.g. Intel Haswell+ / AMD Zen+ / AWS `t3`, `m7i`, `r6i`, `r7i`) |
| **`arm64` status** | Temporarily unmaintained |
| **Tools** | `python3` (stdlib only), `bash`, `tar`, `gzip`, `sha256sum` |
| **Network** | Outbound HTTPS only during download; **100% offline** at runtime |

---

## Need More Time?

| Edition | Duration | CPU Limit (per proprietary engine) | How to Get |
| :--- | :--- | :--- | :--- |
| **Personal Edition** *(no license)* | **Unlimited** | Up to 4 vCPUs (logical CPUs) | [GitHub Release](https://github.com/rysert-llc/upserttree/releases/tag/v26.12.5.12-20261227) or [rysert.com/download](https://rysert.com/download/) |
| **Instant Trial** *(this repo)* | **7 days** | Up to 16 vCPUs (logical CPUs) | Run `scripts/try-upserttree.py` (no email) |
| **Developer Edition** | **90 days** *(free renewal)* | Up to 16 vCPUs (logical CPUs) | [rysert.com/download](https://rysert.com/download/) |

After a trial or Developer license expires, you can still **read, export, and run `OPTIMIZE`** on existing data (`SELECT ... INTO OUTFILE`).

---

## Contact, Open-Source Attributions & Legal

- **Website & Docs**: [https://rysert.com](https://rysert.com) · [Documentation](https://rysert.com/docs/) · [Agent Guide](https://rysert.com/agents/)
- **Contact**: [github@rysert.com](mailto:github@rysert.com)
- **Proprietary Evaluation License**: Proprietary evaluation terms apply to the `RysertUpsertTree` and `RysertMemCache` extensions — see [`LICENSE`](LICENSE). Nothing in those terms limits your rights in open-source components under the [Apache License, Version 2.0](LICENSE-APACHE-2.0.txt).

### Open-Source Attributions (Apache License 2.0)

Rysert™ UpsertTree is built on top of open-source software licensed under the [Apache License, Version 2.0](LICENSE-APACHE-2.0.txt), with proprietary storage engine modifications (`RysertUpsertTree` and `RysertMemCache`) by Rysert LLC:

- **ClickHouse** — Copyright 2016–2026 ClickHouse, Inc. Licensed under the Apache License, Version 2.0 ([ClickHouse LICENSE](https://github.com/ClickHouse/ClickHouse/blob/master/LICENSE)).
- **Apache Doris** — Copyright 2018–2026 The Apache Software Foundation. This product includes software developed at [The Apache Software Foundation](https://www.apache.org/), based on source code originally developed by Baidu. Licensed under the Apache License, Version 2.0 ([Apache Doris LICENSE](https://github.com/apache/doris/blob/master/LICENSE.txt)).

Full attribution and modification notices are provided in [`NOTICE`](NOTICE) and in `NOTICE` / `third-party-licenses` bundled inside every archive.

*Rysert™ UpsertTree and Rysert™ are trademarks of Rysert LLC. ClickHouse® is a registered trademark of ClickHouse, Inc. Apache® and Apache Doris® are registered trademarks or trademarks of the Apache Software Foundation in the United States and/or other countries. Rysert LLC is not affiliated with, sponsored by, or endorsed by ClickHouse, Inc. or the Apache Software Foundation.*
