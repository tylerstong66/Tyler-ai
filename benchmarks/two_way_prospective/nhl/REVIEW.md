# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **356** · Settled: **345** · Pending: **11**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-01T02:04:31.976848+00:00 (UTC).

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
| model | 345 | 49 | 0.4885 | 0.6816 | 56.5% | 0.4781 to 0.4984 | 0.6711 to 0.6916 | 51.0% to 62.0% |
| fixed_elo | 345 | 49 | 0.4903 | 0.6844 | 55.7% | 0.4618 to 0.5182 | 0.6539 to 0.7143 | 49.9% to 61.3% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 345 | 49 | 0.4885 | 0.6816 | 56.5% | 0.4781 to 0.4984 | 0.6711 to 0.6916 | 51.0% to 62.0% |
| fixed_elo | 345 | 49 | 0.4903 | 0.6844 | 55.7% | 0.4618 to 0.5182 | 0.6539 to 0.7143 | 49.9% to 61.3% |
| market | 345 | 49 | 0.4729 | 0.6652 | 57.4% | 0.4529 to 0.4927 | 0.6444 to 0.6859 | 52.3% to 62.8% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 345 | 49 | -0.0018 | -0.0200 to 0.0163 | -0.0029 | -0.0227 to 0.0173 | 0.9 pp | -0.3 pp to 2.2 pp |
| market | 345 | 49 | 0.0156 | 0.0047 to 0.0270 | 0.0163 | 0.0047 to 0.0285 | -0.9 pp | -5.7 pp to 4.1 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 345 | 39.1% | 65.3% | 3.8% | 96.8% |
| fixed_elo | 345 | 22.7% | 86.1% | 10.6% | 54.8% |
| market | 345 | 28.2% | 78.2% | 8.0% | 68.7% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 334 | 52.1% | 50.6% | 45.3% to 55.9% |
| model | 60%–80% | 9 | 62.1% | 77.8% | 45.3% to 93.7% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 19 | 33.8% | 26.3% | 11.8% to 48.8% |
| fixed_elo | 40%–60% | 189 | 51.5% | 46.6% | 39.6% to 53.7% |
| fixed_elo | 60%–80% | 134 | 67.2% | 61.2% | 52.7% to 69.0% |
| fixed_elo | 80%–100% | 3 | 84.1% | 66.7% | 20.8% to 93.9% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 26 | 35.6% | 42.3% | 25.5% to 61.1% |
| market (paired only) | 40%–60% | 237 | 51.2% | 45.6% | 39.4% to 51.9% |
| market (paired only) | 60%–80% | 82 | 66.0% | 70.7% | 60.1% to 79.5% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261201T020429565124Z/manifest.json.
Manifest completion field: True. Errors: []. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
