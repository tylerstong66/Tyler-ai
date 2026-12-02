# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **362** · Settled: **359** · Pending: **3**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-02T16:06:59.015753+00:00 (UTC).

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
| model | 359 | 50 | 0.4878 | 0.6808 | 56.5% | 0.4779 to 0.4976 | 0.6709 to 0.6908 | 51.1% to 61.8% |
| fixed_elo | 359 | 50 | 0.4886 | 0.6825 | 55.4% | 0.4615 to 0.5167 | 0.6541 to 0.7120 | 49.7% to 60.9% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 359 | 50 | 0.4878 | 0.6808 | 56.5% | 0.4779 to 0.4976 | 0.6709 to 0.6908 | 51.1% to 61.8% |
| fixed_elo | 359 | 50 | 0.4886 | 0.6825 | 55.4% | 0.4615 to 0.5167 | 0.6541 to 0.7120 | 49.7% to 60.9% |
| market | 359 | 50 | 0.4716 | 0.6639 | 57.9% | 0.4511 to 0.4915 | 0.6425 to 0.6847 | 52.8% to 63.0% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 359 | 50 | -0.0008 | -0.0188 to 0.0166 | -0.0016 | -0.0214 to 0.0177 | 1.1 pp | 0.0 pp to 2.4 pp |
| market | 359 | 50 | 0.0162 | 0.0053 to 0.0274 | 0.0169 | 0.0054 to 0.0290 | -1.4 pp | -6.1 pp to 3.7 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 359 | 39.1% | 65.3% | 3.8% | 96.7% |
| fixed_elo | 359 | 22.7% | 86.1% | 10.6% | 55.2% |
| market | 359 | 28.2% | 78.2% | 8.1% | 68.5% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 347 | 52.0% | 50.1% | 44.9% to 55.4% |
| model | 60%–80% | 10 | 62.0% | 80.0% | 49.0% to 94.3% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 20 | 33.6% | 25.0% | 11.2% to 46.9% |
| fixed_elo | 40%–60% | 198 | 51.4% | 46.0% | 39.2% to 52.9% |
| fixed_elo | 60%–80% | 138 | 67.3% | 61.6% | 53.3% to 69.3% |
| fixed_elo | 80%–100% | 3 | 84.1% | 66.7% | 20.8% to 93.9% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 28 | 35.7% | 39.3% | 23.6% to 57.6% |
| market (paired only) | 40%–60% | 246 | 51.2% | 45.5% | 39.4% to 51.8% |
| market (paired only) | 60%–80% | 85 | 66.1% | 70.6% | 60.2% to 79.2% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261202T160658007358Z/manifest.json.
Manifest completion field: True. Errors: []. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
