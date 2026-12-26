# BHI Methodology — V3.1

## Formula

```
B = Capture / [ε + EscapeCore × feedback]

Capture = c × (1 + 0.5n) × CaptureCore × (1 + 0.5o) × (1 + 0.3t)

CaptureBase = ((√d + √m + √a + √p) / 4)²

CaptureCore = CaptureBase × SynergyBoost

SynergyBoost = 1 + 0.3 × (σ_K + σ_O) / 2
  σ_K = √(d × m)     knowledge synergy
  σ_O = √(a × p)     operational synergy

EscapeCore = ((√x + √s + √h) / 3)²

feedback = max(0.3, 1 − 0.35 × CaptureBase)   (the 0.3 floor never binds: CaptureBase ≤ 1, so feedback ≥ 0.65)

ε = 0.1 (floor)

All parameters are divided by 10 before aggregation.
Canonical statement of the constants: https://blackholeindex.com/bhi-spec.json
```

## Parameters

All parameters are scored 0–10 against the five-anchor rubrics (0, 3, 5, 7, 10) of the paper's
Appendix A; intermediate scores are interpolated between anchors. The column below prints Appendix A's
anchor at 10 **verbatim** (source: `paper/bhi-structural-lock-in.md`, Appendix A; production copy
sha256 `406451d9e876bbdd…`). The full ladders are at https://blackholeindex.com/parameters.

### Capture (6 parameters)
| # | Parameter | Key | Anchor at 10 (Appendix A) |
|---|-----------|-----|-------------|
| 1 | Data Depth | d | Org exhaust — Entire organizational digital footprint: all apps, all users, all workflows, metadata, inferred relationships. |
| 2 | Memory | m | Model — Complete learned user model: personality, decision patterns, relationship dynamics. Years of context. |
| 3 | Action | a | Autonomous — Full autonomous agent: decomposes goals, executes across systems, handles errors, works unsupervised. |
| 4 | Process Centrality | p | Critical path — Business processes cannot complete without this system. Downtime equals revenue loss. |
| 5 | Network Effects | n | Standard — De facto industry standard. Leaving means leaving shared language, formats, protocols. |
| 6 | Closeness | c | Always-on — Ambient continuous presence. OS-level integration. Interaction without conscious decision. |

### Escape (3 parameters)
| # | Parameter | Key | Anchor at 10 (Appendix A) |
|---|-----------|-----|-------------|
| 7 | Portability | x | Full state — Complete portable state: raw data, derived data, settings, trained models. Plug-and-play migration. |
| 8 | Substitutability | s | Commodity — Fully commoditized layer. Dozens of equivalent options. Switching is trivial. |
| 9 | Human Fallback | h | Optional — System is a nice-to-have. Full productivity maintained without it. |

### Extended (2 parameters)
| # | Parameter | Key | Anchor at 10 (Appendix A) |
|---|-----------|-----|-------------|
| 10 | Org Depth | o | Rebuilt — Organization has restructured operations around this system. Roles, processes, KPIs redefined. |
| 11 | Momentum | t | Explosive — Revolutionary capability growth. Paradigm-shifting features every quarter. |

**Corrected 30 November 2026.** Until this date the three tables above carried one-line summaries
written for this file rather than the rubric's anchors, and six of them described a different quantity
from the one Appendix A scores: Data Depth as the absence of an export (which is what Portability
measures), Process as procedures "written around the platform's primitives" (Appendix A: business
processes cannot complete without the system), Network as "no portable identity layer" (Appendix A: a de
facto industry standard), Closeness as "daily … use" (the level Appendix A calls 5, not 10), Org Depth
with a count of "> 10 functions" that does not appear in the rubric, and Momentum as "lock-in increasing
year-over-year; ∂B/∂t positive" — which would make an input of B a function of B. The quarterly vintages
record that scores are assigned against Appendix A (rubric version 1.0), so no score, formula or constant
changes; only this file's description of the rubric is corrected.

**Portability means one thing: whether data and state can be exported.** Added 26 December 2026. A link, an
offer, a payment route or a relationship with customers is neither. Some texts of this project counted other
things under it: the documents sent to the UK Competition and Markets Authority in April and July 2026, the
filing in Japan of August 2026, and the reasons recorded for all seven changes of this score in 2026. The
seven changes are read again in the next quarterly release and may change. After that a new change needs
evidence about an export, and the record will name whose data is meant, who receives it and what became
possible. Whether a developer's code counts as state, as in the row of Solana, is not yet decided. No score
changes today.

**Momentum, operationally.** `t` is an independent input scored on Appendix A's ladder: capability
improvement measured against competitors at the middle rungs (3 trailing, 5 market pace, 7 faster than
competitors), with absolute end rungs (0: no meaningful improvement in 12+ months; 10: paradigm-shifting
features every quarter). It is not computed from B or from any change in B: in `model/model.ts` it enters
only as the multiplier `(1 + 0.3·t)` on Capture, and the dynamic model `simDyn` does not read it. The
published record holds no dated capability observations or competitor sets for any platform, so no
standing Momentum score can yet be traced to evidence (see the BYD determination in the public research
record, https://blackholeindex.com/research-snapshots.txt).

## Zone Thresholds

| Zone (label) | B Range |
|------|---------|
| Useful Tool | B < 0.4 |
| Growing Gravity | 0.4 ≤ B < 0.7 |
| Transition Zone | 0.7 ≤ B < 1.3 |
| Event Horizon | 1.3 ≤ B < 2.5 |
| Black Hole | B ≥ 2.5 |

**Corrected 30 November 2026.** Until this date this table had a third column of one-line
descriptions ("System is genuinely optional; users can leave with minimal cost", "Leaving is expensive
and gets more expensive over time", "Structural lock-in; leaving requires organisational
restructuring", and two more). Those descriptions were withdrawn as empirical statements on
13 September 2026 by Corrigendum 1 to the paper, item 3
(https://blackholeindex.com/paper-corrigendum-1.md): tested against the release they are contradicted by
the rows' own scores, and the four numeric boundaries have no published derivation. The thresholds
remain as heuristic cut-points and the names as labels. The canonical specification v1.0
(https://blackholeindex.com/bhi-spec.json, frozen 2026-09-08) still prints the descriptions in
`zones[].interpretation`; it is a frozen record and is not edited. Its semantic addendum
(https://blackholeindex.com/bhi-spec-semantic-addendum-1.json) marks each of those fields WITHDRAWN and
gives the current reading; a program must read it before using them. B > 1 indicates that computed Capture exceeds computed
Escape under the specified model; whether this corresponds to observable switching costs or a
behavioural threshold has not been established.

**Corrected 7 September 2026.** This table previously read 0.5 / 1.0 / 1.5 / 2.5. Those boundaries
were never the ones the model used: `model/model.ts` in this repository has always applied
0.4 / 0.7 / 1.3 / 2.5, and so does the research paper published in March 2026, a month before this
file. The replication package therefore shipped a specification that contradicted its own code from
the day it was published, and stood that way for four months. The values above now match the code,
the paper and the production site.

**Status of these boundaries.** Only B = 1 has a derivation — it is the point where capture equals
escape. The others are interpretive and have no empirical derivation: they have not been shown to
correspond to any observed behavioural transition, and roughly 9% of platforms cross a zone
boundary under ±1 scoring noise (see the robustness note). Treat the zone label as a presentational
band, not as a measured category.
