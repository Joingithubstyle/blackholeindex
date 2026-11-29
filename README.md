# Black Hole Index™

[![SSRN](https://img.shields.io/badge/SSRN-6555158-142850)](https://papers.ssrn.com/sol3/papers.cfm?abstract_id=6555158)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--9542--7022-A6CE39)](https://orcid.org/0009-0003-9542-7022)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Website](https://img.shields.io/badge/Web-blackholeindex.com-142850)](https://blackholeindex.com)

**An open instrument for measuring structural lock-in across digital platforms.**

B = Capture / Escape. B > 1 indicates that computed Capture exceeds computed Escape under the specified model. Whether this corresponds to observable switching costs or a behavioural threshold has not been established.

---

## What is BHI?

The Black Hole Index is a single dimensionless quantity intended to measure the structural lock-in of a digital platform — the degree to which a user, organisation, or counterparty cannot leave a system without proportional cost. It is a proposed instrument: every published score comes from a single evaluator, and no independent reliability or predictive validation has been completed (see [Status of the evidence](#status-of-the-evidence)).

The instrument scores each platform on **eleven independently-anchored parameters** across three dimensions:

| Dimension | Parameters | Measures |
|-----------|-----------|----------|
| **Capture** (6) | Data, Memory, Action, Process, Network, Closeness | What holds users in |
| **Escape** (3) | Portability, Substitutability, Human Fallback | What enables exit |
| **Extended** (2) | Org Depth, Momentum | Structural amplifiers |

Scores are aggregated via a CES (Constant Elasticity of Substitution) function with a Milgrom-Roberts complementarity correction into a single ratio: **B = Capture / Escape**.

## Current Release: Q4 2026

- **Released:** 2026-09-15 (the site states it at https://blackholeindex.com/api/release and in its [changelog](https://blackholeindex.com/changelog))
- **Universe:** 184 platforms across 18 sectors; 2,024 parameter values
- **Version:** V3.1 (formula and constants unchanged since the March 2026 paper)
- **Scores:** identical to Q3 2026 — no parameter value changed between the two releases (184 of 184 rows unchanged). The Q3-2026 export in `data/` therefore reproduces the Q4-2026 values.

## Status of the evidence

Figures below are those of the Q4-2026 release; the live values are computed on the [validation page](https://blackholeindex.com/validation).

- **Retention association (concurrent, not predictive).** On the paper's n = 14 cohort, Spearman ρ = 0.79 (two-sided p ≈ 0.001). Four of the fourteen values are not measured annual retention rates (three are characterisations, one is a framework share), and a fifth is the renewal rate of an object the index does not score (Amazon Prime, set against the Amazon ecosystem row). Without the four: n = 10, ρ = 0.74 (p = 0.015); without the fifth as well: n = 9, ρ = 0.74 (p = 0.024). The association is concurrent, author-selected, and does not distinguish the full formula from its escape half alone (ρ = 0.87) or from portability alone (ρ = 0.87). No incremental or predictive validity has been demonstrated. Details: [blackholeindex.com/validation](https://blackholeindex.com/validation), Corrigendum 1 items 10–16.
- **Inter-rater reliability: not measured.** All scores come from a single evaluator. An independent multi-rater study is pre-registered — cohort of 22 systems drawn by lot and frozen on 2026-08-22, statistical plan frozen on 2026-09-06 (digests in the public research record) — and recruitment of raters is deferred by decision. No independent human ratings exist.
- **Evidence behind standing scores.** Per-parameter citations and rationales are not published for the 184-platform release. Six evidence-first determinations of standing scores (Slack, Ethereum, BYD, Johnson & Johnson, Cursor, Coinbase) all returned INDETERMINATE, because the record does not state which product, comparator, user or dates a score refers to ([Methodology §07](https://blackholeindex.com/methodology)).
- **Corrections.** Statements in the March 2026 paper that later measurement contradicted are listed with corrected wording in [Corrigendum 1](https://blackholeindex.com/paper-corrigendum-1.md) (2026-09-13). The paper itself is not re-issued.

## Zone Classification

| Zone (label) | B Range |
|------|---------|
| Useful Tool | B < 0.4 |
| Growing Gravity | 0.4 ≤ B < 0.7 |
| Transition Zone | 0.7 ≤ B < 1.3 |
| Event Horizon | 1.3 ≤ B < 2.5 |
| Black Hole | B ≥ 2.5 |

The thresholds are heuristic cut-points and the names are labels. Only B = 1 is definitional (computed Capture equals computed Escape); none of the four boundaries has a published derivation, and about 9 % of platforms change band under ±1 scoring noise. The one-line behavioural descriptions this table used to carry ("leaving is expensive and gets more expensive over time", "leaving requires organizational restructuring", …) were withdrawn as empirical statements by Corrigendum 1, item 3 (2026-09-13); the frozen specification v1.0 still prints them in `zones[].interpretation`, and its [semantic addendum](https://blackholeindex.com/bhi-spec-semantic-addendum-1.json) marks each of them WITHDRAWN.

## Repository Structure

```
blackholeindex/
├── paper/                  # Full working paper (35 pages, 46 references)
├── data/                   # Platform scores and sector definitions
├── model/                  # V3.1 aggregation function (TypeScript)
├── validation/             # The n = 14 retention cohort of paper §7.4
├── methodology/            # Parameter rubrics and aggregation specification
├── CITATION.cff            # Machine-readable citation
├── CHANGELOG.md            # Version history
└── LICENSE                 # CC-BY 4.0
```

## Interactive Tools

All tools are available at [blackholeindex.com](https://blackholeindex.com):

- **[Calculator](https://blackholeindex.com/observatory)** — Score any platform against the 11-parameter rubric
- **[Rankings](https://blackholeindex.com/rankings)** — All 184 platforms ranked by sector
- **[Compare](https://blackholeindex.com/compare)** — Overlay up to 4 platforms on the same radar
- **[Methodology](https://blackholeindex.com/methodology)** — Full specification with KaTeX equations
- **[Validation](https://blackholeindex.com/validation)** — A preliminary, concurrent association with documented retention, with the cohort's defects stated
- **[Paper](https://blackholeindex.com/paper)** — Paginated reader with fullscreen mode

## Citation

```bibtex
@techreport{savich2026bhi,
  author       = {Savich, Ivan},
  title        = {The Black Hole Index: A Structural Lock-In
                  Measurement Framework for Digital Platforms},
  institution  = {Black Hole Index Project},
  year         = {2026},
  month        = mar,
  type         = {Working Paper},
  doi          = {10.2139/ssrn.6555158},
  url          = {https://doi.org/10.2139/ssrn.6555158},
  note         = {SSRN Abstract ID 6555158. Corrigendum 1 (2026-09-13): https://blackholeindex.com/paper-corrigendum-1.md}
}
```

Title, author and DOI as registered with Crossref for `10.2139/ssrn.6555158`; the paper is dated March 2026. Until 2026-11-30 this block gave a different title ("Structural Lock-In as a Single Dimensionless Quantity: The Black Hole Index"), the month January and the model version as a report number; none of those is the paper's.

## Regulatory Engagement

- **UK CMA** — Digital Markets Unit acknowledged BHI-based submission on Apple/Google mobile platform investigation (April 2026)
- **SSRN** — Paper posted (Abstract ID: 6555158; DOI [10.2139/ssrn.6555158](https://doi.org/10.2139/ssrn.6555158)). A preprint: it has not been peer-reviewed.

## Author

**Ivan Savich** — Independent researcher
- ORCID: [0009-0003-9542-7022](https://orcid.org/0009-0003-9542-7022)
- Email: ivan.savich@blackholeindex.com
- Web: [blackholeindex.com](https://blackholeindex.com)

## License

This work is licensed under [CC-BY 4.0](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt this material for any purpose, including commercial, as long as you give appropriate credit.
