# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **538** · Settled: **531** · Pending: **7**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-28T08:07:26.432888+00:00 (UTC).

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
| model | 531 | 73 | 0.4862 | 0.6792 | 57.3% | 0.4778 to 0.4947 | 0.6708 to 0.6878 | 52.9% to 61.6% |
| fixed_elo | 531 | 73 | 0.4859 | 0.6794 | 56.9% | 0.4633 to 0.5088 | 0.6553 to 0.7039 | 52.2% to 61.5% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 531 | 73 | 0.4862 | 0.6792 | 57.3% | 0.4778 to 0.4947 | 0.6708 to 0.6878 | 52.9% to 61.6% |
| fixed_elo | 531 | 73 | 0.4859 | 0.6794 | 56.9% | 0.4633 to 0.5088 | 0.6553 to 0.7039 | 52.2% to 61.5% |
| market | 531 | 73 | 0.4721 | 0.6644 | 58.9% | 0.4563 to 0.4887 | 0.6480 to 0.6816 | 54.8% to 62.8% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 531 | 73 | 0.0003 | -0.0143 to 0.0145 | -0.0002 | -0.0160 to 0.0154 | 0.4 pp | -0.6 pp to 1.4 pp |
| market | 531 | 73 | 0.0141 | 0.0040 to 0.0238 | 0.0148 | 0.0040 to 0.0249 | -1.7 pp | -5.1 pp to 1.8 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 531 | 39.1% | 65.3% | 4.0% | 95.7% |
| fixed_elo | 531 | 22.7% | 86.1% | 11.1% | 50.8% |
| market | 531 | 25.9% | 78.2% | 8.5% | 65.9% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 508 | 52.0% | 51.6% | 47.2% to 55.9% |
| model | 60%–80% | 21 | 61.9% | 76.2% | 54.9% to 89.4% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 40 | 34.3% | 27.5% | 16.1% to 42.8% |
| fixed_elo | 40%–60% | 270 | 51.4% | 50.4% | 44.4% to 56.3% |
| fixed_elo | 60%–80% | 212 | 67.3% | 59.0% | 52.2% to 65.4% |
| fixed_elo | 80%–100% | 9 | 82.8% | 77.8% | 45.3% to 93.7% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 41 | 35.2% | 39.0% | 25.7% to 54.3% |
| market (paired only) | 40%–60% | 350 | 51.0% | 46.9% | 41.7% to 52.1% |
| market (paired only) | 60%–80% | 140 | 66.0% | 70.7% | 62.7% to 77.6% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261228T080725572379Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [{"game_id": "2026020624", "reason": "Exact official/ESPN matchup and kickoff match required"}].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
