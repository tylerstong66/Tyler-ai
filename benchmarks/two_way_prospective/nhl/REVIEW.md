# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **474** · Settled: **464** · Pending: **10**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-17T09:51:06.290135+00:00 (UTC).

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
| model | 464 | 65 | 0.4854 | 0.6785 | 57.8% | 0.4758 to 0.4947 | 0.6687 to 0.6878 | 52.9% to 62.5% |
| fixed_elo | 464 | 65 | 0.4837 | 0.6773 | 57.1% | 0.4581 to 0.5086 | 0.6495 to 0.7039 | 52.0% to 62.2% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 464 | 65 | 0.4854 | 0.6785 | 57.8% | 0.4758 to 0.4947 | 0.6687 to 0.6878 | 52.9% to 62.5% |
| fixed_elo | 464 | 65 | 0.4837 | 0.6773 | 57.1% | 0.4581 to 0.5086 | 0.6495 to 0.7039 | 52.0% to 62.2% |
| market | 464 | 65 | 0.4652 | 0.6573 | 59.7% | 0.4476 to 0.4825 | 0.6390 to 0.6752 | 55.1% to 63.9% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 464 | 65 | 0.0017 | -0.0143 to 0.0179 | 0.0012 | -0.0162 to 0.0193 | 0.6 pp | -0.4 pp to 1.7 pp |
| market | 464 | 65 | 0.0202 | 0.0107 to 0.0295 | 0.0212 | 0.0110 to 0.0312 | -1.9 pp | -5.6 pp to 1.9 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 464 | 39.1% | 65.3% | 3.9% | 95.7% |
| fixed_elo | 464 | 22.7% | 86.1% | 10.9% | 52.6% |
| market | 464 | 25.9% | 78.2% | 8.5% | 66.6% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 444 | 51.9% | 50.2% | 45.6% to 54.9% |
| model | 60%–80% | 18 | 61.9% | 77.8% | 54.8% to 91.0% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 33 | 34.2% | 21.2% | 10.7% to 37.8% |
| fixed_elo | 40%–60% | 244 | 51.4% | 48.8% | 42.6% to 55.0% |
| fixed_elo | 60%–80% | 180 | 67.3% | 59.4% | 52.1% to 66.3% |
| fixed_elo | 80%–100% | 7 | 83.1% | 71.4% | 35.9% to 91.8% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 37 | 35.1% | 32.4% | 19.6% to 48.5% |
| market (paired only) | 40%–60% | 309 | 51.2% | 45.6% | 40.2% to 51.2% |
| market (paired only) | 60%–80% | 118 | 66.1% | 72.0% | 63.3% to 79.3% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261217T211414401035Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
