# 28% of These Job Postings Are Re-Scrapes

### A dbt + DuckDB pipeline that counts jobs, not rows

[![dbt build](https://github.com/sneha-ae/dbt-duckdb-pipeline/actions/workflows/dbt_build.yml/badge.svg)](https://github.com/sneha-ae/dbt-duckdb-pipeline/actions/workflows/dbt_build.yml)


![Pipeline overview](img/overview.svg)

I wanted to learn how to make a pipeline trustworthy, so I started by asking what one row in this dataset actually means.

The dataset has **691,950 rows**. Only **491,140** are different jobs. A scraper visits a job again and again while it stays online, and every visit becomes a row. Counting rows makes the market look about 40% bigger than it is.

So I built a pipeline that counts jobs, and added checks so it can be trusted: enforced contracts, unit tests, a reconciliation test, and CI on GitHub Actions. One unit test caught a real bug (see below).

---

## 🔎 Key finding

```text
All rows scraped    691,950  ████████████
Rows with a job_id  685,695  ████████████
Distinct jobs       491,140  █████████
Re-scrapes          194,555  ███
```

| Metric | Value |
|---|---|
| Rows in staging | 691,950 |
| Rows with a `job_id` | 685,695 |
| Distinct jobs | 491,140 |
| Re-scraped rows (job already seen) | 194,555 (~28%) |
| Average scrapes per job | 1.4 |
| Longest a posting stayed live (first to last scrape) | 289 days |
| Scrape days covered | 362 (2025-07-01 to 2026-06-30) |

6,255 rows have no `job_id`, so they are left out of the lifecycle mart. Every number above was checked against the built database.

---

## 🛠️ What I built

| What I built | How I did it | Where to look |
|---|---|---|
| Layered models | A `stg_` view and `fct_` tables | [models](analytics/models) |
| Enforced contracts | Column names and types fixed on all 4 marts | [marts yml](analytics/models/marts/_marts__models.yml) |
| Unit tests | 3 tests on `fct_monthly_summary` | [unit tests](analytics/models/marts/_marts__unit_tests.yml) |
| Reconciliation test | Summary total must equal the staging row count | [test](analytics/tests/assert_summary_matches_staging.sql) |
| Original mart | One row per job, with first and last seen | [lifecycle mart](analytics/models/marts/fct_job_posting_lifecycle.sql) |
| CI | Builds and tests on pull requests, pushes to `main` and every week | [workflow](.github/workflows/dbt_build.yml) |

---

## 🧭 Lineage

![Lineage graph](img/lineage.png)

The raw parquet source feeds one staging view. Four mart tables are built from it, and the three unit tests sit on `fct_monthly_summary`.

---

## ✅ Quality checks

9 tests pass on every build: 3 unit tests, 1 reconciliation test, and 5 not-null / unique checks. Contracts add one more guard, because a changed column name or type fails the build.

![dbt tests](img/tests.png)

### 🐛 A bug the unit tests caught

A unit test for a month with zero remote postings failed. The model used an inner `JOIN`, which silently dropped any month with no remote postings. The fix was a `LEFT JOIN` with `COALESCE`. (This did not change any number in the findings above. It showed up on an edge case I tested on purpose.)

```diff
- SELECT month, total_postings, remote_postings,
-        ROUND(100.0 * remote_postings / total_postings, 1) AS pct_remote
+ SELECT month, total_postings, COALESCE(remote_postings, 0) AS remote_postings,
+        ROUND(100.0 * COALESCE(remote_postings, 0) / total_postings, 1) AS pct_remote
  FROM totals
- JOIN remote USING (month)
+ LEFT JOIN remote USING (month)
  ORDER BY month
```

---

## 🧠 Decisions

- **Views for staging, tables for marts.** Staging only cleans and renames, so a view is enough. The marts are what people query, so I made them tables.
- **Contracts and unit tests.** Contracts protect the shape of each table. Unit tests protect the logic, which is how I found the dropped-months bug.
- **No source freshness check.** The dataset is a fixed archive, so a freshness check would warn forever. It also doesn't work with external parquet files.
- **A weekly CI run.** The data doesn't change, so the weekly run only confirms the pipeline still builds.
- **Left out on purpose.** A dashboard and a salary or skills analysis. I wanted one finished, trustworthy project rather than several half-done ones.



### 📌 Assumptions

- A repeated `job_id` is treated as the same job. This is how the lifecycle table gets one row per job.
- Job-level numbers cover the 685,695 rows that have a `job_id`.
- "Days live" is measured from the first scrape to the last scrape.

---

## 💻 Run it yourself

You need [Git](https://git-scm.com) and [uv](https://docs.astral.sh/uv/). The data download is about 85 MB.

```bash
git clone https://github.com/sneha-ae/dbt-duckdb-pipeline.git
cd dbt-duckdb-pipeline
uv sync
uv run python scripts/download_data.py
cd analytics && uv run dbt build --profiles-dir ../ci
```

It should end with **14 total, 14 success**.

![dbt build output](img/build.png)

Optional, to see the lineage graph locally (run these from the `analytics/` folder):

```bash
uv run dbt docs generate --profiles-dir ../ci
uv run dbt docs serve --profiles-dir ../ci
```

---

## 📁 Project layout

```text
.
├── .github/workflows/dbt_build.yml  # CI
├── analytics/                       # dbt project
│   ├── models/
│   │   ├── staging/                 # 1 view
│   │   └── marts/                   # 4 tables
│   └── tests/                       # reconciliation test
├── ci/profiles.yml                  # CI target
├── img/
├── scripts/download_data.py         # downloads data
├── pyproject.toml
└── uv.lock
```

---

## 📚 Data and credits

| | |
|---|---|
| **Course** | Built from Luke Barousse's [*dbt for Data Analytics & Engineering*](https://github.com/lukebarousse/dbt_Analytics_Engineering_Course) (Project 1) |
| **Data** | Job postings from [datanerd.tech](https://datanerd.tech), downloaded from the dataset release in Luke's course materials. The data is not stored in this repo: `scripts/download_data.py` fetches it into `data/raw/`, which Git ignores |
| **What's in the course** | The starting pipeline: the raw parquet source, a job postings model, three summary models (jobs per month, top locations, monthly summary) and a GitHub Actions workflow |
| **My additions** | The staging/marts structure, enforced contracts, unit tests, a reconciliation test, the `fct_job_posting_lifecycle` mart, the re-scrape analysis, CI on pull requests and this write-up |

---

## 👋 Contact

[LinkedIn](https://www.linkedin.com/in/sneha-kasera) · [GitHub](https://github.com/sneha-ae)