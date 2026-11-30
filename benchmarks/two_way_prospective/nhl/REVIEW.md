# NHL prospective benchmark review

**NO BET — actual wagers $0.**

Recorded: **345** · Settled: **342** · Pending: **3**

100-settlement milestone: **ready_for_human_review**. This flag requests human review; it does not authorize model promotion or wagering.

Latest result verified: 2026-11-29T10:24:25.728047+00:00 (UTC).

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
| model | 342 | 47 | 0.4886 | 0.6817 | 56.7% | 0.4783 to 0.4988 | 0.6713 to 0.6920 | 50.8% to 62.1% |
| fixed_elo | 342 | 47 | 0.4903 | 0.6846 | 55.8% | 0.4615 to 0.5188 | 0.6540 to 0.7149 | 49.6% to 61.4% |

## Same-game comparisons with saved market odds — decisive games only

| Model | Games | Blocks | Brier | Log loss | Accuracy | 95% Brier CI | 95% Log loss CI | 95% Accuracy CI |
|---|---:|---:|---:|---:|---:|---|---|---|
| model | 342 | 47 | 0.4886 | 0.6817 | 56.7% | 0.4783 to 0.4988 | 0.6713 to 0.6920 | 50.8% to 62.1% |
| fixed_elo | 342 | 47 | 0.4903 | 0.6846 | 55.8% | 0.4615 to 0.5188 | 0.6540 to 0.7149 | 49.6% to 61.4% |
| market | 342 | 47 | 0.4726 | 0.6650 | 57.3% | 0.4518 to 0.4923 | 0.6432 to 0.6856 | 52.1% to 62.4% |

NFL ties are included in three-outcome scores and excluded from all decisive and market-paired metrics. Unpriced games remain in the all-game model evaluation.

## Paired differences

Model minus baseline on the same games. Negative Brier/log loss favors the model; positive accuracy favors the model.

| Baseline | Games | Blocks | Brier difference | 95% CI | Log loss difference | 95% CI | Accuracy difference | 95% CI |
|---|---:|---:|---:|---|---:|---|---:|---|
| fixed_elo | 342 | 47 | -0.0017 | -0.0203 to 0.0166 | -0.0029 | -0.0232 to 0.0172 | 0.9 pp | -0.3 pp to 2.2 pp |
| market | 342 | 47 | 0.0160 | 0.0049 to 0.0275 | 0.0167 | 0.0051 to 0.0289 | -0.6 pp | -5.4 pp to 4.4 pp |

## Forecast probability concentration — same priced decisive games

Home-win spread is descriptive only. Forecasts nearer 50% are not inherently better or worse; read alongside calibration and Brier.

| Source | Games | Minimum | Maximum | Mean distance from 50% | Share at 40–60% |
|---|---:|---:|---:|---:|---:|
| model | 342 | 39.1% | 65.3% | 3.8% | 97.1% |
| fixed_elo | 342 | 22.7% | 86.1% | 10.6% | 55.0% |
| market | 342 | 28.2% | 78.2% | 8.0% | 69.0% |

## Calibration

Conditional sections compare home-win probabilities on decisive games. NFL full-outcome sections include every settled game and ties.
Fixed five bins; the upper endpoint belongs to the next bin, except 100%. Wilson rate intervals assume independent games and are descriptive only.

| Model / outcome | Probability bin | Games | Mean probability | Observed rate | Wilson 95% observed-rate interval |
|---|---|---:|---:|---:|---|
| model | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| model | 20%–40% | 2 | 39.1% | 50.0% | 9.5% to 90.5% |
| model | 40%–60% | 332 | 52.1% | 50.6% | 45.2% to 55.9% |
| model | 60%–80% | 8 | 62.2% | 75.0% | 40.9% to 92.9% |
| model | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| fixed_elo | 20%–40% | 18 | 33.6% | 22.2% | 9.0% to 45.2% |
| fixed_elo | 40%–60% | 188 | 51.5% | 46.8% | 39.8% to 53.9% |
| fixed_elo | 60%–80% | 133 | 67.1% | 60.9% | 52.4% to 68.8% |
| fixed_elo | 80%–100% | 3 | 84.1% | 66.7% | 20.8% to 93.9% |
| market (paired only) | 0%–20% | 0 | Unavailable | Unavailable | Unavailable |
| market (paired only) | 20%–40% | 25 | 35.7% | 40.0% | 23.4% to 59.3% |
| market (paired only) | 40%–60% | 236 | 51.2% | 45.8% | 39.5% to 52.1% |
| market (paired only) | 60%–80% | 81 | 65.9% | 70.4% | 59.7% to 79.2% |
| market (paired only) | 80%–100% | 0 | Unavailable | Unavailable | Unavailable |

## Collection evidence

Latest saved manifest: benchmarks/two_way_prospective/nhl/captures/20261129T191409764345Z/manifest.json.
Manifest completion field: True. Errors: []. Exclusions: [].
Optional availability errors: [].
Newer saved collection failure: {"collection_completed": false, "error": "HTTPSConnectionPool(host='site.api.espn.com', port=443): Max retries exceeded with url: /apis/site/v2/sports/hockey/nhl/scoreboard?dates=20261129 (Caused by SSLError(SSLError(1, '[SSL: TLSV1_ALERT_INTERNAL_ERROR] tlsv1 alert internal error (_ssl.c:1011)')))", "observed_at": "2026-11-30T01:25:32.984908+00:00"}.
Manifest completion alone does not imply absence of per-game errors.

Experimental descriptive results. NFL uncertainty uses season/week blocks; NHL/MLB use Eastern game-date blocks. Blocks can still be dependent. Intervals require at least five blocks and are unavailable below that; five blocks or 100 settled games does not establish a betting edge. Repeated monitoring intervals are not sequential significance tests. No model promotion, forecast changes, wagers, or profits are inferred.
