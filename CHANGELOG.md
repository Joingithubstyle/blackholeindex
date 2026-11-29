## Correction — 2026-09-07

**Zone thresholds in `methodology/METHODOLOGY.md` were wrong from first publication.** The file,
committed 2026-04-30 and never edited since, gave 0.5 / 1.0 / 1.5 / 2.5. The model in this same
repository (`model/model.ts`) has always used 0.4 / 0.7 / 1.3 / 2.5, as does the March 2026 research
paper and the production site. Anyone who took the specification rather than the code as canonical
had a different instrument. Corrected, and the empirical status of the boundaries is now stated in
the file: only B = 1 is derived; the rest are interpretive and unvalidated.

The July 2026 pass that replaced the placeholder validation figures updated `README.md` and the
data exports but did not touch the methodology document. That is why this survived.

## Documentation correction — 2026-11-30

No score, formula, constant, threshold or release changes. The canonical specification v1.0 is unchanged; the
status of its withdrawn zone descriptions is declared in a semantic addendum published the same day
(https://blackholeindex.com/bhi-spec-semantic-addendum-1.json). Corrected in this repository:

- `README.md`: the sentence "When B > 1, leaving becomes expensive. When it stays there, leaving
  becomes structurally prohibitive" is replaced by what B > 1 means under the model (computed Capture
  exceeds computed Escape) and the statement that a behavioural threshold has not been established;
  the zone table no longer carries the behavioural descriptions withdrawn by Corrigendum 1 item 3
  (2026-09-13); the current release is Q4 2026, not Q3; the validation bullet carries the n = 10 and
  n = 9 sensitivities (n = 10 leaves out four values, n = 9 a fifth), the concurrent status and the absence of
  incremental validity; the inter-rater
  study is stated as deferred, not "planned for Q4 2026"; the BibTeX gives the paper's registered title,
  month and DOI.
- `methodology/METHODOLOGY.md`: the "Anchor at 10" columns now print Appendix A's anchors verbatim
  (six of the eleven summaries described a different quantity, Momentum as ∂B/∂t among them); the zone
  table carries labels only; CaptureBase is defined.
- `validation/README.md`, `data/README.md`, `CITATION.cff`: as above.

# Changelog

## Q4 2026 (Current)
- Released 2026-09-15; 184 platforms across 18 sectors; no parameter value changed from Q3 2026

## Q3 2026
- Universe expanded to 184 platforms across 18 sectors; 34 platforms re-scored
- Ecosystem parent-group data added (12 groups, 37 platforms)
- Validation status corrected: preliminary Spearman ρ = 0.79 vs annual retention (n = 14); inter-rater ICC pending
- Placeholder validation cohort replaced with the published n = 14 retention cohort (see validation/)

## V3.1 — Q1 2026
- Org-depth multiplier introduced
- Momentum normalised
- ε-floor formalised at 0.1
- Universe of 100 platforms across 12 sectors (corrected 2026-11-30: this line said 112; the paper's cross-section and the sealed Q1-2026 vintage both hold 100 rows)
- Working paper submitted to SSRN (Abstract ID: 6555158)
- UK CMA submission acknowledged (April 2026)

## V3.0 — Q3 2025
- Eleven-parameter rubric adopted
- Capture / Escape / Extended split formalised
- CES aggregation with Milgrom-Roberts complementarity correction

## V2.x — 2024
- Eight-parameter rubric
- First public release

## V1.x — 2023
- Six-parameter pilot
- Internal use only
