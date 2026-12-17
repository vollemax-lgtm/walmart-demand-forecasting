# Forecasting Walmart Demand: Gradient Boosting, Deep Learning, and Foundation Models

Term project for Advanced Deep Learning + ML (MIS 382N, Prof. Ghosh), UT Austin McCombs, Fall 2026.

**Team (Group 8):** Max Volle, James Rainey, Elena Reyes, Minji Kim, Prateek Bolandanda

**Blog post** (written by Minji Kim): [minjikim.space/writing/walmart-demand](https://minjikim.space/writing/walmart-demand/)

## Question
Can pretrained time series foundation models (Amazon's Chronos-2 and Google's TimesFM-3), used with no training on Walmart data, forecast Walmart demand as well as the gradient boosting approach that won the M5 competition (LightGBM) and a deep learning model we train ourselves (DeepAR)? Do few-shot prompting, fine-tuning, calibration, ensembling or a routing gate improve them? And is the difference worth anything in safety-stock dollars?

**Status:** complete. Final results from the official evaluation runs on Nov 21 and Nov 24, 2026. Details of every step are in [`docs/PROJECT_LOG.md`](docs/PROJECT_LOG.md); roles and the experiment grid are in [`docs/TEAM.md`](docs/TEAM.md).

## Main findings
1. **Pretrained models win on accuracy with no training.** TimesFM-3, used as-is, has the lowest error of all 21 models: 13% better than the 4-week-average baseline, and best in every category and sales-speed group.
2. **Extra help barely matters.** Fine-tuning Chronos-2 on our data improved it by 0.5%; few-shot (showing it 100 related products) made it slightly worse; prices and holidays changed error by about 0.2% or less.
3. **Every AI model forecasts too low.** Their forecasts cover only 61% to 73% of the units actually sold. Our error metric (MAE) rewards the median, which is zero for slow sellers, while inventory needs the average.
4. **Fixing the totals turns accuracy into savings.** TimesFM-3 used as-is needs $91,511 *more* safety stock than the baseline. Scaled so its totals match demand, it needs $27,305 *less* (8.5%) at the same service level.
5. **Our routing gate ties the simple fix but doesn't beat it.** Sending each product group to the best model lands within $1,664 (0.6%) of the totals fix, so we recommend the simpler fix.

## Data
[M5 Forecasting – Accuracy](https://www.kaggle.com/competitions/m5-forecasting-accuracy/data) (Walmart, via Kaggle). We use California's 4 stores: 12,196 product-store series and 18.6 million daily sales observations, January 2011 to May 2016, plus prices, holidays and SNAP (Supplemental Nutrition Assistance Program) days.
The data is **not** stored in this repo (size limits and Kaggle's terms). Download the three CSVs from Kaggle and place them in the team Drive folder `AML_Term_Project/raw/`.

**Forecast windows:** seven 28-day windows, oldest to newest: four backtests (`bt_4` to `bt_1`, used to train post-processing), two validation windows (`val_1`, `val_2`, used to tune) and one test window (`test`, Apr 25 to May 22, 2016, never tuned on). Each model only sees sales from before a window starts. Our test month is M5's public leaderboard window, but our scores aren't comparable to the leaderboard (different scope and metric).

## How to reproduce
Run the notebooks in this order, in Google Colab unless noted. Each reads from and writes to the shared Drive folder. **06 runs before 05**, so 05 also scores the calibrated and ensemble forecasts.

| # | Notebook | What it does | Runtime |
|---|---|---|---|
| 01 | `notebooks/01_data_prep.ipynb` | Clean California data, forecast windows, sales-speed groups, EDA charts | CPU, ~10 min |
| 02a | `notebooks/02a_seasonal_naive.ipynb` | Baselines: last week (`snaive`) and 4-week average of the same weekday (`smean4`) | CPU, minutes |
| 02 | `notebooks/02_lightgbm.ipynb` | Winner-style LightGBM, Tweedie loss: sales only (`lgbm`) and with prices/holidays (`lgbm_cov`) | CPU, ~20 min per window on free Colab; 27 min for all 7 `lgbm_cov` windows on an 8-core laptop |
| 03 | `notebooks/03_deepar.ipynb` | DeepAR (2-layer LSTM, 84-day input, Student-t loss) | GPU |
| 04a | `notebooks/04a_chronos2.ipynb` | Chronos-2 (Amazon), zero-shot and with covariates | GPU (T4) |
| 04b | `notebooks/04b_timesfm3.ipynb` | TimesFM-3 (Google), zero-shot and with covariates | GPU: ~2.6 h on a T4; 58 min on an RTX 4070 |
| 04c | `notebooks/04c_chronos2_finetune.ipynb` | Chronos-2 fine-tuned on our data (LoRA, 1,000 steps per window) | GPU (T4), ~26 min per window |
| 04d | `notebooks/04d_chronos2_fewshot.ipynb` | Chronos-2 few-shot (100 related products forecast together) | GPU (T4) |
| 06 | `notebooks/06_post_processing.ipynb` | Calibration (`calmae`, `calbias` totals fix) and ensembles | CPU |
| 05 | `notebooks/05_evaluation.ipynb` | Scores every forecast file: MAE, sales-weighted MAE, bias, range accuracy, safety-stock dollars | CPU |

**Executed full runs** (with outputs and run notes): `notebooks/02_lightgbm_cov_fullCA.ipynb`, `notebooks/03_deepar_fullCA_with_backtests.ipynb`, `notebooks/04b_timesfm3_fullCA.ipynb`.
**Running locally on Windows:** `scripts/04b_local_windows/` (TimesFM-3 on a local GPU) and `scripts/02_local_windows/` (LightGBM on a local CPU) have setup and run scripts with step-by-step READMEs.

Random seeds are fixed at 42. Key package versions: `timesfm` 3.0.2, `chronos-forecasting` 2.3.2, LightGBM 4.7.0.

## Shared conventions
- **Data:** `unique_id, ds, y` (+ price/calendar columns), from `ca_sales.parquet`
- **Windows:** read dates from `windows.json`; never tune on the `test` window
- **Forecast files:** `forecasts/<model>_<window>.parquet` with columns `unique_id, ds, model, window, forecast` (+ `q0.1` to `q0.9` percentiles for models that produce them)

## Results
For the full story behind these numbers, read the [blog post](https://minjikim.space/writing/walmart-demand/) by Minji Kim.

All numbers are on the **test window**, with every model scored on the same 12,190 products (05 drops the 0.1% of rows that not every model forecasts).

### Accuracy
MAE (mean absolute error) = units missed per product per day; lower is better. Bias = average forecast minus actual (negative = forecasts too low).

| Model | MAE | vs 4-week average | Forecast ÷ actual units |
|---|---|---|---|
| **TimesFM-3, zero-shot** | **1.016** | **13% better** | 0.73 |
| Ensemble: 0.6 TimesFM-3 + 0.4 Chronos-2 | 1.017 | 13% better | |
| Chronos-2, fine-tuned (04c) | 1.021 | 13% better | 0.67 |
| Chronos-2, zero-shot | 1.026 | 12% better | 0.69 |
| Chronos-2, few-shot (04d) | 1.036 | 12% better | |
| DeepAR | 1.084 | 8% better | 0.61 |
| TimesFM-3 + totals fix (`calbias`) | 1.086 | 7% better | 0.97 |
| LightGBM + prices/holidays | 1.104 | 6% better | 0.93 |
| LightGBM, sales only | 1.114 | 5% better | 0.92 |
| Naive, 4-week average (baseline) | 1.172 | | 0.97 |
| Naive, last week | 1.335 | 14% worse | |

![Test MAE by model](figures/20_test_mae_by_model.png)

- **Why the AI models run low:** they forecast the median (the most typical day). For a product that sells nothing on most days, the median is zero, so occasional sales are missed. LightGBM's Tweedie loss aims for the average instead, so its totals are much closer (93%) at the cost of higher daily error. This is the same choice the M5 winners made, and the reason M5's squared-error metric (WRMSSE) rewards the average while our MAE rewards the median.
- **Sales-weighted MAE** (high-volume products count more): TimesFM-3 2.104, fine-tuned Chronos-2 2.127, Chronos-2 2.157, DeepAR 2.368, 4-week average 2.419.
- **Forecast ranges** (quantile loss, lower is better; share of actual sales inside the 10th to 90th percentile range, target 80%): TimesFM-3 0.401 / 83%; fine-tuned Chronos-2 0.401 / 79.8% (the best-calibrated ranges); Chronos-2 0.404 / 78%; few-shot Chronos-2 0.408 / 58% (ranges too narrow).

### Slow vs fast sellers
Percent less error than the 4-week average, with products split into thirds by sales speed:

| Model | Fast | Medium | Slow |
|---|---|---|---|
| TimesFM-3 | +11.5% | +11.9% | +25.1% |
| Chronos-2 | +10.4% | +11.0% | +25.2% |
| DeepAR | +3.6% | +9.4% | +23.4% |
| LightGBM | +6.6% | +5.8% | +1.9% |
| TimesFM-3 + totals fix | +9.1% | +5.7% | +1.7% |

![Test MAE by sales speed](figures/21_test_mae_by_speed.png)

The large gains on slow sellers are mostly from forecasting zero: slow sellers sell nothing on 82% of days, so a zero forecast scores well while planning no stock. Models that forecast real volume (LightGBM, the totals fix) beat the baseline by only about 2% there. Fast sellers carry errors about 6 times larger, so they drive the dollars, and TimesFM-3 leads there.

### Improving the foundation models
| Approach | Result |
|---|---|
| Prices and holidays (covariates) | No measurable gain for either model (≤0.2%). The covariate runs also carried a small look-ahead in one price feature, so the headline uses the zero-shot runs |
| Few-shot (04d) | Slightly worse than zero-shot in every sales-speed group, including products with under a year of history |
| Fine-tuning (04c) | 0.5% lower error than zero-shot Chronos-2, still behind TimesFM-3; its forecasts run slightly lower (67% of actual units) |
| Ensemble (06) | Weights chosen on earlier windows: 0.6 TimesFM-3, 0.4 Chronos-2, zero for DeepAR and LightGBM. No better than TimesFM-3 alone, because the models make similar mistakes |
| `calmae` (06) | For each category × speed group, the best percentile and zero cutoff. Error moved by 0.002 or less: the median was already the best choice |
| **Totals fix, `calbias` (06)** | For each group, scale the model's average forecast (the mean of its 10th to 90th percentiles) so total units match actual sales on earlier windows. Totals rise from 73% to 97% of actual, at about 7% more daily error. This is the fix that pays off in inventory |

![Calibration before and after](figures/22_calibration_before_after.png)

**Routing gate (our own idea):** products are split into 9 groups (3 categories × 3 sales speeds). On the two validation months, each group is sent to the lowest-error model among those forecasting 90% to 110% of real units (the volume rule); the test month is never used to choose. Ten candidate models; three versions apply the volume rule to slow sellers only, medium + slow, or all groups.

| Version | MAE | Forecast ÷ actual | Safety stock |
|---|---|---|---|
| Gate, slow only | 1.049 | 0.77 | $377,906 |
| Gate, medium + slow | 1.070 | 0.86 | $331,720 |
| Gate, all groups | 1.087 | 0.97 | $294,002 |
| TimesFM-3 + totals fix | 1.086 | 0.97 | $292,338 |

Under the volume rule, the `calbias` versions won every group. The gate ties the simpler totals fix (within $1,664, 0.6%) but doesn't beat it.

### Business impact: safety stock
Safety stock is the extra inventory held so shelves don't run empty when demand beats the forecast. Every model's buffer is sized so that forecast + buffer covers 95% of product-weeks on the two validation months; dollars are then compared at test prices, at the same service level.

| Model | Safety stock | vs 4-week average |
|---|---|---|
| **TimesFM-3 + totals fix** | **$292,338** | **$27,305 less (8.5%)** |
| Chronos-2 + totals fix | $298,567 | $21,075 less |
| LightGBM + prices/holidays | $316,585 | $3,058 less |
| Naive, 4-week average | $319,643 | (baseline) |
| TimesFM-3, zero-shot (uncorrected) | $411,154 | $91,511 more |
| Chronos-2, zero-shot (uncorrected) | $437,175 | $117,532 more |
| Chronos-2, fine-tuned (uncorrected) | $441,633 | $121,990 more |
| DeepAR | $464,915 | $145,272 more |

**The most accurate model isn't the cheapest to stock.** Used as-is, TimesFM-3 runs low and its buffer has to fill the gap. Correcting its totals is what turns accuracy into savings.

### Limitations
- California only (4 of M5's 10 stores) and one test window.
- The test month was harder to predict for every model: buffers sized for 95% on validation covered about 86% of test weeks, for all models alike, so the comparison is fair but absolute coverage falls short.
- MAE, not M5's official WRMSSE, so our scores aren't comparable to the M5 leaderboard.

### Future work
- Extend to all 10 stores and score with M5's official metric (WRMSSE).
- Forecast the average instead of the median for slow sellers inside the model, instead of correcting it afterwards.

## Pretrained models (not built by us)
- **Chronos-2** (Amazon): `amazon/chronos-2` on Hugging Face, via `chronos-forecasting` 2.3.2 (Apache 2.0)
- **TimesFM-3** (Google): `google/timesfm-3.0-pytorch` on Hugging Face, via `timesfm` 3.0.2 (code Apache 2.0; weights under Google's TimesFM non-commercial license)

Both are downloaded at run time. They are used as-is (zero-shot and few-shot) or with our post-processing. The one exception is 04c, where we fine-tuned Chronos-2 on our data with LoRA; the original weights are not modified or redistributed.

## Code reuse and LLM use
See [`REUSE_LOG.md`](REUSE_LOG.md).
