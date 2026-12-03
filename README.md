# Why 692K Scraped Rows Represent Only 491K Identified Jobs

### A tested dbt + DuckDB pipeline that separates jobs from scrape rows

[![dbt build](https://github.com/sneha-ae/dbt-duckdb-pipeline/actions/workflows/dbt_build.yml/badge.svg)](https://github.com/sneha-ae/dbt-duckdb-pipeline/actions/workflows/dbt_build.yml)


![Pipeline overview](img/overview.svg)

I wanted to learn what makes a data pipeline reliable, so I started with a basic question: what does one row in this dataset actually mean?

The dataset contains **691,950 rows**, but the same job can appear multiple times, often across different scrape days. Of the total rows, **685,695** have a **job_id**, representing just **491,140 distinct identified jobs**.

Counting rows instead of distinct identified jobs would overstate the job count by approximately **40%**.

To fix this, I added a table with one row per job. I also added checks so the numbers can be verified: enforced contracts, unit tests, a reconciliation test, and CI on GitHub Actions. One unit test caught a real bug (see below).

---

## 🔎 Key finding


| Metric | Value |
|---|---|
| Rows in staging | 691,950 |
| Rows with a `job_id` | 685,695 |
| Distinct jobs | 491,140 |
| Re-scraped rows (job already seen) | 194,555 (~28%) |
| Average scrapes per job | 1.4 |
| Longest span a job was seen (first to last sighting, inclusive) | 289 days |
| Days with scrape data | 362 (2025-07-01 to 2026-06-30) |

6,255 rows have no `job_id`, so they are excluded from the lifecycle mart. Every number above was checked against the built database.

---

## 🛠️ What I built

| What I built | How I did it | Where to look |
|---|---|---|
| Layered models | A `stg_` view and `fct_` tables | [models](analytics/models) |
| Enforced contracts | Column names and types fixed on all 4 marts | [marts yml](analytics/models/marts/_marts__models.yml) |
| Unit tests | 3 tests on `fct_monthly_summary` | [unit tests](analytics/models/marts/_marts__unit_tests.yml) |
| Reconciliation test | Summary total must equal the staging row count | [test](analytics/tests/assert_summary_matches_staging.sql) |
| New mart | One row per job, with first and last seen dates | [lifecycle mart](analytics/models/marts/fct_job_posting_lifecycle.sql) |
| CI | Builds and tests on pull requests, pushes to `main` and weekly | [workflow](.github/workflows/dbt_build.yml) |

---

## 🧭 Lineage

![Lineage graph](img/lineage.png)

The raw parquet source feeds one staging view. Four mart tables are built from it, and the three unit tests cover `fct_monthly_summary`.

---

## ✅ Quality checks

Every build runs 9 tests: 3 unit tests, 1 reconciliation test, and 5 not-null / unique checks. Contracts add another guard: if a column name or type changes, the build fails.

![dbt tests](img/tests.png)

### 🐛 A bug the unit tests caught

A unit test for a month with no remote postings failed. The course's starting model used an inner `JOIN`, which silently dropped any month without remote postings. I fixed it with a `LEFT JOIN` and `COALESCE`. This did not change any number in the findings above; it only appeared in an edge case I tested on purpose.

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

## 🧠 Design Decisions

- **Views for staging, tables for marts.** Staging only cleans and renames, so a view is enough. Marts are what people query, so they are tables.
- **Contracts and unit tests.** Contracts protect the shape of each table. Unit tests protect the logic, which is how I found the dropped-months bug.
- **No source freshness check.** The dataset is a fixed archive, so a freshness check would warn forever. 
- **Weekly CI run.** Since the dataset is static, the scheduled run checks that the pipeline continues to build successfully with the current dependencies.
- **Left out on purpose.** A dashboard and a salary or skills analysis. I chose to finish one project properly rather than start several.

---

### 📌 Assumptions and Limitations

- A repeated `job_id` is treated as the same job. This is how the lifecycle table gets one row per job.
- Job-level numbers cover only the 685,695 rows that have a `job_id`. The 6,255 rows without one could be new jobs or repeats, so 491,140 is the count of distinct *identified* jobs.
- Of the 194,555 repeated rows, 172,593 (89%) share the same `job_id` but appear on a different scrape day. The remaining 21,962 (11%) are additional rows for jobs already seen on that same day. I did not investigate the reasons for these same-day repeats.
- The 289-day figure is the gap between a job's first and last sighting. It shows when the scraper saw a job, not how long the job was actually online.
- If a company reposts a job under a new `job_id`, it counts as a new job here, so the real share of repeats may be higher than 28%.
- I did not check whether a job's details (such as salary or title) change between scrapes.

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
| **Provided by the course** | The starting pipeline: the raw parquet source, a job postings model, three summary models (jobs per month, top locations, monthly summary) and a GitHub Actions workflow |
| **My additions** | The staging/marts structure, enforced contracts, unit tests, a reconciliation test, the `fct_job_posting_lifecycle` mart, the re-scrape analysis, CI on pull requests and this write-up |

---

## 👋 Contact

[LinkedIn](https://www.linkedin.com/in/sneha-kasera) · [GitHub](https://github.com/sneha-ae)