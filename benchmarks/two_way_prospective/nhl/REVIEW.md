# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **568** · Settled: **564** · Pending: **4**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2027-01-01T23:38:36.116622+00:00 (UTC).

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
| model | 564 | 78 | 0.4861 | 0.6792 | 56.9% | 0.4780 to 0.4942 | 0.6710 to 0.6873 | 52.8% to 61.1% |
| fixed_elo | 564 | 78 | 0.4856 | 0.6790 | 56.7% | 0.4645 to 0.5071 | 0.6564 to 0.7022 | 52.4% to 61.1% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 564 | 78 | 0.4861 | 0.6792 | 56.9% | 0.4780 to 0.4942 | 0.6710 to 0.6873 | 52.8% to 61.1% |
| fixed_elo | 564 | 78 | 0.4856 | 0.6790 | 56.7% | 0.4645 to 0.5071 | 0.6564 to 0.7022 | 52.4% to 61.1% |
| market | 564 | 78 | 0.4709 | 0.6631 | 58.9% | 0.4550 to 0.4871 | 0.6466 to 0.6801 | 54.9% to 62.7% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 564 | 78 | 0.0005 | -0.0133 to 0.0138 | 0.0001 | -0.0149 to 0.0148 | 0.2 pp | -0.9 pp to 1.2 pp |
| market | 564 | 78 | 0.0152 | 0.0057 to 0.0247 | 0.0160 | 0.0061 to 0.0261 | -2.0 pp | -5.2 pp to 1.3 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 564 | 39.1% | 65.3% | 4.0% | 95.6% |
| fixed_elo | 564 | 22.7% | 86.1% | 11.1% | 51.1% |
| market | 564 | 25.9% | 78.2% | 8.5% | 66.1% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 3 | 39.4% | 33.3% | 6.1% to 79.2% |
| model | 40%–60% | 539 | 51.9% | 51.8% | 47.5% to 56.0% |
| model | 60%–80% | 22 | 61.9% | 77.3% | 56.6% to 89.9% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 43 | 34.0% | 25.6% | 14.9% to 40.2% |
| fixed_elo | 40%–60% | 288 | 51.3% | 51.0% | 45.3% to 56.8% |
| fixed_elo | 60%–80% | 224 | 67.2% | 58.9% | 52.4% to 65.2% |
| fixed_elo | 80%–100% | 9 | 82.8% | 77.8% | 45.3% to 93.7% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 45 | 35.0% | 35.6% | 23.2% to 50.2% |
| market (paired only) | 40%–60% | 373 | 51.0% | 47.2% | 42.2% to 52.3% |
| market (paired only) | 60%–80% | 146 | 65.8% | 71.9% | 64.1% to 78.6% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20270101T233834166606Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
