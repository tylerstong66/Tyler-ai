# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **432** · Settled: **423** · Pending: **9**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-11T20:54:15.808518+00:00 (UTC).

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
| model | 423 | 59 | 0.4839 | 0.6770 | 58.2% | 0.4744 to 0.4932 | 0.6673 to 0.6863 | 53.2% to 63.0% |
| fixed_elo | 423 | 59 | 0.4787 | 0.6721 | 57.4% | 0.4529 to 0.5045 | 0.6447 to 0.6997 | 52.0% to 62.7% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 423 | 59 | 0.4839 | 0.6770 | 58.2% | 0.4744 to 0.4932 | 0.6673 to 0.6863 | 53.2% to 63.0% |
| fixed_elo | 423 | 59 | 0.4787 | 0.6721 | 57.4% | 0.4529 to 0.5045 | 0.6447 to 0.6997 | 52.0% to 62.7% |
| market | 423 | 59 | 0.4644 | 0.6565 | 60.0% | 0.4458 to 0.4826 | 0.6371 to 0.6755 | 55.4% to 64.8% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 423 | 59 | 0.0053 | -0.0111 to 0.0213 | 0.0049 | -0.0131 to 0.0229 | 0.7 pp | -0.5 pp to 2.0 pp |
| market | 423 | 59 | 0.0195 | 0.0096 to 0.0297 | 0.0204 | 0.0099 to 0.0315 | -1.9 pp | -5.9 pp to 2.2 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 423 | 39.1% | 65.3% | 3.8% | 96.0% |
| fixed_elo | 423 | 22.7% | 86.1% | 10.8% | 53.9% |
| market | 423 | 25.9% | 78.2% | 8.3% | 67.4% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 406 | 51.9% | 50.5% | 45.6% to 55.3% |
| model | 60%–80% | 15 | 62.1% | 80.0% | 54.8% to 93.0% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 30 | 34.2% | 20.0% | 9.5% to 37.3% |
| fixed_elo | 40%–60% | 228 | 51.5% | 48.2% | 41.8% to 54.7% |
| fixed_elo | 60%–80% | 159 | 67.2% | 61.6% | 53.9% to 68.8% |
| fixed_elo | 80%–100% | 6 | 83.5% | 66.7% | 30.0% to 90.3% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 34 | 35.1% | 35.3% | 21.5% to 52.1% |
| market (paired only) | 40%–60% | 285 | 51.1% | 45.6% | 39.9% to 51.4% |
| market (paired only) | 60%–80% | 104 | 66.0% | 73.1% | 63.8% to 80.7% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261211T205413861152Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
