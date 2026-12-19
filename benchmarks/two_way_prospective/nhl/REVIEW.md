# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **491** · Settled: **480** · Pending: **11**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-19T07:57:05.910232+00:00 (UTC).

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
| model | 480 | 67 | 0.4859 | 0.6789 | 57.7% | 0.4763 to 0.4947 | 0.6692 to 0.6878 | 53.0% to 62.3% |
| fixed_elo | 480 | 67 | 0.4850 | 0.6786 | 57.1% | 0.4593 to 0.5092 | 0.6504 to 0.7042 | 52.2% to 62.0% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 480 | 67 | 0.4859 | 0.6789 | 57.7% | 0.4763 to 0.4947 | 0.6692 to 0.6878 | 53.0% to 62.3% |
| fixed_elo | 480 | 67 | 0.4850 | 0.6786 | 57.1% | 0.4593 to 0.5092 | 0.6504 to 0.7042 | 52.2% to 62.0% |
| market | 480 | 67 | 0.4668 | 0.6590 | 59.6% | 0.4489 to 0.4833 | 0.6401 to 0.6762 | 55.3% to 63.8% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 480 | 67 | 0.0009 | -0.0147 to 0.0172 | 0.0003 | -0.0165 to 0.0186 | 0.6 pp | -0.4 pp to 1.7 pp |
| market | 480 | 67 | 0.0191 | 0.0098 to 0.0286 | 0.0200 | 0.0101 to 0.0302 | -1.9 pp | -5.6 pp to 1.9 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 480 | 39.1% | 65.3% | 4.0% | 95.4% |
| fixed_elo | 480 | 22.7% | 86.1% | 11.1% | 51.7% |
| market | 480 | 25.9% | 78.2% | 8.5% | 65.6% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 458 | 52.0% | 50.4% | 45.9% to 55.0% |
| model | 60%–80% | 20 | 61.9% | 75.0% | 53.1% to 88.8% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 34 | 34.2% | 23.5% | 12.4% to 40.0% |
| fixed_elo | 40%–60% | 248 | 51.4% | 48.8% | 42.6% to 55.0% |
| fixed_elo | 60%–80% | 190 | 67.2% | 58.9% | 51.8% to 65.7% |
| fixed_elo | 80%–100% | 8 | 83.0% | 75.0% | 40.9% to 92.9% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 38 | 35.1% | 34.2% | 21.2% to 50.1% |
| market (paired only) | 40%–60% | 315 | 51.1% | 45.4% | 40.0% to 50.9% |
| market (paired only) | 60%–80% | 127 | 66.0% | 71.7% | 63.3% to 78.8% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261219T182800822487Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [{"game_id": "2026020577", "reason": "Exact official/ESPN matchup and kickoff match required"}].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
