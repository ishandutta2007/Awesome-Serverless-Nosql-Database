# Awesome-Serverless-Nosql-Database

<p align="center">
  <img src="assets/banner.svg" alt="Awesome Serverless NoSQL Database" width="100%" />
</p>

## Top Serverless NoSQL Database Ecosystem 🚀

**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Scale-to-Zero, Consumption Billing & Managed NoSQL Engines*  

**Last updated: March 2026**

---

This repository tracks notable **SaaS platforms** and **open-source projects** for **Serverless NoSQL Databases**. These databases decouple storage from compute, scale capacity automatically with demand, and suspend when idle—eliminating instance provisioning for unpredictable or spiky workloads.

**Examples** include MongoDB Atlas (Flex), DynamoDB, Upstash, Turso, Fauna, PlanetScale, TiDB Serverless, CockroachDB Serverless, Aurora Serverless, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This is a category where the *serverless orchestration layer* is almost always proprietary. **MongoDB** and **DynamoDB** have no open-source serverless equivalent. **TiDB**, **CockroachDB**, and **Vitess** (PlanetScale's engine) are open-source distributed databases, but the managed serverless wrappers—auto-scaling, scale-to-zero, per-request billing—are commercial products. **Turso** builds on **SQLite** (open-source), but Turso Cloud is the managed service. Self-hosting gives you the engine, not the elasticity.

---

## 🏷️ Badges

<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>

---

## 📊 Sector Overview & Market Dynamics

The **Serverless Database market** is estimated at **$12–15B globally (2024)**, projected to reach **$40B+ by 2030** (CAGR ~22%). The sector is **moderately concentrated**—AWS (DynamoDB), MongoDB, and Google (Firestore) dominate the NoSQL segment, while newer entrants (Upstash, Turso, PlanetScale, Neon, TiDB Cloud) compete on developer experience, multi-cloud, and edge capabilities. No single "winner-take-all" dynamic has fully crystallized; workload-specific preferences (key-value vs. document vs. SQL-compatible) sustain a multi-vendor landscape.

---

## SaaS/Hosted Platforms

| Product | Pricing (Starting Tier) | Free Tier Limits | Company Size (Revenue/Valuation) | Type |
|---------|------------------------|------------------|----------------------------------|------|
| **[Amazon DynamoDB](https://aws.amazon.com/dynamodb/pricing/on-demand/)** | On-demand: $1.25/M write RU, $0.25/M read RU; Storage: $0.25/GB-mo | 25 GB storage, 25 WCU, 25 RCU, 2.5M stream read requests/mo (12 months) | **Amazon/AWS**: ~$100B+ annual revenue; ~$1.5T market cap | Key-Value / Document |
| **[MongoDB Atlas Flex](https://www.mongodb.com/pricing)** | $30/mo hard cap (includes 5 GB storage, shared compute) | 5 GB storage included in $30/mo cap; no separate forever-free tier | **MongoDB Inc.**: ~$1.7B ARR (FY2024); ~$12B market cap | Document |
| **[PlanetScale](https://planetscale.com/pricing)** | Base: $29/mo (10 GB storage, 1 branch); Scaler: $39/mo (25 GB); HA: $21/mo per node (3 nodes, 1.5 GB RAM) | 10 GB storage, ~1,440 dev branch hours/mo; 1 production branch | **PlanetScale**: ~$1.5B+ valuation (Series C, 2022); ~$50-100M ARR est. | MySQL-compatible (Vitess) |
| **[TiDB Cloud Serverless](https://tidb.cloud/)** | Pay beyond free: ~$0.03/GB storage, ~$0.50/M requests | 25 GiB storage, 250M request units free/mo | **PingCAP**: ~$1-2B valuation (Series D); ~$100-200M ARR est. | MySQL-compatible Distributed SQL |
| **[CockroachDB Serverless](https://www.cockroachlabs.com/)** | $0.50/1M Request Units; $0.60/GB storage beyond free | 10 GiB storage, 50M Request Units free/mo | **Cockroach Labs**: ~$5B+ valuation (Series E, 2022); ~$100M+ ARR | PostgreSQL-compatible Distributed SQL |
| **[Upstash (Redis)](https://upstash.com/)** | $0.20/100k requests + $0.25/GB storage; Fixed: $20/mo (5 GB) | 10,000 requests/day, 256 MB storage, 1 database forever-free | **Upstash**: Private, ~$50-100M valuation (YC W21); ~$5-10M ARR est. | Redis-compatible Key-Value |
| **[Turso](https://turso.tech/)** | Dev: $4.99/mo (annual, unlimited DBs); Scaler: $24.92/mo (1,000 DBs, 24 GB) | 100 databases, 5 GB storage, 1B row reads/mo forever-free | **ChiselStrike (Turso)**: ~$50-100M valuation (Series A); ~$5-10M ARR est. | SQLite/libSQL (embedded) |
| **[Fauna](https://fauna.com/)** | Consumption: ~$0.25/100k reads, ~$1/100k writes; Storage: $0.25/GB | Free tier: 100k reads, 50k writes, 1 GB storage/mo forever-free | **Fauna Inc.**: ~$500M+ valuation (Series B); ~$20-50M ARR est. | Document/Relational (FQL) |
| **[Amazon Aurora Serverless v2](https://aws.amazon.com/rds/aurora/serverless/)** | $0.12/ACU-hour (1 ACU ≈ 2 GiB RAM); min 0 ACUs scales to zero | 750 hours/mo db.t3.micro (12 months); no perpetual free tier for serverless | **Amazon/AWS**: ~$100B+ annual revenue; ~$1.5T market cap | MySQL/PostgreSQL-compatible Relational |

> **Notes on Pricing**: All prices in USD, US-East-1 region unless noted. "Request Units" definitions vary by provider. Always check official pricing pages for current rates, regional differences, and additional costs (data transfer, backups, global tables, etc.).

---

## Open-Source GitHub Projects

| Project | GitHub_Stars | Description | License |
|---------|-------|-------------|---------|
| **[TiDB](https://github.com/pingcap/tidb)** | [![GitHub Repo stars](https://img.shields.io/github/stars/pingcap/tidb?style=social)](https://github.com/pingcap/tidb/stargazers) | Open-source distributed SQL (Apache-2.0) with MySQL compatibility, horizontal scaling, and HTAP. **TiDB Cloud Serverless** is the managed serverless offering; self-hosting provides the database but not the serverless orchestration. | Apache-2.0 |
| **[CockroachDB](https://github.com/cockroachdb/cockroach)** | [![GitHub Repo stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social)](https://github.com/cockroachdb/cockroach/stargazers) | Distributed SQL (BSL 1.1, some Apache-2.0) with Postgres wire compatibility, auto-sharding, multi-region replication. **CockroachDB Serverless** is the managed multi-tenant tier; open-source core lacks scale-to-zero and consumption billing. | BSL-1.1 |
| **[Vitess](https://github.com/vitessio/vitess)** | [![GitHub Repo stars](https://img.shields.io/github/stars/vitessio/vitess?style=social)](https://github.com/vitessio/vitess/stargazers) | MySQL clustering system (Apache-2.0) powering PlanetScale. Horizontal sharding, connection pooling (VTGate), schema management. Self-hosting requires significant ops expertise; PlanetScale adds branching and managed operations. | Apache-2.0 |
| **[MongoDB Community](https://github.com/mongodb/mongo)** | [![GitHub Repo stars](https://img.shields.io/github/stars/mongodb/mongo?style=social)](https://github.com/mongodb/mongo/stargazers) | Open-source document database (SSPL). **MongoDB Atlas Flex/Serverless** is the managed offering; community edition lacks auto-scaling and consumption billing. | SSPL |
| **[libSQL / SQLite](https://github.com/tursodatabase/libsql)** | [![GitHub Repo stars](https://img.shields.io/github/stars/tursodatabase/libsql?style=social)](https://github.com/tursodatabase/libsql/stargazers) | SQLite (public domain); libSQL is an open-source fork (MIT) with replication and HTTP access. **Turso** builds on libSQL for serverless; the multi-tenant orchestration is proprietary. | MIT |
| **[ScyllaDB](https://github.com/scylladb/scylladb)** | [![GitHub Repo stars](https://img.shields.io/github/stars/scylladb/scylladb?style=social)](https://github.com/scylladb/scylladb/stargazers) | High-performance NoSQL (AGPL) compatible with Cassandra/CQL. Not serverless—requires provisioned clusters. | AGPL-3.0 |
| **[CouchDB](https://github.com/apache/couchdb)** | [![GitHub Repo stars](https://img.shields.io/github/stars/apache/couchdb?style=social)](https://github.com/apache/couchdb/stargazers) | Document database (Apache-2.0) with HTTP API and replication. Not serverless, but suitable for offline-first and edge scenarios. | Apache-2.0 |
| **[Lazlo DB](https://github.com/lazlo-db/lazlo)** | [![GitHub Repo stars](https://img.shields.io/github/stars/lazlo-db/lazlo?style=social)](https://github.com/lazlo-db/lazlo/stargazers) | Experimental serverless NoSQL built with Node.js and MessagePack; data in `.laz` files. Early-stage (last commit 2025), not production-ready. | MIT |

> **Frameworks for building custom systems**: For a **serverless NoSQL experience**, the open-source path requires assembling components: **TiDB** or **CockroachDB** for distributed SQL with self-managed Kubernetes (TiDB Operator, CockroachDB Operator), plus custom autoscaling (KEDA, Karpenter) and metering. **Vitess** covers MySQL sharding. **libSQL** provides an embedded SQLite foundation for edge deployments. **MongoDB Community** is an option if SSPL licensing is acceptable. The managed serverless convenience (scale-to-zero, per-request billing, zero ops) remains a proprietary layer on top of these open engines.

---

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

⭐ **Star the repo if you find it useful!**

---

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **"Serverless" definitions vary**: Neon (Postgres) and CockroachDB Serverless scale to zero; PlanetScale and Turso do not scale compute to zero but idle databases cost only storage; MongoDB Atlas Flex has a hard $30/month cap but does not scale to zero. Aurora Serverless v2 scales to zero only when min ACU is set to 0.
- **Open-source gives you the engine, not the serverless layer**: TiDB, CockroachDB, Vitess, and libSQL are open-source, but auto-scaling, scale-to-zero, and per-request billing are proprietary to their managed offerings.
- **Pricing models differ significantly**: DynamoDB per-request units, Upstash per-request, Turso per-database, MongoDB Flex ops-per-second tiers. The cheapest option depends entirely on your read/write ratio, idle time, and data volume.
- **MongoDB Community is SSPL-licensed** (not OSI-approved); verify compatibility with your distribution model before adopting.
- **Lazlo DB is experimental** and not suitable for production use.

---

---

##  Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Serverless-Nosql-Database&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Serverless-Nosql-Database&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Serverless-Nosql-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Serverless-Nosql-Database&type=date&legend=top-left)

---

## ❤️ Support

Thank you for using **Awesome-Serverless-Nosql-Database**! If you find this list helpful, please consider:

- ⭐ **Starring** this repository
- 🍴 **Forking** and contributing your favorite serverless databases
- 📢 **Sharing** with your network
- ☕ **Buying me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

Your support keeps this project alive and growing. Together, let's make database elasticity more transparent, cost-predictable, and honestly scoped.

---

**Made for developers, platform engineers, and architects evaluating serverless NoSQL and distributed SQL options.**
