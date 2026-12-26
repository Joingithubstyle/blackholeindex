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

## Correction — 2026-12-26

**The association of B with customer retention is withdrawn.** Eleven of the fourteen values of `validation/validation-cohort.csv`
are not confirmed as yearly retention rates. `validation/` says for each how it was checked. No score, formula, constant
or release changes.

**Corrigendum 2 of the paper** also corrects sentences of the paper that its own appendix or formula contradicts, among them the
second of its five findings, which is withdrawn. Appendix B stands: all 100 values reproduce from the formula.

## Portability, and amendment 1 to the steering test — 2026-12-26

The entry of the public record of the same day (https://blackholeindex.com/research-snapshots.txt), in full:

Portability is the export of data and state (paper, Appendix A). Some texts of this project counted other things under it,
among them rules on steering and interoperability. /methodology now says what counts. Dated notes stand beside the documents
concerned; the documents are not changed.

The score changed seven times in the releases of 2026. None of the recorded reasons names the export of data or state. The
seven changes are read again in the next quarterly release and may change. After that a new change needs evidence about an
export.

Amendment 1 to the test of the steering prediction is published beside the test at /steering-test. It says whose data counts,
how a step is counted, what shows a change and how each outcome is named. It replaces the end of the window: nine months
after the core of the requirement comes into force, not the third release of this project. A second reading of the scores
does not move the starting point of the test. The verdict follows from the test and the amendment.

The entry of 8 September 2026 11:34 UTC says that the outcome will distinguish the index from a simple sum. It will not: the
observed change is computed with the index itself. That part of the test is withdrawn.

On the test: no outcome data existed and no result had been observed when this amendment was made. "Outcome" means the effect
of a steering requirement in the United Kingdom. The page of the case at the CMA was read on 2026-12-26 21:17 UTC; it
announces no decision on steering. https://www.gov.uk/cma-cases/apples-mobile-platform

No score, formula or sent document changes today.

Copies of the two files in this repository, byte for byte as served by the site:

- `steering-test/steering-test-amendment-1.md`, sha256 `3d1e28610057c65f52a14e9bd42187979a01b5fa8b6f3562dfb6a90f03cbec0c`
- `steering-test/steering-test-2026-09-08.md`, sha256 `d38ca73b884acc3e78004cd384e6675f0ab82d057a6b725afa999ca1075195fb` (the test, frozen 8 September 2026)

`methodology/METHODOLOGY.md` carries the paragraph of https://blackholeindex.com/methodology on what Portability means.

# Changelog

## Q4 2026 (Current)
- Released 2026-09-15; 184 platforms across 18 sectors; no parameter value changed from Q3 2026

## Q3 2026
- Released 2026-07-05; 184 platforms across 18 sectors; 37 indicator changes on 34 platforms
- Ecosystem parent-group data added (12 groups, 37 platforms)
- Validation status corrected: preliminary Spearman ρ = 0.79 vs annual retention (n = 14); inter-rater ICC pending (the correlation was withdrawn on 2026-12-26, see above)
- Placeholder validation cohort replaced with the published n = 14 retention cohort (see validation/)

## Q2 2026
- Released 2026-06-04; universe expanded to 184 platforms across 18 sectors (84 added, 6 new sectors); 10 indicator changes on 8 platforms (this entry was missing, and the expansion stood under Q3 2026)

## V3.1 — in use by 25 March 2026
- Org-depth multiplier introduced
- Momentum normalised
- ε-floor formalised at 0.1
- Universe of 100 platforms across 12 sectors (corrected 2026-11-30: this line said 112; the paper's cross-section and the sealed Q1-2026 vintage both hold 100 rows)
- Working paper submitted to SSRN (Abstract ID: 6555158)
- UK CMA submission acknowledged (April 2026)

## V3.0 — March 2026
- Eleven-parameter rubric adopted
- Capture / Escape / Extended split formalised
- CES aggregation with Milgrom-Roberts complementarity correction
