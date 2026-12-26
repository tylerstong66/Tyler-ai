# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **525** · Settled: **513** · Pending: **12**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-23T10:00:15.541908+00:00 (UTC).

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
| model | 513 | 71 | 0.4864 | 0.6795 | 57.5% | 0.4778 to 0.4948 | 0.6707 to 0.6879 | 53.2% to 62.0% |
| fixed_elo | 513 | 71 | 0.4866 | 0.6803 | 57.1% | 0.4635 to 0.5098 | 0.6555 to 0.7053 | 52.6% to 61.8% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 513 | 71 | 0.4864 | 0.6795 | 57.5% | 0.4778 to 0.4948 | 0.6707 to 0.6879 | 53.2% to 62.0% |
| fixed_elo | 513 | 71 | 0.4866 | 0.6803 | 57.1% | 0.4635 to 0.5098 | 0.6555 to 0.7053 | 52.6% to 61.8% |
| market | 513 | 71 | 0.4705 | 0.6628 | 59.3% | 0.4542 to 0.4864 | 0.6458 to 0.6795 | 55.1% to 63.3% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 513 | 71 | -0.0002 | -0.0152 to 0.0144 | -0.0008 | -0.0173 to 0.0154 | 0.4 pp | -0.6 pp to 1.5 pp |
| market | 513 | 71 | 0.0159 | 0.0062 to 0.0254 | 0.0167 | 0.0062 to 0.0268 | -1.8 pp | -5.3 pp to 1.8 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 513 | 39.1% | 65.3% | 4.0% | 95.7% |
| fixed_elo | 513 | 22.7% | 86.1% | 11.1% | 50.7% |
| market | 513 | 25.9% | 78.2% | 8.5% | 66.3% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 491 | 52.0% | 50.7% | 46.3% to 55.1% |
| model | 60%–80% | 20 | 61.9% | 75.0% | 53.1% to 88.8% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 40 | 34.3% | 27.5% | 16.1% to 42.8% |
| fixed_elo | 40%–60% | 260 | 51.4% | 48.8% | 42.8% to 54.9% |
| fixed_elo | 60%–80% | 205 | 67.3% | 59.0% | 52.2% to 65.5% |
| fixed_elo | 80%–100% | 8 | 83.0% | 75.0% | 40.9% to 92.9% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 39 | 35.0% | 35.9% | 22.7% to 51.6% |
| market (paired only) | 40%–60% | 340 | 51.0% | 45.9% | 40.7% to 51.2% |
| market (paired only) | 60%–80% | 134 | 66.0% | 70.9% | 62.7% to 77.9% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261226T095924299173Z/manifest.json.
Manifest completion field: True. Errors: [{"game_id": "2026020509", "reason": "NHL final start-time revision exceeds verification policy"}]. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
