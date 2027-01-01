![Awesome Dynamic Schema & Runtime Fields Banner](assets/banner.svg)

# Awesome Dynamic Schema & Runtime Fields

<p>
<a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
<a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
<a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

## Top Dynamic Schema-on-Read, Computed Fields & Semi-Structured Data Ecosystem

**Curated List of Enterprise SaaS Platforms & Open-Source GitHub Projects**  

*Focused on Schema-on-Read, Computed Virtual Fields, Dynamic Mapping, Schema Evolution, JSON/VARIANT Engines & Flexible Document Databases*  

**Last updated: January 2027**

This repository tracks the leading **SaaS platforms** and **open-source projects** for **Dynamic Schema & Runtime Fields**. These data engineering, search, and backend tools evaluate fields dynamically at query time, infer and evolve schemas automatically on ingestion, support semi-structured `JSON`/`VARIANT` columns, and expose virtual/computed attributes without rigid upfront schema migrations or costly reindexing.



**Examples** include Elastic Runtime Fields, Snowflake, Databricks, Google BigQuery, Cribl, ChaosSearch, MongoDB Atlas, Airtable, Hasura, and Contentful (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, schema-on-read log parsing, dynamic JSON/Variant indexing, generated virtual columns, and dynamic headless schemas — ideal for data engineers, search architects, and full-stack developers building adaptable, schema-flexible data platforms.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The global market for dynamic schema, semi-structured data, and schema-on-read analytics platforms is estimated at **$45B+ annually** (spanning cloud data warehouses, document databases, observability pipelines, and composable CMSs). The sector is **moderately fragmented**: hyperscale cloud data platforms (Google BigQuery, Databricks, Snowflake) capture the majority of enterprise analytics spend, while specialized open-source and SaaS engines compete vigorously across search, observability, and developer-facing APIs.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google BigQuery (JSON & Schema Auto-Detection)](https://cloud.google.com/bigquery)** | Serverless cloud data warehouse offering native `JSON` data types, automatic schema inference on load, and flexible schema-on-read querying over external data lakes. | `$6.25/TB` queried | Free tier: 1 TB queries/mo & 10 GB storage/mo forever | `$40B+ ARR` (Google Cloud) |
| **[Databricks (Delta Lake Schema Evolution & Variant)](https://databricks.com)** | Data intelligence platform supporting automatic schema evolution, rescued data columns, and high-performance semi-structured `VARIANT` types in Delta Lake and Iceberg. | `$0.07/DBU` (~`$99/mo` est.) | 14-day free trial (or Community Edition with 15GB cluster) | `$62B valuation` (`$3B+ ARR`) |
| **[Snowflake (VARIANT & Dynamic Tables)](https://snowflake.com)** | Cloud data platform featuring native `VARIANT` semi-structured data types, automatic schema inference, and virtual computed columns over JSON, Parquet, and Avro. | `$2.00/credit` (~`$40/mo` min) | 30-day free trial with `$400` in credits, no CC required | `$50B+ market cap` (`$3.6B+ ARR`) |
| **[MongoDB Atlas](https://mongodb.com)** | Managed document database built around a polymorphic, dynamic BSON schema model with dynamic field indexing (wildcard indexes) and computed aggregation views. | `$9/mo` (Shared) / `$57/mo` (Dedicated) | Free forever M0 cluster (512 MB storage, shared RAM) | `$18B+ market cap` (`$2B+ ARR`) |
| **[Elastic Runtime Fields (Elastic Cloud)](https://elastic.co)** | Schema-on-read capability in Elasticsearch and Kibana allowing users to define computed fields via Painless scripts that are evaluated dynamically at query time without reindexing. | `$95/mo` (Standard) | 14-day free trial, full Elastic Cloud features, no CC required | `$10B+ market cap` (`$1.4B+ ARR`) |
| **[Airtable](https://airtable.com)** | Cloud collaborative database and low-code platform allowing users to dynamically add formula fields, rollups, lookups, and schema views on the fly. | `$20/seat/mo` (Team) | Free forever: up to 5 editors, 1,000 records/base, 1 GB attachments | `$11B valuation` (`$400M+ est. ARR`) |
| **[Cribl Stream / Cribl Lake](https://cribl.io)** | Observability pipeline and data lake enabling real-time schema shaping, dynamic field extraction, and schema-agnostic replay over raw telemetry data. | `$1,000/mo` (Standard) | Free forever up to 1 TB/day ingest (Cloud, single worker group) | `$3.5B valuation` (`$200M+ ARR`) |
| **[Contentful](https://contentful.com)** | API-first composable content platform enabling dynamic content modeling, custom JSON fields, and live GraphQL/REST schema introspection. | `$300/mo` (Basic) | Free forever: up to 5 users, 25,000 records, 1 space | `$3B valuation` (`$200M+ est. ARR`) |
| **[Hasura Cloud](https://hasura.io)** | Instant GraphQL and REST API engine featuring remote schemas, computed fields, and dynamic permission-driven data models over relational and document databases. | `$99/mo` (Standard) | Free forever: 1 GB/mo data pass-through, 60 req/min | `$1B valuation` (`$25M+ est. ARR`) |
| **[ChaosSearch](https://chaossearch.io)** | Cloud data lake engine that automatically discovers, indexes, and projects dynamic relational and search schemas directly onto raw JSON/log files in object storage. | `$1,500/mo` (est. entry) | 14-day free trial / guided POC on your own S3/GCS bucket | `$100M+ raised` (`$15M+ est. ARR`) |



## 🛠️ Open-Source GitHub Projects

- **[Supabase](https://github.com/supabase/supabase)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/supabase?style=social&color=white)](https://github.com/supabase/supabase/stargazers)  
  Open-source Postgres developer platform with dynamic REST/GraphQL APIs, JSONB support, and real-time schema reflection.

- **[Strapi](https://github.com/strapi/strapi)** [![GitHub_Stars](https://img.shields.io/github/stars/strapi/strapi?style=social&color=white)](https://github.com/strapi/strapi/stargazers)  
  Leading open-source headless CMS providing a visual Content-Type Builder for dynamically defining schemas, dynamic zones, and customizable REST/GraphQL endpoints.

- **[NocoDB](https://github.com/nocodb/nocodb)** [![GitHub_Stars](https://img.shields.io/github/stars/nocodb/nocodb?style=social&color=white)](https://github.com/nocodb/nocodb/stargazers)  
  Open-source Airtable alternative that transforms any relational database into a dynamic smart spreadsheet with runtime formula columns, rollups, and lookups.

- **[Meilisearch](https://github.com/meilisearch/meilisearch)** [![GitHub_Stars](https://img.shields.io/github/stars/meilisearch/meilisearch?style=social&color=white)](https://github.com/meilisearch/meilisearch/stargazers)  
  Open-source, lightning-fast search engine with schemaless JSON document ingestion and automatic dynamic field indexing.

- **[Apache Spark (Schema Inference & Rescued Data)](https://github.com/apache/spark)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Unified open-source analytics engine featuring dynamic schema inference, `from_json` runtime parsing, and schema merging across distributed datasets.

- **[ClickHouse (JSON Type, Materialized & Alias Columns)](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  High-performance open-source columnar database offering a dynamic columnar `JSON` data type alongside `ALIAS` (query-time runtime) and `MATERIALIZED` virtual columns.

- **[Hasura GraphQL Engine (OSS)](https://github.com/hasura/graphql-engine)** [![GitHub_Stars](https://img.shields.io/github/stars/hasura/graphql-engine?style=social&color=white)](https://github.com/hasura/graphql-engine/stargazers)  
  Open-source instant GraphQL API server supporting SQL-backed computed fields, dynamic schema stitching, and real-time schema reflection.

- **[jq](https://github.com/jqlang/jq)** [![GitHub_Stars](https://img.shields.io/github/stars/jqlang/jq?style=social&color=white)](https://github.com/jqlang/jq/stargazers)  
  Ubiquitous command-line and pipeline JSON processor for runtime querying, slicing, and dynamic field computation.

- **[Directus](https://github.com/directus/directus)** [![GitHub_Stars](https://img.shields.io/github/stars/directus/directus?style=social&color=white)](https://github.com/directus/directus/stargazers)  
  Open-source headless CMS and backend data platform that dynamically mirrors any SQL database schema into instant REST/GraphQL APIs and no-code data studio views.

- **[SurrealDB](https://github.com/surrealdb/surrealdb)** [![GitHub_Stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white)](https://github.com/surrealdb/surrealdb/stargazers)  
  Multi-model open-source database combining schemafull, schemaless, and hybrid graph-document fields with computed futures.

- **[MongoDB Community Server](https://github.com/mongodb/mongo)** [![GitHub_Stars](https://img.shields.io/github/stars/mongodb/mongo?style=social&color=white)](https://github.com/mongodb/mongo/stargazers)  
  Leading open-source document database natively supporting flexible, polymorphic schemas, wildcard indexes on dynamic keys, and runtime `$addFields` projections.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  In-process open-source analytical SQL engine featuring automatic schema inference over messy JSON/CSV/Parquet files, `UNION_BY_NAME` schema evolution, and generated columns.

- **[Typesense](https://github.com/typesense/typesense)** [![GitHub_Stars](https://img.shields.io/github/stars/typesense/typesense?style=social&color=white)](https://github.com/typesense/typesense/stargazers)  
  Open-source typo-tolerant search engine supporting dynamic `auto` schema fields and schemaless JSON object indexing.

- **[Vector](https://github.com/vectordotdev/vector)** [![GitHub_Stars](https://img.shields.io/github/stars/vectordotdev/vector?style=social&color=white)](https://github.com/vectordotdev/vector/stargazers)  
  High-performance open-source observability pipeline written in Rust using Vector Remap Language (VRL) to dynamically parse, enrich, and reshape unstructured logs at runtime.

- **[PostgreSQL (JSONB & Generated Columns)](https://github.com/postgres/postgres)** [![GitHub_Stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers)  
  Advanced open-source relational database combining strict ACID tables with binary `JSONB` dynamic documents, GIN indexing, and virtual/stored generated columns.

- **[Apache Doris](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  Modern open-source MPP analytical database featuring a native `VARIANT` dynamic semi-structured data type that automatically extracts subcolumns into columnar storage.

- **[OpenSearch (Derived Fields & Dynamic Mapping)](https://github.com/opensearch-project/OpenSearch)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/OpenSearch?style=social&color=white)](https://github.com/opensearch-project/OpenSearch/stargazers)  
  Open-source distributed search engine supporting query-time derived fields, dynamic field mapping templates, and runtime script fields without reindexing.

- **[StarRocks](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  High-performance open-source analytical database supporting semi-structured `JSON` querying, generated columns, and dynamic schema changes without table locks.

- **[Delta Lake](https://github.com/delta-io/delta)** [![GitHub_Stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers)  
  Open-source storage layer offering automatic schema enforcement and `mergeSchema` evolution for evolving semi-structured streaming and batch pipelines.

- **[Apache Iceberg](https://github.com/apache/iceberg)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  Open-source lakehouse table format supporting full, safe in-place schema evolution (add, drop, rename, reorder, widen columns) without rewriting underlying data files.

- **[dlt (data load tool)](https://github.com/dlt-hub/dlt)** [![GitHub_Stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Open-source Python library that automatically infers schemas from nested, dynamic JSON APIs, normalizes structures, and evolves destination tables seamlessly.

- **[Baserow](https://github.com/bram2w/baserow)** [![GitHub_Stars](https://img.shields.io/github/stars/bram2w/baserow?style=social&color=white)](https://github.com/bram2w/baserow/stargazers)  
  Open-source no-code database and Airtable alternative enabling users to create tables, dynamic formula fields, and API-accessible schemas in real time.

- **[JSONata](https://github.com/jsonata-js/jsonata)** [![GitHub_Stars](https://img.shields.io/github/stars/jsonata-js/jsonata?style=social&color=white)](https://github.com/jsonata-js/jsonata/stargazers)  
  Lightweight open-source query and transformation language for JSON data enabling declarative runtime field extraction and computation across APIs and streams.

### ✨ Additional Strong Open-Source Options

- **[Apache Avro](https://github.com/apache/avro)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/avro?style=social&color=white)](https://github.com/apache/avro/stargazers) for open-source schema evolution contracts with forward and backward compatibility rules.
- **[Gel (formerly EdgeDB)](https://github.com/geldata/gel)** [![GitHub_Stars](https://img.shields.io/github/stars/geldata/gel?style=social&color=white)](https://github.com/geldata/gel/stargazers) for next-generation open-source graph-relational database featuring declarative schema migrations and computed properties.
- Many community **Elasticsearch Painless runtime field scripts** and **PostgreSQL JSONB functional index templates**.



**Frameworks for building custom systems**: Combine **OpenSearch** or **ClickHouse** (`JSON` + `ALIAS` runtime columns) with **Vector** (dynamic ingestion parsing), **Apache Iceberg** (schema-evolving lakehouse), and **Directus** or **Hasura** (dynamic API layer) for a flexible, schema-adaptable data platform.



## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Query-time runtime fields and unindexed dynamic JSON scans evaluate scripts across matching documents on every query; promote frequently queried or aggregated runtime fields to indexed/materialized columns to prevent CPU spikes and high query latency.

- Uncontrolled dynamic field mapping ("mapping explosion") in search engines can exhaust cluster memory; always configure field limits, dynamic templates, and schema governance policies.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Dynamic-Schema-Runtime-Fields&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Dynamic-Schema-Runtime-Fields&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Dynamic Schema & Runtime Fields**! If you found this curated list helpful, please consider **starring**, **forking**, and **sharing** this repository with your team and community.

☕ [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)
