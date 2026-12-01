# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **359** · Settled: **350** · Pending: **9**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-12-01T19:17:08.314382+00:00 (UTC).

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
| model | 350 | 49 | 0.4888 | 0.6819 | 56.3% | 0.4786 to 0.4986 | 0.6716 to 0.6918 | 50.7% to 61.7% |
| fixed_elo | 350 | 49 | 0.4911 | 0.6853 | 55.4% | 0.4630 to 0.5186 | 0.6550 to 0.7147 | 49.6% to 61.2% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 350 | 49 | 0.4888 | 0.6819 | 56.3% | 0.4786 to 0.4986 | 0.6716 to 0.6918 | 50.7% to 61.7% |
| fixed_elo | 350 | 49 | 0.4911 | 0.6853 | 55.4% | 0.4630 to 0.5186 | 0.6550 to 0.7147 | 49.6% to 61.2% |
| market | 350 | 49 | 0.4739 | 0.6663 | 57.4% | 0.4543 to 0.4934 | 0.6459 to 0.6866 | 52.4% to 62.8% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 350 | 49 | -0.0023 | -0.0201 to 0.0155 | -0.0034 | -0.0229 to 0.0165 | 0.9 pp | -0.3 pp to 2.1 pp |
| market | 350 | 49 | 0.0149 | 0.0041 to 0.0261 | 0.0156 | 0.0040 to 0.0275 | -1.1 pp | -6.0 pp to 3.9 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 350 | 39.1% | 65.3% | 3.8% | 96.9% |
| fixed_elo | 350 | 22.7% | 86.1% | 10.6% | 54.9% |
| market | 350 | 28.2% | 78.2% | 8.0% | 68.6% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 339 | 52.1% | 50.4% | 45.1% to 55.7% |
| model | 60%–80% | 9 | 62.1% | 77.8% | 45.3% to 93.7% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 20 | 33.6% | 25.0% | 11.2% to 46.9% |
| fixed_elo | 40%–60% | 192 | 51.5% | 46.9% | 39.9% to 53.9% |
| fixed_elo | 60%–80% | 135 | 67.2% | 60.7% | 52.3% to 68.6% |
| fixed_elo | 80%–100% | 3 | 84.1% | 66.7% | 20.8% to 93.9% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 27 | 35.6% | 40.7% | 24.5% to 59.3% |
| market (paired only) | 40%–60% | 240 | 51.2% | 45.8% | 39.6% to 52.2% |
| market (paired only) | 60%–80% | 83 | 66.0% | 69.9% | 59.3% to 78.7% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261201T191706807673Z/manifest.json.
Manifest completion field: True. Errors: []. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: null.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
