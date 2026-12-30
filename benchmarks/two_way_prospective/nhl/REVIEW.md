# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **552** · Settled: **537** · Pending: **15**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-29T10:58:43.256366+00:00 (UTC).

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
| model | 537 | 74 | 0.4859 | 0.6789 | 57.4% | 0.4772 to 0.4942 | 0.6701 to 0.6873 | 53.1% to 61.6% |
| fixed_elo | 537 | 74 | 0.4852 | 0.6787 | 57.2% | 0.4621 to 0.5074 | 0.6540 to 0.7027 | 52.7% to 61.9% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 537 | 74 | 0.4859 | 0.6789 | 57.4% | 0.4772 to 0.4942 | 0.6701 to 0.6873 | 53.1% to 61.6% |
| fixed_elo | 537 | 74 | 0.4852 | 0.6787 | 57.2% | 0.4621 to 0.5074 | 0.6540 to 0.7027 | 52.7% to 61.9% |
| market | 537 | 74 | 0.4708 | 0.6631 | 59.2% | 0.4544 to 0.4884 | 0.6460 to 0.6814 | 55.1% to 62.9% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 537 | 74 | 0.0007 | -0.0134 to 0.0152 | 0.0002 | -0.0156 to 0.0163 | 0.2 pp | -0.9 pp to 1.3 pp |
| market | 537 | 74 | 0.0151 | 0.0046 to 0.0251 | 0.0158 | 0.0047 to 0.0264 | -1.9 pp | -5.3 pp to 1.6 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 537 | 39.1% | 65.3% | 4.0% | 95.5% |
| fixed_elo | 537 | 22.7% | 86.1% | 11.2% | 50.5% |
| market | 537 | 25.9% | 78.2% | 8.5% | 65.7% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 513 | 52.0% | 51.7% | 47.3% to 56.0% |
| model | 60%–80% | 22 | 61.9% | 77.3% | 56.6% to 89.9% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 41 | 34.3% | 26.8% | 15.7% to 41.9% |
| fixed_elo | 40%–60% | 271 | 51.4% | 50.6% | 44.6% to 56.5% |
| fixed_elo | 60%–80% | 216 | 67.3% | 59.3% | 52.6% to 65.6% |
| fixed_elo | 80%–100% | 9 | 82.8% | 77.8% | 45.3% to 93.7% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 42 | 35.1% | 38.1% | 25.0% to 53.2% |
| market (paired only) | 40%–60% | 353 | 51.0% | 47.0% | 41.9% to 52.2% |
| market (paired only) | 60%–80% | 142 | 65.9% | 71.1% | 63.2% to 77.9% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261230T003829689718Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
