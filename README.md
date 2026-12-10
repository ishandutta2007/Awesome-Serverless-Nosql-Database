# Awesome-Serverless-Nosql-Database

# Top Serverless NoSQL Database Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Scale-to-Zero, Consumption Billing & Managed NoSQL Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Serverless NoSQL Databases**. These databases decouple storage from compute, scale capacity automatically with demand, and suspend when idle—eliminating instance provisioning for unpredictable or spiky workloads.

**Examples** include MongoDB Atlas (Flex), DynamoDB, Upstash, Turso, Fauna, PlanetScale, TiDB Serverless, CockroachDB Serverless, Aurora Serverless, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This is a category where the *serverless orchestration layer* is almost always proprietary. **MongoDB** and **DynamoDB** have no open-source serverless equivalent. **TiDB**, **CockroachDB**, and **Vitess** (PlanetScale's engine) are open-source distributed databases, but the managed serverless wrappers—auto-scaling, scale-to-zero, per-request billing—are commercial products. **Turso** builds on **SQLite** (open-source), but Turso Cloud is the managed service. Self-hosting gives you the engine, not the elasticity.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Atlas Flex](https://www.mongodb.com/pricing)**  
  Atlas's usage-based tier (replacing legacy Serverless) with 5 GB storage included, shared compute, and a **hard cap at $30/month** to prevent bill shock. Legacy serverless billed per document read/write and was retired after users reported costs "54 times more than it should" on near-empty instances . Flex bills by ops-per-second tiers with predictable ceilings.

- **[Amazon DynamoDB](https://aws.amazon.com/dynamodb/pricing/on-demand/)**  
  The original serverless NoSQL database; on-demand mode charges per read/write request unit (4 KB strongly consistent read = 1 RCU) with no capacity planning. Storage at ~€0.30/GB-month in EU regions . Scales to any throughput but costs can escalate with advanced features like DAX or Global Tables .

- **[Upstash (Redis)](https://upstash.com/)**  
  Serverless Redis with **per-request pricing** ($0.2 per 100k requests) plus storage ($0.25/GB). A 1 GB database with 1M monthly requests costs ~$2.25, versus $22–24 for instance-based Redis alternatives . Optional budget caps stop operations when spending limits are hit; Fixed plans available for steady high throughput.

- **[Turso](https://turso.tech/)**  
  Serverless SQLite (libSQL) with **database-per-tenant economics**. Free tier includes 100 databases and 5 GB storage; Developer plan $4.99/month (annual) for unlimited databases. Scaler plan at $24.92/month covers 1,000 tenant databases with 24 GB storage—versus $12,000+ for 1,000 RDS instances . Idle databases cost only storage.

- **[Fauna](https://fauna.com/)**  
  Transactional NoSQL with GraphQL interface and multi-cloud distribution. Designed for SaaS and consumer apps prioritizing consistency over analytics workloads. Free tier with consumption-based billing; proprietary (not open-source) .

- **[PlanetScale](https://planetscale.com/pricing)**  
  MySQL-compatible (Vitess) and Postgres-compatible database with branching and non-blocking schema changes. Base plan includes 10 GB storage and ~1,440 development branch hours; HA clusters from $21/month (3 nodes, 1.5 GB RAM total) . Metal clusters use local NVMe for higher IOPS. Branching enables testing schema changes before production .

- **[TiDB Cloud Serverless](https://tidb.cloud/)**  
  MySQL-compatible distributed SQL with **25 GiB free storage and 250 million free reads**; pay only for usage beyond. Claims 80% savings versus RDS . Auto-scales storage and compute; suited for startups and spiky workloads.

- **[CockroachDB Serverless](https://www.cockroachlabs.com/)**  
  Distributed SQL with **10 GiB free storage and 50M Request Units**; scales to zero when idle. Data replicated in triplicate within a single region across AZs. Shared infrastructure with data isolation; consumption-based billing beyond free limits .

- **[Amazon Aurora Serverless v2](https://aws.amazon.com/rds/aurora/serverless/)**  
  Auto-scaling relational database (MySQL/PostgreSQL compatible) billed per ACU-hour (1 ACU ≈ 2 GiB RAM). Scales to zero when minimum capacity is 0 ACUs; supports full Aurora features including Multi-AZ and Global Database . Not NoSQL, but included as the relational serverless benchmark.

## Open-Source GitHub Projects

- **[TiDB](https://github.com/pingcap/tidb)**  
  Open-source distributed SQL database (Apache-2.0) with MySQL compatibility, horizontal scaling, and HTAP capabilities. **TiDB Cloud Serverless** is the managed serverless offering built on this engine; self-hosting provides the database but not the serverless orchestration (auto-scaling, per-request billing) .

- **[CockroachDB](https://github.com/cockroachdb/cockroach)**  
  Open-source distributed SQL (BSL 1.1, with some Apache-2.0 components) with Postgres wire compatibility, automatic sharding, and multi-region replication. **CockroachDB Serverless** is the managed multi-tenant tier; the open-source core does not include scale-to-zero or consumption billing .

- **[Vitess](https://github.com/vitessio/vitess)**  
  Open-source MySQL clustering system (Apache-2.0) powering PlanetScale. Provides horizontal sharding, connection pooling (VTGate), and schema management. Self-hosting requires significant operational expertise; PlanetScale adds branching and managed operations .

- **[SQLite / libSQL](https://github.com/tursodatabase/libsql)**  
  SQLite is the most deployed database engine (public domain); libSQL is an open-source fork (MIT) with replication and HTTP access. **Turso** builds on libSQL for its serverless offering, but the serverless multi-tenant orchestration is proprietary .

- **[MongoDB Community](https://github.com/mongodb/mongo)**  
  Open-source document database (SSPL, not OSI-approved). **MongoDB Atlas Flex/Serverless** is the managed offering; the community edition does not include Atlas's auto-scaling or consumption billing .

### Additional Strong Open-Source Options

- **Lazlo DB** — Experimental serverless NoSQL built with Node.js and MessagePack; data stored in `.laz` files, no isolated environment required. Early-stage (last commit 2025), not production-ready .
- **ScyllaDB** — Open-source NoSQL (AGPL) compatible with Cassandra/CQL; high-performance but not serverless—requires provisioned clusters.
- **CouchDB** — Open-source document database (Apache-2.0) with HTTP API and replication; not serverless, but suitable for offline-first and edge scenarios.

**Frameworks for building custom systems**: For a **serverless NoSQL experience**, the open-source path requires assembling components: **TiDB** or **CockroachDB** for distributed SQL with self-managed Kubernetes (using operators like TiDB Operator or CockroachDB Operator), plus custom autoscaling (KEDA, Karpenter) and metering. **Vitess** covers MySQL sharding. **libSQL** provides an embedded SQLite foundation for edge deployments. **MongoDB Community** is an option if SSPL licensing is acceptable. The managed serverless convenience (scale-to-zero, per-request billing, zero ops) remains a proprietary layer on top of these open engines.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Serverless" definitions vary**: Neon (Postgres) and CockroachDB Serverless scale to zero; PlanetScale and Turso do not scale compute to zero but idle databases cost only storage; MongoDB Atlas Flex has a hard $30/month cap but does not scale to zero . Aurora Serverless v2 scales to zero only when min ACU is set to 0 .
- **Open-source gives you the engine, not the serverless layer**: TiDB, CockroachDB, Vitess, and libSQL are open-source, but auto-scaling, scale-to-zero, and per-request billing are proprietary to their managed offerings.
- **Pricing models differ significantly**: DynamoDB per-request units , Upstash per-request , Turso per-database , MongoDB Flex ops-per-second tiers . The cheapest option depends entirely on your read/write ratio, idle time, and data volume.
- **MongoDB Community is SSPL-licensed** (not OSI-approved); verify compatibility with your distribution model before adopting.
- **Lazlo DB is experimental** and not suitable for production use .

---

**Made for developers, platform engineers, and architects evaluating serverless NoSQL and distributed SQL options.**  
Let's make database elasticity more transparent, cost-predictable, and honestly scoped.
