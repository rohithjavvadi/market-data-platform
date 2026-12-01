# Market Data Platform

An end-to-end market data platform with streaming and batch paths. Live trades go through Kafka (Redpanda) into an S3 lake, are processed with Spark, and are modeled with dbt into a Snowflake star schema. Airflow orchestrates the batch work, a DynamoDB table serves the latest price per symbol, and GitHub Actions runs CI/CD. All infrastructure is defined in Terraform. A research agent answers questions about the companies' SEC filings and stock performance with cited sources, using hybrid retrieval and a local LLM.

> **Status (December 2026):** the Snowflake warehouse ran on a 30-day trial from 2026-11-01 to 2026-12-01 and is now frozen. The dashboard serves a Parquet snapshot exported on the last day, the dbt docs stay published, and the final marts are archived in S3. The lake, streaming and AI agent need no Snowflake.

[![ci](https://github.com/rohithjavvadi/market-data-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/rohithjavvadi/market-data-platform/actions/workflows/ci.yml)
[![cd](https://github.com/rohithjavvadi/market-data-platform/actions/workflows/cd.yml/badge.svg)](https://github.com/rohithjavvadi/market-data-platform/actions/workflows/cd.yml)

- **Live dashboard:** https://market-data-platform-uabfddrsccndd8xenczr9c.streamlit.app/
- **dbt docs and lineage:** https://rohithjavvadi.github.io/market-data-platform/

![Dashboard](docs/img/dashboard.png)

## What it does

- **Streams** live trades from the Finnhub websocket (5 US equities plus BTC/USDT) into Redpanda. Malformed messages go to a dead-letter topic.
- **Lands** raw data in an S3 bronze layer as Parquet. The sources are the trade stream, 5 years of daily bars from Tiingo, and SEC EDGAR company filings.
- **Processes** the lake with PySpark (bronze → silver trades → 1-minute OHLCV bars) and checks the result against the warehouse in an exact parity gate.
- **Models** a star schema in Snowflake with dbt: staging models, an SCD Type 2 security dimension, a date dimension, and two incremental fact tables.
- **Serves** the latest price per symbol from DynamoDB, updated by a second consumer on the same stream.
- **Orchestrates** batch work with Airflow 3, with retries, failure alerts and run deadlines.
- **Answers research questions** with an agent over the latest 10-K and 10-Q filings and the price history: hybrid keyword + vector search, a local LLM (qwen3:8b via Ollama), citations checked in code, and measured retrieval and end-to-end evals.
- **Tests and ships** every change through GitHub Actions: lint, unit tests, Terraform validation, and dbt "Slim CI" into a throwaway schema for each PR. Merges deploy to PROD.

## Architecture

```mermaid
flowchart LR
    FH[Finnhub websocket] --> P[finnhub-producer]
    P --> K[(Redpanda: trades.raw, 6 partitions)]
    P -. malformed .-> DLQ[(trades.dlq)]
    K --> BW[bronze-writer]
    K --> LW[latest-price-writer]
    BW --> B[(S3 bronze, Parquet)]
    LW --> D[(DynamoDB: mdp-latest-price)]
    TI[Tiingo daily bars] --> B
    SEC[SEC EDGAR filings] --> B
    B --> SP[Spark: silver trades, 1m bars]
    SP --> S[(S3 silver)]
    B -- COPY INTO --> R[(Snowflake RAW)]
    R --> DBT[dbt: staging, SCD2 snapshot, marts]
    DBT --> M[(Snowflake PROD_MARTS)]
    S -. parity gate .- M
    M --> APP[Streamlit dashboard]
    D --> APP
    SEC -. 10-K/10-Q text .-> EMB[(S3: embedded filing chunks)]
    EMB --> AG[Research agent: hybrid search + Ollama]
    M -. price snapshot .-> AG
```

Airflow runs COPY, dbt, the Spark jobs and the parity gate every 15 minutes during market hours, and runs the Tiingo and EDGAR extracts nightly. The streaming services run continuously in Docker.

| Layer | Tooling |
|---|---|
| Ingestion | Python producers/consumers, Redpanda (Kafka API), confluent-kafka |
| Lake | S3 (bronze/silver Parquet), lifecycle to Standard-IA |
| Processing | PySpark 4 (S3A), dynamic partition overwrite |
| Warehouse | Snowflake (key-pair service users, resource monitor) |
| Modeling | dbt Core, dbt snapshots, dbt-expectations |
| Serving | DynamoDB (NoSQL), Streamlit |
| Orchestration | Airflow 3 (retries, callbacks, Deadline Alerts) |
| Infrastructure | Terraform (AWS + Snowflake providers, S3 state with native locking) |
| CI/CD | GitHub Actions, ruff, sqlfluff, pytest, branch protection |
| AI | sentence-transformers (bge-small-en-v1.5), DuckDB (BM25 full-text + vector search), Ollama (qwen3:8b) |

## Data model

![Lineage](docs/img/lineage.png)

| Model | Type | Grain | Notes |
|---|---|---|---|
| `fct_daily_bars` | Incremental fact | ticker × trading day | Adjusted OHLCV and daily return. Joins `dim_security` point-in-time on the bar date. Merges a 10-day lookback to absorb late Tiingo corrections. |
| `fct_ohlcv_1m` | Incremental fact | symbol × minute | Built from deduplicated trades. Recomputes only bars touched by trades loaded in the last hour, so late data is handled. |
| `dim_security` | SCD Type 2 | ticker × version | From a dbt snapshot of SEC company profiles, unioned with a seed for non-SEC instruments (crypto). Has `valid_from`, `valid_to` and `is_current`. |
| `dim_date` | Dimension | calendar day | 2021–2030. `is_market_day` is derived from actual trading days. |

The snapshot recorded a real change during the project: on 2026-11-19 Apple's fiscal-year-end field in its SEC profile changed from `0926` to `0925`, so the old `AAPL` row was closed (`valid_to` set, `is_current = false`) and a new current row opened. Daily bars before that date still join to the old version.

Trades are deduplicated on `(kafka_partition, kafka_offset)` because the stream is at-least-once. Spark and dbt apply the same rule, and the parity gate checks that both produce identical 1-minute bars on all 7 columns.

## Orchestration

| DAG | Schedule | Tasks |
|---|---|---|
| `mdp_pipeline` | Every 15 min, weekdays 14:00–21:45 UTC | `copy_into_raw` → `dbt_build` + `dbt_source_freshness`; `spark_bronze_to_silver` → `spark_silver_to_bars_1m`; both branches → `bars_parity_check` |
| `mdp_daily_refresh` | 01:15 UTC, Tue–Sat | Tiingo incremental daily bars, SEC EDGAR extract (bronze only) |

- Run dates come from the DAG run (`logical_date`, or `run_after` for manual runs), not the wall clock, so reruns and backfills are reproducible.
- Retries use exponential backoff. An `on_failure_callback` fires after the final retry, and Deadline Alerts fire when a run is still unfinished 20 or 60 minutes after it was queued. Alerts are appended to a log file and can also be sent to a webhook.
- The warehouse pipeline runs only around market hours to stay within the Snowflake credit budget. Ingestion runs around the clock, so the first run each morning picks up overnight data.
- Both DAGs were paused on 2026-12-01 when the Snowflake trial ended.

<!-- ![Airflow](docs/img/airflow-grid.png) -->

## Data quality and testing

- **74 dbt tests**: `unique`, `not_null`, `relationships` and `accepted_values`, plus dbt-expectations checks for value ranges, OHLC consistency (`high ≥ open/close ≥ low`), row counts and recency. There are freshness checks on all three sources. A failing test fails `dbt_build`, and that fails the Airflow run.
- **Lake/warehouse parity gate**: Spark and Snowflake 1-minute bars must match exactly.
- **66 pytest unit tests**: 17 for the Spark jobs (on fixture data), 5 for the latest-price consumer logic, 2 for the producer liveness rule, and 42 for the AI agent (section splitting, chunking, search, price stats, the agent loop with a scripted fake LLM, citation guardrail, eval scoring). None of them need a network, a warehouse or a model.
- **Source freshness** is a separate pipeline task. It is the only check that fails when data simply stops arriving: Spark, COPY, dbt tests and the parity gate all stay green on "no new data" (see the incident below).

## CI/CD

| Workflow | Trigger | What runs |
|---|---|---|
| `ci` | Pull request, push to `main` | `lint` (ruff, ruff format, sqlfluff), `test` (pytest with Java 17), `terraform` (fmt, validate, with no credentials), `dbt` (PRs only) |
| `cd` | Merge to `main` | `dbt build --target prod`, then publishes dbt docs to GitHub Pages |
| `pr-cleanup` | PR closed | Drops that PR's `PR_<n>_*` Snowflake schemas |

**Slim CI:** each PR builds only the models it changed, plus everything downstream (`state:modified+`), into its own `PR_<n>` schema. Unchanged parents are read from PROD (`--defer`).

**Branch protection:** `main` requires a PR and all four checks to pass.

As a test, a PR that multiplied `daily_return` by 100 (a units bug) was caught by a dbt-expectations range test that failed on 4,127 rows. The merge was blocked.

![CI blocking a broken PR](docs/img/ci-blocked.png)

Terraform `plan`/`apply` deliberately stay manual, so that AWS admin and Snowflake ACCOUNTADMIN credentials never go into GitHub.

## Security

Each component runs as its own least-privilege identity:

| Identity | Scope |
|---|---|
| `LOADER_SVC` (Snowflake) | COPY into `RAW.MARKET` |
| `DBT_SVC` (Snowflake) | Transform role; owns the dev, CI and prod schemas |
| `REPORTER_SVC` (Snowflake) | `SELECT` on `PROD_MARTS` only, including future tables and views; staging is denied |
| `mdp-snowflake-reader` (IAM) | Read-only on the lake buckets, for the Snowflake stages |
| `mdp-ddb-writer` (IAM) | `UpdateItem` on the price table only |
| `mdp-ddb-reader` (IAM) | `GetItem`/`Scan` on the price table only |

All Snowflake users authenticate with key pairs. Only public keys are committed. Secrets live in gitignored env files, Streamlit secrets, and GitHub Actions secrets.

## Metrics

| Metric | Value |
|---|---|
| Daily bars | 1,257 trading days per ticker (5-year backfill); 6,325 rows at the end of the trial |
| SEC EDGAR facts | 137,730 rows in staging |
| Trade dedup (2-day Spark window) | 934,018 bronze rows → 932,346 silver rows |
| Stream-to-DynamoDB batching | ~150 trades per write (1,845 messages → 12 conditional upserts), within the free tier |
| `mdp_pipeline` run time | ~2.3 min for all 6 tasks |
| Tests | 74 dbt, 66 pytest |
| Live market session in S3 (2026-11-19, 11:07 ET to the close) | 1,659 Parquet objects, 36.4 MiB (5 equities + BTC) |
| Scheduled runs that session | Every 15-minute run green except one (13:15 ET), which correctly failed on a real 2-hour data stall (incident below) |
| Final warehouse state (2026-12-01) | `RAW.MARKET.TRADES` 3,459,658 rows; `fct_ohlcv_1m` 5,807; `fct_daily_bars` 6,325; `dim_security` 7 (6 current + 1 SCD2 history row) |
| Warehouse cost per live session | 1.35 credits (2026-11-19), about $3.70 |

The planned five-day unattended run was not completed: the pipeline runs on a laptop that was not available during market hours on most weekdays. Market-hours behaviour was verified on the 2026-11-19 session only.

### Incident: silent websocket (2026-11-19)

| Time (ET) | Event |
|---|---|
| 11:08 | Finnhub returned `502 Bad Gateway`. The producer backed off, reconnected and re-subscribed, but the socket then delivered no trades. Websocket pings kept succeeding, so the connection looked healthy. |
| 11:08–13:20 | Kafka high-watermarks and the bronze writer were flat. Spark, COPY, `dbt build` and the parity gate stayed green, because "no new data" is consistent data. |
| 13:20 | `dbt source freshness` crossed its 2-hour error threshold on `raw_market.trades`; the run failed and the failure alert fired. |
| 13:31 | Manual producer restart; trades flowed again (~50 messages/s). |
| ~17:45 | Root-cause fix merged and deployed: a liveness watchdog in the producer reconnects after 120 s without a trade during market hours (600 s otherwise, when only BTC trades). |

Two later runs (16:30 and 16:45 ET) failed on DNS errors from a local network outage; retries, failure alerts and deadline alerts all fired.

## Cost

| Item | Guardrail | Actual |
|---|---|---|
| AWS (S3, DynamoDB, IAM) | $20/month budget with alerts at $10 and $20; DynamoDB provisioned within the free tier | $0.00 for November 2026 (all within the free tier) |
| Snowflake | XS warehouse, 60 s auto-suspend, resource monitor at 25 credits/month | $33.42 for the month (~12.1 credits), paid from the $400 trial |
| AI agent | Local embeddings and local LLM; no paid API | $0 |
| Redpanda, Airflow, Spark | Run locally in Docker or on the host | $0 |
| Streamlit Community Cloud, GitHub Pages | Free tier | $0 |

The most expensive Snowflake day (4.99 credits, 2026-11-07) combined CI/CD development with the original schedule of a run every 15 minutes around the clock. Each wake of the warehouse is billed for at least 60 seconds, so that schedule cost about 3 credits a day on its own; moving to market hours only brought a live trading session down to about 1.35 credits.

## Research agent

`ai/` adds a question-answering agent over the latest 10-K and 10-Q of the five companies plus their price history.

- **Ingest:** filings are split into their Items (Risk Factors 1A, MD&A 7, and so on; 10-Q keys carry the Part, e.g. `II-1A`), cleaned, chunked to fit the 512-token limit of `bge-small-en-v1.5`, and embedded with a context line naming the company, form, date and section. 10 filings → 1,784 chunks, stored as Parquet in S3.
- **Retrieval:** DuckDB BM25 full-text search and cosine similarity, fused with reciprocal rank fusion.
- **Tools:** `search_filings` and `get_price_stats` (return, volatility, drawdown over a period, from the dashboard snapshot).
- **Agent loop:** qwen3:8b through Ollama, behind a small provider-neutral interface. Tool errors go back to the model as text so it can correct itself. A code guardrail removes any citation tag that was not actually retrieved.

Evaluation (full tables and method in [`ai/evals/RESULTS.md`](ai/evals/RESULTS.md)):

| Eval | Result |
|---|---|
| Retrieval, hard questions without company names (hit@1 / hit@5 / MRR) | vector 0.64 / 0.91 / 0.77 → hybrid **0.82 / 1.00 / 0.89** |
| Agent, 30 tuning questions: right source retrieved / sentences cited / no invented citations | 0.37 / 0.28 / 0.47 → **1.00 / 0.73 / 1.00** after three measured fixes |
| Agent, 8 held-out questions written after tuning (run once) | right tools 0.88, all tickers 0.75, sentences cited 0.52; rubric: 3 pass, 3 partial, 2 fail |

The held-out set is the honest number: it found failures the tuning set did not (comparing "all five" after fetching three; unstated assumptions such as AWS → Amazon). Answers take about 45–55 s on a laptop.

## Repository layout

```
infra/terraform/       AWS + Snowflake infrastructure (state in S3)
streaming/             docker-compose for Redpanda and the streaming services
producer/              Finnhub websocket → Kafka producer (backoff, validation, DLQ)
consumer/              Kafka → S3 bronze writer; Kafka → DynamoDB latest-price writer
backfill/              Tiingo daily-bar backfill and incremental fetch
edgar/                 SEC EDGAR extractor
spark/                 Bronze→silver, silver→1m bars, parity check
sql/                   Snowflake COPY INTO runner
transform/             dbt project (staging, snapshots, seeds, marts, tests)
orchestration/dags/    Airflow DAGs and shared alerting/retry helpers
dashboard/             Streamlit app, shared queries, snapshot exporter
ai/ingest/             EDGAR fetch, Item splitter, chunking, embeddings
ai/agent/              search and price tools, agent loop, citation guardrail
ai/evals/              labelled questions, retrieval/agent/held-out evals, RESULTS.md
tests/                 pytest (Spark jobs, consumer, producer, AI)
.github/workflows/     ci, cd, pr-cleanup
```

## Run it yourself

Prerequisites: an AWS account, a Snowflake account, free API keys for Finnhub and Tiingo, Docker, Terraform, Python 3.13, and Java 17.

```bash
git clone https://github.com/rohithjavvadi/market-data-platform.git && cd market-data-platform
cp infra/terraform/terraform.tfvars.example infra/terraform/terraform.tfvars    # fill in values
cp infra/terraform/backend.hcl.example infra/terraform/backend.hcl              # state bucket
terraform -chdir=infra/terraform init -backend-config=backend.hcl && terraform -chdir=infra/terraform apply
cp .env.example .env                                                            # MARKET_API_KEY, SEC_USER_AGENT, TIINGO_API_KEY
docker compose -f streaming/docker-compose.yml -f streaming/docker-compose.apps.yml up -d
python backfill/tiingo_daily.py --years 5 && python edgar/edgar_extract.py
source orchestration/airflow.env && airflow standalone                          # unpause mdp_pipeline and mdp_daily_refresh
cd dashboard && streamlit run app.py
```

Snowflake key pairs, the dbt profile and the Streamlit secrets follow the `.example` files in each folder.

## Design decisions

- **Redpanda instead of Apache Kafka** for local development: it uses the same Kafka API in a single container. Messages are keyed by symbol, so each symbol's trades stay ordered within a partition.
- **The bronze writer commits Kafka offsets only after the S3 write succeeds** (at-least-once). Duplicates are removed downstream on `(partition, offset)`.
- **Raw tables are `VARIANT` plus load metadata** for all three sources, so schema changes upstream don't break loading. Typing happens in dbt staging.
- **Lake and warehouse are built independently and must match exactly.** This catches drift in either path.
- **DynamoDB as the serving layer for "latest price".** The writer keeps only the newest trade per symbol in memory and flushes every 5 seconds. Each flush is a conditional write (`trade_ts_ms < :t`), so replays and late messages can never overwrite fresher data.
- **The scheduler builds PROD.** dbt dev is a sandbox; CI builds per-PR schemas; CD and Airflow build PROD.
- **The producer checks for data, not just a connection.** A websocket can pass pings while delivering nothing, so a watchdog reconnects after a period with no trades (see the incident above).
- **Hybrid retrieval and a minimal tool schema for the agent.** Keyword search recovers exact names (LinkedIn, "third-party seller services") that embeddings miss. Removing optional `form`/`item` filters from the tool the model sees fixed the largest agent failure: it had been copying "10-K 1A" from the prompt examples into every search.
- **The dashboard falls back to a committed Parquet snapshot** when the warehouse is unreachable, so the public link keeps working after the Snowflake trial ends.

## Known limitations

- The streaming services, Airflow and Spark run on one laptop. Moving to cloud hosting (MSK or Redpanda Cloud, MWAA or Astronomer, EMR Serverless) would mostly be an infrastructure change.
- The Tiingo incremental fetch uses a 7-day window. A split or dividend older than that needs a full re-backfill to refresh adjusted history.
- The EDGAR extract is point-in-time; history is captured from the first snapshot onward.
- The Snowflake trial ended on 2026-12-01. The warehouse layer is frozen: the dashboard shows data up to the last snapshot (daily bars through mid-November, intraday bars from the 2026-11-19 session), and the CI `dbt` and CD jobs need a Snowflake account to run again.
- The agent runs locally (Ollama); the hosted dashboard does not include it. Eval sets are small (14 + 11 + 5 tuning, 8 held-out), so the numbers are directional.
