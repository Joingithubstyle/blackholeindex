# V3 · Prospective test — operationalisation of a prediction already on the public record

**Frozen 2026-09-08. This document does not make a prediction. It states exactly how a prediction
already filed with a regulator will be scored, so that the result cannot be reinterpreted after it
is known.**

## 0. Why this is not a new prediction, and why that matters

The prediction was made on 21 July 2026, in a response to the CMA's consultation on a proposed
Steering conduct requirement for Apple's mobile platform. The CMA published that response on
14 August 2026 under "Feedback received". **The timestamp is therefore external and not ours**,
which is the property that makes a prospective test worth running at all.

What that document lacks is not the prediction but the scoring rules: what counts as the conditions
being met, what happens if the outcome data never arrives, and what a simpler metric would have
predicted. Written after the outcome those rules are worthless. Written now, before the Steering CR
has taken effect and before any outcome data exists, they are what stops the result being read
whichever way flatters us.

**This document adds only rules. It does not change the predicted direction, the predicted
magnitudes, the conditions, the horizon or the falsification criterion.** Each of those is quoted
below from the filed document, and anything this file adds is marked as an addition.

## 1. The prediction, as filed

From §2.2 of the July response:

> a **substantively implemented** Steering CR is modelled to reduce the structural lock-in of
> Apple's App Store by approximately **12–23 per cent**, while a **procedurally frictioned**
> implementation — formally compliant links surrounded by dissuasive design, punitive fee
> structures, or narrow entitlements — is modelled to have **an effect near zero**.

From the scenario table in §4:

| Scenario | Parameter change | Predicted B | Predicted change |
|---|---|---|---|
| Substantive Steering CR (conservative) | x+1, s+1 | **4.63** | **−12.0%** |
| Substantive CR incl. transaction-flow effect | x+1, s+1, c−1 | **4.05** | **−23.0%** |
| Procedurally frictioned | none material | ≈ baseline | **≈ 0** |

**The measured object is `Apple App Store`, not the ecosystem row.** This is stated here because the
July table gives percentages against a baseline it does not restate, and the two Apple entities
carry different scores. Verified 8 September 2026 against `/api/bhi`: the App Store baseline is
**B = 5.26** and 4.63 / 5.26 = −12.0%, 4.05 / 5.26 = −23.0%. The ecosystem row is B = 4.60 and
reproduces neither. Anyone re-deriving these figures must use the App Store entity.

## 2. Baseline, frozen

`Apple App Store`, Q3-2026 release, model V3.1, read from `/api/bhi` on 2026-09-08:

| d | m | a | p | n | c | x | s | h | o | t | B | capture | escape |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 8 | 8 | 7 | 9 | 9 | 8 | 4 | 3 | 3 | 7 | 5 | **5.26** | 1.78 | 0.34 |

Recomputed here from those eleven parameters through `lib/model.ts`: B = 5.2549, and the two
scenarios give 4.6256 and 4.0475 — the filed figures to two decimal places. The prediction is
therefore arithmetically reproducible by anyone from public data, which is the only part of this
that is already beyond dispute.

## 3. ADDITION — the simple-alternative comparison, without which the test proves less

The plan's condition **I** asks whether BHI earns its complexity against a simpler metric. On the
current cross-section the full CES aggregation and a naive capture-minus-escape sum rank at
ρ = 0.9918, so on ranking they are interchangeable. This test is the first place they can be told
apart, and they can be:

| Scenario | BHI predicts | Naive sum of capture minus escape predicts |
|---|---|---|
| x+1, s+1 | **−12.0%** | −3.9% |
| x+1, s+1, c−1 | **−23.0%** | −5.9% |

The two are separated by a factor of 3.1 on the conservative scenario and 3.9 on the transaction-flow scenario — verified by recomputation, not asserted. **This is registered now as part of the test**: if
the observed structural change lands near the naive figure rather than the BHI figure, that is
evidence the aggregation adds nothing on change as well as on rank, and it will be published as
such. A result consistent with both is recorded as not discriminating.

## 4. The conditions, as filed, and ADDITION — what makes them observable

From §6.1, the conditions under which the substantive scenario is expected to hold: *"a material
commission differential and limited behavioural friction, as evidenced by the metrics at §4.153"*.

The CMA's proposed metrics, named in §6.2 of the response: the share of transactions via IAP versus
steering; commissions paid on steered transactions disaggregated by developer size; and the
abandonment rate at mandatory information screens.

**ADDITION, because "material" and "limited" are not observable as written.** The conditions are
read as met when, on the CMA's own published compliance data:

- **material commission differential** — the effective commission on steered transactions is at
  least 5 percentage points below the in-store commission for the median developer in at least one
  reported size band; and
- **limited behavioural friction** — the reported abandonment rate at the mandatory interstitial
  screen is below 50%.

These thresholds are set now, before any such data exists, and are deliberately weak: they are
meant to exclude the clearly frictioned case, not to define success. If the CMA publishes the
metrics in a form that does not permit either reading, that is a missing-data outcome under §6, not
a licence to substitute judgement.

## 5. Horizon, as filed

Two to three quarters after the Steering CR takes effect. **ADDITION:** the clock starts on the date
the CR is stated by the CMA to be in force, and the window closes at the end of the third full
quarterly release published by this project after that date. Both dates are recorded when known and
are not adjustable afterwards.

## 6. Falsification, as filed — quoted, not paraphrased

> If the observable conditions assumed in the substantive scenario are present — a material
> commission differential and limited behavioural friction, as evidenced by the metrics at §4.153 —
> and portability and substitutability nonetheless fail to improve within two to three quarters,
> that would count as evidence against the modelled mapping, and I will publish that result.

**ADDITION — the outcomes, enumerated in advance so that none can be classified after the fact:**

| Observed | Recorded as |
|---|---|
| Conditions met; x and s both improve; structural change within −8% to −27% | **Consistent with the substantive scenario** |
| Conditions met; x and s both improve; change materially below −8% | **Mapping overstates the effect** — published as such |
| Conditions met; x and s fail to improve | **Falsified**, per §6.1 as filed |
| Conditions not met (frictioned implementation); change ≈ 0 | **Consistent with the frictioned scenario** |
| Conditions not met; change nonetheless large | **Mapping wrong about the mechanism** — published as such |
| CR not in force, withdrawn, or materially altered before the window opens | **Void** — no result claimed either way |
| CMA compliance data not published, or not in a form permitting §4 to be read | **Missing data** — the test is recorded as unresolved, and no substitute measure is used |

The −8% to −27% band is the filed 12–23% widened by a third in both directions. **ADDITION**, stated
now: the filed range is a modelled scenario, not an estimate with a confidence interval, and
demanding it land inside its own endpoints would be a stricter test than the claim ever supported.
Widening it after seeing the outcome would be fitting; widening it now, by a stated rule, is not.

## 7. What is scored, and by whom

Re-scoring is by the same single evaluator who produced the baseline, on the published rubrics,
with the evidence recorded under E2. **This does not make the test independent, and that is stated
rather than managed:** the outcome data is independent — it is the CMA's — but the parameter
re-scoring is not. A second evaluator would strengthen this and there is none.

What limits the damage is that the mapping from parameters to B is deterministic and public, the
baseline parameters are frozen above, and the conditions and outcome classes are fixed before the
data exists. What remains open to the evaluator is whether x and s moved, and by how much — which
is precisely where the E2 evidence trail has to carry the weight.

## 8. Publication

The result is published in the append-only public record whatever it is, including **void**,
**missing data** and **falsified**. A null or adverse result is not a reason to delay: the
commitment in §6.1 of the filed response is unconditional and this document does not soften it.

---

**Freeze note.** Nothing above may be edited after this file's digest is published. Corrections take
the form of a dated amendment beside it carrying the sentence *no outcome data existed and no result
had been observed when this amendment was made*, exactly as the reliability plan's amendment policy
requires. Any amendment made after outcome data exists is void for the purposes of this test.
