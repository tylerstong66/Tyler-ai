# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **473** · Settled: **460** · Pending: **13**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-16T12:28:21.258164+00:00 (UTC).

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
| model | 460 | 64 | 0.4858 | 0.6788 | 57.6% | 0.4762 to 0.4950 | 0.6691 to 0.6881 | 52.8% to 62.1% |
| fixed_elo | 460 | 64 | 0.4844 | 0.6780 | 57.0% | 0.4592 to 0.5100 | 0.6510 to 0.7055 | 51.9% to 61.9% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 460 | 64 | 0.4858 | 0.6788 | 57.6% | 0.4762 to 0.4950 | 0.6691 to 0.6881 | 52.8% to 62.1% |
| fixed_elo | 460 | 64 | 0.4844 | 0.6780 | 57.0% | 0.4592 to 0.5100 | 0.6510 to 0.7055 | 51.9% to 61.9% |
| market | 460 | 64 | 0.4657 | 0.6578 | 59.6% | 0.4478 to 0.4832 | 0.6392 to 0.6759 | 54.9% to 64.0% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 460 | 64 | 0.0014 | -0.0152 to 0.0173 | 0.0008 | -0.0172 to 0.0184 | 0.7 pp | -0.4 pp to 1.8 pp |
| market | 460 | 64 | 0.0200 | 0.0100 to 0.0294 | 0.0210 | 0.0102 to 0.0313 | -2.0 pp | -5.7 pp to 1.9 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 460 | 39.1% | 65.3% | 3.9% | 95.7% |
| fixed_elo | 460 | 22.7% | 86.1% | 10.9% | 52.8% |
| market | 460 | 25.9% | 78.2% | 8.4% | 67.0% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 440 | 51.9% | 50.0% | 45.3% to 54.7% |
| model | 60%–80% | 18 | 61.9% | 77.8% | 54.8% to 91.0% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 33 | 34.2% | 21.2% | 10.7% to 37.8% |
| fixed_elo | 40%–60% | 243 | 51.4% | 48.6% | 42.3% to 54.8% |
| fixed_elo | 60%–80% | 177 | 67.2% | 59.3% | 52.0% to 66.3% |
| fixed_elo | 80%–100% | 7 | 83.1% | 71.4% | 35.9% to 91.8% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 37 | 35.1% | 32.4% | 19.6% to 48.5% |
| market (paired only) | 40%–60% | 308 | 51.1% | 45.5% | 40.0% to 51.0% |
| market (paired only) | 60%–80% | 115 | 66.0% | 72.2% | 63.4% to 79.5% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261217T022545300778Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
