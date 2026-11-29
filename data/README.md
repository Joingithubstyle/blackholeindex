# Data

- `platforms-q3-2026.csv` — the Q3-2026 release: all 184 platforms across 18 sectors with
  V3.1 parameter scores and computed B-index. The current release is Q4-2026 (published
  2026-09-15); it changed no parameter value, so this file reproduces the Q4-2026 values of the
  live rankings (https://blackholeindex.com/rankings) and the API
  (https://blackholeindex.com/api/bhi), which label them Q4-2026. Checked 2026-11-29: 184 of 184
  names, 2,024 of 2,024 parameter values and every B to four decimals agree with the API.
- `categories-q3-2026.csv` — the 18 sector definitions for Q3-2026
- `platforms-q1-2026.csv`, `categories.csv` — historical Q1-2026 snapshot (100 platforms,
  12 sectors), kept for reference

The live PostgreSQL database is the source of truth; these CSVs are exports.
