# Validation cohort

`validation-cohort.csv` is the n = 14 reference cohort of the paper's §7.4: retention-type
metrics from public sources (SEC filings, earnings reports, CIRP, Antenna, industry reports),
paired with the platforms' current V3.1 B-scores. Not all fourteen are measured annual retention
rates; the list below says which.

On the paper's §7.4 cohort (n = 14) the current release gives Spearman rho = 0.79 (two-sided
p ≈ 0.001); the paper printed rho ≈ 0.77. This is a preliminary, concurrent association — not a
prediction, not causal, and not evidence for the formula. Corrected 30 November 2026 to carry what
Corrigendum 1 (items 10–16, 2026-09-13) and the live validation page already state:

- four of the fourteen values are not measured annual retention rates: three are
  characterisations (EDA duopoly, Visa, SWIFT) and one is an AI-framework share (NVIDIA);
  one more (Amazon) is Prime's renewal rate set against the Amazon ecosystem row;
- without those four values: n = 10, rho = 0.74 (p = 0.015); without the Amazon row as well
  (measured rates of scored objects only): n = 9, rho = 0.74 (p = 0.024);
- on the same cohort the escape half of the model alone gives rho = 0.87 and portability alone
  gives rho = 0.87, so the cohort cannot distinguish the full formula from simpler forms; no
  incremental or predictive validity has been demonstrated;
- a monotone retention floor does not hold: in 16 of 88 comparable pairs the higher-B platform
  has the lower retention.

Inter-rater reliability (ICC) has not been measured; all scores come from a single evaluator.
Live version: https://blackholeindex.com/validation

Note: an earlier file in this directory was a synthetic placeholder generated from model
scores for layout testing and was never a real external dataset. It was replaced by this
cohort on 2026-07-20.
