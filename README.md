# Tech Job Postings with Parsed Salaries — Free Sample (500 rows)

A free 500-row sample of a live job-postings dataset collected directly from **public ATS endpoints** (Greenhouse, Lever, Ashby, Workable, SmartRecruiters).

The full dataset (2026-08 run) contains **394,300 active postings from 6,500+ company boards**, with salary text parsed into structured fields and a normalized skills taxonomy, refreshed monthly.

➡️ **Full dataset & slices:** https://data.zalize.com/datasets/tech-job-postings-salary-dataset

## Files

| File | Description |
|---|---|
| `data/jobs_sample_500.csv` | 500 deduplicated live job postings (stratified random sample) |

## Data Dictionary (23 columns)

| # | Field | Type | Description |
|---|---|---|---|
| 1 | `company_name` | string | Company display name |
| 2 | `company_domain` | string\|null | Company website domain (e.g. `stripe.com`), derived from job/company URLs and corporate emails in the posting |
| 3 | `company_industry` | string\|null | Industry label from the ATS company profile (currently SmartRecruiters only) |
| 4 | `ats` | string | Source ATS: `greenhouse` / `lever` / `ashby` / `workable` / `smartrecruiters` |
| 5 | `ats_token` | string | Company board slug on the ATS (e.g. `openai`) |
| 6 | `job_id` | string | Job ID within the ATS (unique together with `ats`) |
| 7 | `title` | string | Job title |
| 8 | `department` | string\|null | Department / team |
| 9 | `location_raw` | string\|null | Raw location string; multiple locations joined by `;` |
| 10 | `country` | string\|null | Parsed country (English standard name) |
| 11 | `city` | string\|null | Parsed city |
| 12 | `is_remote` | bool | Remote flag (from location string or structured ATS field) |
| 13 | `employment_type` | string\|null | `full_time` / `part_time` / `contract` / `internship` / `temporary` / `other` |
| 14 | `salary_min` | float\|null | Salary lower bound (use with currency & period) |
| 15 | `salary_max` | float\|null | Salary upper bound (≥ `salary_min`) |
| 16 | `salary_currency` | string\|null | ISO 4217 currency code (`USD`, `EUR`, `GBP`, …) |
| 17 | `salary_period` | string\|null | `year` / `month` / `week` / `day` / `hour` |
| 18 | `salary_from_text` | bool | `false` = from structured ATS fields; `true` = regex-parsed from posting text |
| 19 | `skills` | list\<string\> | Normalized skill tags (~110-tag taxonomy, e.g. `python`, `kubernetes`); `\|`-joined in CSV |
| 20 | `posted_at` | string\|null | Posting date (ISO 8601) |
| 21 | `scraped_at` | string | Collection timestamp (ISO 8601 UTC) |
| 22 | `url` | string | Original public job URL (provenance, per row) |
| 23 | `description_text` | string\|null | Full job-ad text (HTML stripped) |

## Use cases

- Salary benchmarking & pay-transparency research
- Hiring-velocity / labor-market signals
- Skills-demand analysis
- Training & evaluating salary-prediction or job-classification models

## Provenance & compliance

- Collected only from **public, login-free ATS endpoints**; adaptive rate limiting, no anti-bot circumvention.
- Company-level and job-level facts only — **no personal data** (no recruiter names/emails).
- Every row carries `url` + `scraped_at` for full provenance; DMCA takedown channel available.

## Known limitations (disclosed honestly)

- Salary coverage is strongest in US pay-transparency states and UK/EU.
- Company set skews toward tech companies using the five covered ATS platforms.

## License

This sample: [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (non-commercial evaluation).
The full dataset is available under a tiered commercial license (internal analytics / AI training) at **[data.zalize.com](https://data.zalize.com/datasets/tech-job-postings-salary-dataset)**.
