# Global AI Tool Adoption Across Industries Benchmark Dataset

> Cross-industry enterprise AI tool adoption rates, regions, and use-case distributions — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-145,000-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-16-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`145,000` total rows, `16.1 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/open-data-benchmarks/global-ai-tool-adoption-by-industry/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `ai_adoption_dataset.parquet` | 145,000 | 16.09 MB | [Download Parquet](https://github.com/open-data-benchmarks/global-ai-tool-adoption-by-indu |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `ai_adoption_dataset.parquet` | 145,000 | 16.09 MB | country, industry, ai_tool, adoption_rate, daily_active_users |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/open-data-benchmarks/global-ai-tool-adoption-by-industry/releases/download/v2026.12/ai_adoption_dataset.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("ai_adoption_dataset.parquet")
```

## Schema Preview (`ai_adoption_dataset.parquet`)

| Column | Parquet Type |
| --- | --- |
| `country` | `VARCHAR` |
| `industry` | `VARCHAR` |
| `ai_tool` | `VARCHAR` |
| `adoption_rate` | `VARCHAR` |
| `daily_active_users` | `VARCHAR` |
| `year` | `VARCHAR` |
| `user_feedback` | `VARCHAR` |
| `age_group` | `VARCHAR` |
| `company_size` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-aiadopt-d&utm_source=github&utm_medium=dataset&utm_campaign=global-ai-tool-adoption-by-industry) for structured `linkedin` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset tfisthis/global-ai-tool-adoption-across-industries and original public platform records) and enriched with reproducible refresh tooling._
