# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **566** · Settled: **558** · Pending: **8**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2027-01-01T00:35:51.283488+00:00 (UTC).

Brier is the sum over outcomes (range 0–2); lower Brier and log loss are better.
Accuracy uses the highest-probability outcome. Two-way ties at 50% select home; NFL three-way ties in probability use home, away, tie order.

Uncertainty unit: Eastern scheduled game date. CIs require at least 5 blocks.

## First-100-enrolled checkpoint

Status: **preserved**. This is separate from the cumulative 100-settlement flag.
Selected: 100 / 100; settled among selected: 100; pending among selected: 0.
First 100 by recorded_at in UTC, then game_id; never by outcome, price or settlement order.
[Preserved checkpoint review](checkpoints/first_100_enrolled/REVIEW.md). Later games do not change this window.

## All decisive games — conditional two-way scores

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 558 | 77 | 0.4855 | 0.6785 | 57.3% | 0.4771 to 0.4937 | 0.6701 to 0.6869 | 53.0% to 61.4% |
| fixed_elo | 558 | 77 | 0.4840 | 0.6774 | 57.2% | 0.4622 to 0.5066 | 0.6540 to 0.7017 | 52.6% to 61.6% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 558 | 77 | 0.4855 | 0.6785 | 57.3% | 0.4771 to 0.4937 | 0.6701 to 0.6869 | 53.0% to 61.4% |
| fixed_elo | 558 | 77 | 0.4840 | 0.6774 | 57.2% | 0.4622 to 0.5066 | 0.6540 to 0.7017 | 52.6% to 61.6% |
| market | 558 | 77 | 0.4693 | 0.6615 | 59.3% | 0.4538 to 0.4860 | 0.6452 to 0.6788 | 55.5% to 63.1% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 558 | 77 | 0.0015 | -0.0128 to 0.0155 | 0.0011 | -0.0147 to 0.0163 | 0.2 pp | -1.0 pp to 1.3 pp |
| market | 558 | 77 | 0.0162 | 0.0062 to 0.0254 | 0.0170 | 0.0064 to 0.0268 | -2.0 pp | -5.2 pp to 1.3 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 558 | 39.1% | 65.3% | 4.0% | 95.5% |
| fixed_elo | 558 | 22.7% | 86.1% | 11.1% | 50.9% |
| market | 558 | 25.9% | 78.2% | 8.5% | 65.8% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 3 | 39.4% | 33.3% | 6.1% to 79.2% |
| model | 40%–60% | 533 | 52.0% | 51.6% | 47.4% to 55.8% |
| model | 60%–80% | 22 | 61.9% | 77.3% | 56.6% to 89.9% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 43 | 34.0% | 25.6% | 14.9% to 40.2% |
| fixed_elo | 40%–60% | 284 | 51.4% | 50.4% | 44.6% to 56.1% |
| fixed_elo | 60%–80% | 222 | 67.3% | 59.5% | 52.9% to 65.7% |
| fixed_elo | 80%–100% | 9 | 82.8% | 77.8% | 45.3% to 93.7% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 45 | 35.0% | 35.6% | 23.2% to 50.2% |
| market (paired only) | 40%–60% | 367 | 51.1% | 46.9% | 41.8% to 52.0% |
| market (paired only) | 60%–80% | 146 | 65.8% | 71.9% | 64.1% to 78.6% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20270101T003549801893Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
