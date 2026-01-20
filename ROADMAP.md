# MINFLUX ML v2 - Roadmap

**Timeline:** 1 month until next meeting with Prof. Hell
**Goal:** Impress with real progress, prepare for experimental data

---

## Phase 1: Theory & Foundation (Week 1)

### Papers to Read
- [ ] Balzarotti et al. 2017 - Original MINFLUX paper
- [ ] Gwosch et al. 2020 - MINFLUX nanoscopy
- [ ] Hensel et al. 2024 - Data source (Nature Physics)
- [ ] Bayesian MINFLUX paper (find and read)

### Key Concepts to Master
- [ ] Iterative MINFLUX (L gets smaller)
- [ ] 3D MINFLUX (z-donut)
- [ ] Fisher Information in MINFLUX context
- [ ] Cramér-Rao bound derivation

---

## Phase 2: MLE Implementation (Week 1-2)

### Tasks
- [ ] Understand MINFLUX likelihood function from papers
- [ ] Implement donut PSF model
- [ ] Implement negative log-likelihood
- [ ] Implement MLE optimizer (scipy.minimize)
- [ ] Benchmark timing on same hardware as XGBoost
- [ ] Compare accuracy: MLE vs XGBoost on same test data
- [ ] Document results

### Deliverable
`src/mle_estimator.py` - Working MLE implementation with timing benchmarks

### Success Criteria
- Can answer Hell's question: "How long does YOUR MLE take?"
- Fair comparison: same data, same hardware

---

## Phase 3: Own MINFLUX Simulation (Week 2-3)

### Tasks
- [ ] Study Hensel et al. simulation approach
- [ ] Implement donut PSF intensity profile
- [ ] Implement photon generation (Poisson statistics)
- [ ] Generate data for arbitrary distances (5-50nm, not just 15/20/30)
- [ ] Generate data for different photon budgets (50-500 photons)
- [ ] Validate: compare statistics with Hensel's data
- [ ] Add background noise option
- [ ] Add blinking/bleaching option (advanced)

### Deliverable
`src/minflux_simulator.py` - Flexible MINFLUX data simulator

### Success Criteria
- Can generate realistic MINFLUX data
- Statistics match Hensel et al.
- Can train new models on own data

---

## Phase 4: Model Improvements (Week 3)

### Bias Correction
- [ ] Quantify bias at boundaries (15nm: +0.8nm, 30nm: -2.6nm)
- [ ] Try post-hoc calibration (isotonic regression)
- [ ] Try quantile regression loss
- [ ] Try training with more boundary samples
- [ ] Compare approaches, pick best

### Uncertainty Calibration
- [ ] Create calibration plot (predicted CI coverage vs actual)
- [ ] Is MAPIE well-calibrated? Measure coverage at 90%
- [ ] Try Quantile Regression for native uncertainty
- [ ] Try conformalized quantile regression
- [ ] Implement adaptive CI based on log(N_total)

### Deliverable
- `src/model_v2.py` - Improved model
- `src/uncertainty.py` - Calibrated uncertainty estimation

### Success Criteria
- Bias reduced by >50%
- 90% CI actually covers 90% of true values

---

## Phase 5: Bayesian MINFLUX Comparison (Week 3-4)

### Tasks
- [ ] Find Bayesian MINFLUX paper
- [ ] Understand their approach (prior, likelihood, posterior)
- [ ] Find their code or implement from paper
- [ ] Run on same test data as XGBoost
- [ ] Fair comparison metrics:
  - Speed (inference time per sample)
  - Accuracy (RMSE, MAE, bias per distance)
  - Uncertainty calibration (coverage)
  - Robustness to low photon counts

### Deliverable
`comparison/benchmark.py` - Fair comparison script
`comparison/results.md` - Comparison report

### Success Criteria
- Can clearly state: "XGBoost is Xms, Bayesian is Yms"
- Understand trade-offs between approaches

---

## Phase 6: Experimental Data (When Available)

### Tasks
- [ ] Get data format specification from Hell Lab
- [ ] Write data loader for their format
- [ ] Test current model (zero-shot performance)
- [ ] Analyze domain shift (simulation vs real)
- [ ] Fine-tune or retrain if needed
- [ ] Compare with their MLE results
- [ ] Document findings

### Deliverable
`experiments/experimental_validation.py`

### Success Criteria
- Model works on real data
- Performance documented

---

## Progress Log

### 2026-01-20
- Created v2 repository
- Roadmap written
- Ready to start Phase 1

---

## Questions for Next Meeting

1. "I implemented MLE myself - it takes Xms on my hardware, XGBoost takes 0.2ms"
2. "I built my own MINFLUX simulator and validated it against Hensel's data"
3. "I compared with Bayesian MINFLUX - here are the trade-offs"
4. "I fixed the bias problem - now only X nm instead of 2.6nm at 30nm"
5. "My uncertainty estimates are now calibrated - 90% CI actually covers 90%"
6. "Ready for experimental data - what format should I expect?"
