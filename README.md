# Twemoji Unicode Emoji Metadata & Categorization Dataset

> Structured Unicode emoji taxonomy, Twemoji identifiers, categories, and group attributes — ZSTD Parquet.

[![Rows](https://img.shields.io/badge/rows-1,791-blue)](#dataset-files)
[![Format](https://img.shields.io/badge/format-Parquet%20%2B%20CSV-brightgreen)](#quick-start)
[![Updated](https://img.shields.io/badge/updated-2026-12-17-orange)](#dataset-files)

## Highlights

- **Ready-to-use ZSTD Parquet** (`1,791` total rows, `0.1 MB` compressed) — compact, columnar, instant analytics.
- **Instant GitHub preview**: inspect the first 1,000 rows directly in your browser at [`data/sample_1k.csv`](data/sample_1k.csv).
- **Schema & metadata**: full column definitions and row stats in [`data/schema.json`](data/schema.json).

## Dataset Files

Full Parquet files are attached to GitHub Release [`v2026.12`](https://github.com/everyinfra/twitter-twemoji-usage-dataset/releases/tag/v2026.12):

| Dataset File (ZSTD Parquet) | Rows | Size | Direct Download |
| --- | --- | --- | --- |
| `emoji_map_1791.parquet` | 1,791 | 0.06 MB | [Download Parquet](https://github.com/everyinfra/twitter-twemoji-usage-dataset/releases/do |

## Dataset Tables & Compression Summary

| Parquet File | Rows | Size | Key Columns |
| --- | --- | --- | --- |
| `emoji_map_1791.parquet` | 1,791 | 0.06 MB | column00, category, title, shorts, unicode_alternates |

## Quick Start

### DuckDB (query remote Parquet directly, zero manual download)

```python
import duckdb

url = "https://github.com/everyinfra/twitter-twemoji-usage-dataset/releases/download/v2026.12/emoji_map_1791.parquet"
df = duckdb.sql(f"SELECT * FROM read_parquet('{url}') LIMIT 20").df()
print(df.head())
```

### Pandas / Polars (local sample or downloaded Parquet)

```python
import pandas as pd

# Preview sample included directly in this repo
sample = pd.read_csv("data/sample_1k.csv")

# Or load the full Parquet release file
# full = pd.read_parquet("emoji_map_1791.parquet")
```

## Schema Preview (`emoji_map_1791.parquet`)

| Column | Parquet Type |
| --- | --- |
| `column00` | `VARCHAR` |
| `category` | `VARCHAR` |
| `title` | `VARCHAR` |
| `shorts` | `VARCHAR` |
| `unicode_alternates` | `VARCHAR` |
| `keywords` | `VARCHAR` |
| `ucode_short` | `VARCHAR` |
| `ucode` | `VARCHAR` |
| `aliases` | `VARCHAR` |
| `alt_title` | `VARCHAR` |
| `aliases_ascii` | `VARCHAR` |

## Reproducible Collection & Live Refresh

Historical files are provided as static ZSTD Parquet releases. For teams extending this schema with ongoing live collection, see `scripts/fetch_latest.py` (uses [EveryInfra](https://everyinfra.com/?ref=g3-gh-twemoji-c&utm_source=github&utm_medium=dataset&utm_campaign=twitter-twemoji-usage-dataset) for structured `twitter` endpoints; independent benchmarks at [BestDataAPI](https://bestdataapi.com/)).


---

_Data provenance: cleaned, standardized to Parquet, sliced, and derived from public open datasets (including public Kaggle dataset mexwell/twemoji-dataset and original public platform records) and enriched with reproducible refresh tooling._
