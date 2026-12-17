# Master Checklist

Last updated: **Wed Dec 16, 2026**. Tick items as they finish. Details for each finished item are in `docs/PROJECT_LOG.md`.

## Status at a glance (Dec 16: project complete)

**Where we are:** the project is complete. All models were run and officially scored (Nov 21, plus the fine-tuned Chronos-2 on Nov 24), the presentation was given, the blog is published (Minji, [minjikim.space/writing/walmart-demand](https://minjikim.space/writing/walmart-demand/)), and the final submission and peer evaluations are done on Canvas. The README now has the full results.

**Final results:** TimesFM-3 zero-shot is the most accurate model (test MAE 1.016, 13% better than the 4-week-average baseline). Every AI model forecasts too low (61% to 73% of actual units). Used as-is, TimesFM-3 needs $91,511 more safety stock than the baseline; with the totals fix (`calbias`) it needs $27,305 less (8.5%) at the same service level. The routing gate tied the totals fix but didn't beat it.

| | What | Who | When |
|---|---|---|---|
| ✅ Done | Data prep, baselines | Minji | Oct 21, Nov 6 |
| ✅ Done | Chronos-2 and TimesFM-3 full runs | Max, Prateek | Nov 3, Nov 10 |
| ✅ Done | DeepAR full run, 7 windows | James | Nov 13 |
| ✅ Done | LightGBM sales-only (`lgbm`) and with prices/holidays (`lgbm_cov`), 7 windows each | Elena; Prateek ran `lgbm_cov` | Nov 19 |
| ✅ Done | 06 ready with every ensemble (+ DeepAR, + LightGBM), fair safety-stock comparison, leak fix, range score | Claude | Nov 18–19 |
| ✅ Done | **Final run: 06, then 05** (20 models scored). Headline: TimesFM-3 13% more accurate than baseline; with the totals correction it needs $27k (8.5%) less safety stock at the same service level | Max | Nov 21 |
| ✅ Done | Few-shot Chronos-2 (`04d`) scored: slightly worse than zero-shot (1.036 vs 1.026). Notebook saved (worse for every group, incl. new products) | Max | Nov 21 |
| ✅ Done | Fine-tuned Chronos-2 (`04c`): 0.5% lower error than zero-shot, still behind TimesFM-3; 05 re-run for the official row | Max | Nov 24 |
| ✅ Done | Final results table and charts (figures 20 to 22); README results section; docs updated | Max; Prateek (README, Dec 16) | Nov 21; Dec 16 |
| ✅ Done | **Results freeze** (fine-tuned Chronos-2 added Nov 24 as a post-freeze add-on; no other number changed) | everyone | Nov 21 |
| ✅ Done | Routing gate (our own post-processing idea): ties the totals fix, doesn't beat it | Minji | before the presentation |
| ✅ Done | Slides (22) and in-class presentation | everyone | late Nov / early Dec |
| ✅ Done | Blog published (Minji); repo public; blog, repo link and reuse/LLM statement submitted on Canvas; peer evaluations | team | by Mon Dec 7 |
| ✅ Done | README results section and reuse-log rows for the local runs | Prateek | Dec 16 |

**Open decisions:**
1. ~~Who writes the results and business-impact section?~~ **Settled:** Prateek presented the results and business impact (slides 17 to 22); Minji wrote the blog.
2. **Hybrid model:** still wanted, and who builds it? Without it, LightGBM's role is its own score plus the ensemble.
3. ~~Slow sellers → LightGBM?~~ **Settled: no.** LightGBM's better totals don't beat corrected TimesFM-3 on safety stock ($317k vs $292k).
4. ~~Rehearsal time.~~ Presentation given.

## How the notebooks connect
```
01 data prep ─► 02a baselines ─┐
               02 LightGBM ────┤   (lgbm + lgbm_cov)
               03 DeepAR ──────┤
               04a Chronos-2 ──┤   (+ 04c fine-tuned, 04d few-shot)──► forecast files in Drive data/forecasts/
               04b TimesFM-3 ──┘           │
                                           ▼
                    06 post-processing (calibration + ensembles) ──► more forecast files
                                           │
                                           ▼
                    05 evaluation: scores every file ──► results tables, charts, safety-stock $
```
06 must run **before** 05, so 05 scores the calibrated and ensemble forecasts too.

---

## Finish plan (agreed order, from Nov 13; updated Nov 15)

### Phase 1 · Finish the forecasts (by Wed Nov 18)
1. [x] Upload the 14 `timesfm3_*.parquet` files to Drive `data/forecasts/` (Prateek, Nov 14)
2. [x] Run `05_evaluation` on what exists → first official results table (Max, Nov 13: baselines + Chronos-2)
3. [x] Name the LightGBM owner: **Elena** (Nov 15)
4. [x] LightGBM: sales-only ✅ (Nov 19, Elena), +prices/holidays ✅ (Nov 19, Prateek), all 7 windows each, saved in the shared file format
5. [x] DeepAR full run **including the 4 backtest windows** (James, Nov 13; ran on CPU, ~10 min per window). Notebook: `notebooks/03_deepar_fullCA_with_backtests.ipynb`

### Phase 2 · Beyond zero-shot (by Fri Nov 20; final run Fri)
6. [x] Claude writes `06_post_processing`: calibration + Chronos-2/TimesFM-3 ensemble (Nov 13)
6a. [x] Claude adds the **3-model ensemble (Chronos-2 + TimesFM-3 + DeepAR)** to 06 and makes it read DeepAR's file names (Nov 15)
6b. [x] Run `06_post_processing`, then re-run `05_evaluation` on the real forecasts (Max, Nov 18): 15 models scored
6d. [x] Safety-stock method fixed in 05 (bias-adjusted, all models held to 95% coverage) and slow-seller fix for `calbias` in 06 (Claude, Nov 18)
6e. [x] Few-shot Chronos-2 (scored Nov 21: MAE 1.036, slightly worse than zero-shot) (`04d`, in-context, no training): smoke test, full run (Max; timeboxed to Sat Nov 21)
6f. [x] Leak fix: 06 uses zero-shot runs (price_ratio look-ahead in covariate runs); quantile-loss score added to 05 (Claude, Nov 19)
6g. [x] Price ratios from past prices only in LightGBM (`price_ratio_28`, Elena, Nov 19)
6c. [x] Fine-tune Chronos-2 (Nov 24: test MAE 1.021 vs 1.026 zero-shot) (`04c`): smoke test, full run, then 05 scores it (Max; timeboxed to Sat Nov 21)
7. [x] Interpret calibration results: totals fix lifts totals from ~70% to 97% at ~7% more daily error; `calmae` moves error by ≤0.002 (James, slide 14; blog)
8. [ ] Hybrid model: LightGBM learns the foundation models' errors (**open: still wanted? who builds it?**)
9. [x] Add LightGBM to the ensemble (`ens_lgbm`, Claude, Nov 19); runs in Max's final 06
10. [x] Final run: 06, then 05, with every model → final results table + safety-stock $ (Max, Nov 21)

### Phase 3 · Freeze and write (by Sun Nov 22)
11. [x] Results freeze: no more model changes (Nov 21; fine-tuned Chronos-2 added Nov 24, no other number changed)
12. [x] Blog written and published (Minji): [minjikim.space/writing/walmart-demand](https://minjikim.space/writing/walmart-demand/)

### Phase 4 · Present (week of Nov 23)
13. [x] Slides (22): James 5, 6, 13, 14; Max 7, 8, 11, 12; Minji 9, 10, 15, 16; Elena 13; Prateek 17 to 22 (results, business impact, conclusion)
14. [ ] Timed rehearsal before Thanksgiving (Nov 26): 15 min + 3 min Q&A
15. [x] Presentation given

### Phase 5 · Submit (by Mon Dec 7)
16. [x] Blog assembled (Minji); README results filled in (Prateek, Dec 16). Not done: `requirements.txt` versions not pinned (key versions are listed in the README)
17. [x] Reuse/LLM statement from `REUSE_LOG.md` (submitted on Canvas)
18. [x] Repo public; submission on Canvas done
19. [x] Everyone does the peer evaluation

---

## Deadlines
- [x] Fri Oct 23: outline submitted (3.8/4)
- [x] **Sun Nov 8:** full-California runs + first results table (done late: first table Nov 13)
- [x] **Sun Nov 15:** all final forecasts in Drive, including post-processed versions (done late: all in by Nov 21)
- [x] **Sun Nov 22:** results freeze (Nov 21)
- [x] **Week of Nov 23:** slides
- [x] **Late Nov / early Dec:** in-class presentation
- [x] **Mon Dec 7, midnight:** blog + repo link + reuse/LLM statement on Canvas
- [x] **Mon Dec 7:** everyone does the peer evaluation on Canvas

## Setup
- [x] Drive folder `AML_Term_Project` created and shared (editors)
- [x] GitHub repo created, teammates invited
- [x] README, TEAM, PROJECT_LOG, REUSE_LOG in the repo
- [x] Roles updated to who is actually doing what (`docs/TEAM.md`, Nov 15)
- [ ] Confirm all 4 teammates accepted the GitHub invite and added the Drive shortcut
- [ ] Set a standing weekly check-in time
- [ ] Delete the stray `04a_chronos2.ipynb` from the F1-explainer repo (public)

## Data
- [x] 01 data prep: 12,196 CA series, windows, sales-speed groups, EDA charts

## Models
| Done | Notebook | Owner | Status |
|---|---|---|---|
| [x] | 02a seasonal naive baselines (snaive + 4-week weekday average), full CA | Minji | Nov 6 |
| [x] | 02 winner-style LightGBM (sales-only and +prices/holidays), 7 windows | **Elena** (`lgbm_cov` run by Prateek) | Nov 19 |
| [x] | 03 DeepAR: smoke test (100 products, CPU, 3 windows) | James | Nov 6 |
| [x] | 03 DeepAR: full CA run, all 7 windows (CPU, ~70 min) | James | Nov 13 |
| [x] | 04a Chronos-2: smoke test | Max | Oct 28 |
| [x] | 04a Chronos-2: full California run | Max | Nov 3 |
| [x] | 04b TimesFM-3: smoke test | Max | Nov 3 |
| [x] | 04b TimesFM-3: full California run (Prateek's local RTX 4070, 58 min) | Prateek runs for Max | Nov 10; files in Drive Nov 14 |
| [x] | 04d Chronos-2 few-shot (in-context, 100 related products per batch), val_1/val_2/test. **Timeboxed to Sat Nov 21** | Max (Claude wrote, Nov 19) | Nov 21: MAE 1.036, slightly worse than zero-shot |
| [x] | 04c Chronos-2 fine-tuned (LoRA), val_1/val_2/test: smoke test, then full run. **Timeboxed: drop to future work if not done by Sat Nov 21** | Max (Claude wrote, Nov 18) | Nov 24: MAE 1.021, 0.5% better than zero-shot |

## Evaluation and post-processing
- [x] 05 scoring notebook written (MAE, sales-weighted MAE, bias, by category/speed, safety-stock $ + coverage check), Nov 10
- [x] Run 05 on the real forecasts (Max, Nov 13: baselines + Chronos-2)
- [x] Calibration written in 06: `calmae` (per-group percentile + zero cutoff) and `calbias` (per-group scale so totals match), rolling origin | Claude, Nov 13
- [x] Foundation-model ensemble in 06 (`ens_fm`, `ens_fm_calmae`) | Claude, Nov 13
- [x] 3-model ensemble in 06 (`ens_3`, `ens_3_calbias`: Chronos-2 + TimesFM-3 + DeepAR) | Claude, Nov 15
- [x] Run 06, then re-run 05 on real data (Max, Nov 18: 15 models)
- [x] Fair safety-stock method, slow-seller fix, leak fix, quantile loss | Claude, Nov 18–19
- [x] LightGBM ensemble in 06 (`ens_lgbm`, `ens_lgbm_calbias`) | Claude, Nov 19
- [x] Final run: 06, then 05, with every model | Max, Nov 21
- [x] Interpret calibration + ensemble results | James (slide 14), blog
- [ ] Hybrid model (LightGBM learns the foundation models' errors) | open: still wanted? who builds it?
- [x] Route products to the model that suits them: settled by Minji's routing gate (9 groups, volume rule): ties the totals fix ($294,002 vs $292,338), doesn't beat it. The gate's code is not in this repo
- [x] Safety-stock dollars per model, final (95% service) | final 05 run, Nov 21
- [x] Few-shot (`04d`, Nov 21) and fine-tuned (`04c`, Nov 24) Chronos-2 | Max
- [ ] Confidence ranges for the top models (are they statistically tied?) | Claude, Sat Nov 21

## Write-up and presentation
- [ ] M5 top-solutions summary (related work) | Minji
- [x] Blog written and published | Minji
- [x] Slides: 2–3 per person; takeaways, limitations, future-work slides
- [x] Presentation given
- [ ] Timed rehearsal (15 min + 3 min Q&A)
- [x] Reuse/LLM statement submitted on Canvas
- [x] Repo README "Results" section filled in (Prateek, Dec 16)
- [ ] `requirements.txt` versions pinned

## Final findings (official 05 runs, Nov 21 and Nov 24)
Full tables are in the README's Results section.
- **Accuracy:** TimesFM-3 zero-shot is best (test MAE 1.016, 13% better than the 4-week average 1.172), best in every category and sales-speed group. Chronos-2 1.026 (zero-shot), 1.021 (fine-tuned), 1.036 (few-shot); DeepAR 1.084; LightGBM 1.104 (with prices/holidays), 1.114 (sales only)
- **Volume:** every AI model forecasts too low: TimesFM-3 73% of actual units, Chronos-2 69%, fine-tuned Chronos-2 67%, DeepAR 61%; LightGBM 93%; the 4-week average and the totals fix 97%
- **Slow sellers:** the AI models' ~25% gain over the baseline comes mostly from forecasting zero (slow sellers sell nothing on 82% of days); models that forecast real volume gain only ~2% there
- **Improving the foundation models:** prices/holidays ≤0.2%; few-shot slightly worse; fine-tuning 0.5% better; ensembles and `calmae` no better than TimesFM-3 alone
- **Safety stock (95% of validation weeks covered):** 4-week average $319,643; TimesFM-3 as-is $411,154 ($91,511 more); TimesFM-3 + totals fix $292,338 ($27,305 less, 8.5%); routing gate (all groups) $294,002
- **Limitations:** California only, one test window; the test month was harder for every model, so buffers sized for 95% covered about 86% of test weeks
