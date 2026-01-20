# Project Notes

## Context
- Research project in Stefan Hell's Core Group at MPI for Multidisciplinary Sciences
- Building on minflux-ml-acceleration (XGBoost model for MINFLUX distance estimation)
- Will receive real experimental data from Hell Lab

## What We Did (v1)
- XGBoost model: 3.2 nm RMSE, 0.2 ms inference
- 15 features: photon ratios (6), beam positions (6), modulation depth (2), log total photons (1)
- Trained on simulated data from Hensel et al. Nature Physics 2024
- MAPIE for uncertainty quantification (90% confidence intervals)
- Known issue: systematic bias at boundaries (+0.8 nm at 15nm, -2.6 nm at 30nm)

---

## TODO: Step by Step

### Phase 1: Fundamentals

#### 1.1 Read MINFLUX Papers
- [ ] Balzarotti et al. Science 2017 (original MINFLUX paper)
  - Understand the likelihood function
  - How is MLE implemented?
  - What are the theoretical limits (CRB)?
- [ ] Hensel et al. Nature Physics 2024 (our data source)
  - How is the simulation done?
  - What parameters are used?
  - How do they do the distance estimation?

#### 1.2 Build Own MINFLUX Simulation
- [ ] Understand Hensel simulation code in `v1/lib/simulation/`
- [ ] Write own minimal simulation from scratch
  - Donut PSF model
  - 6-point scan pattern
  - Poisson photon statistics
- [ ] Validate: compare output to Hensel simulation
- [ ] Generate data for arbitrary distances (not just 15/20/30 nm)

#### 1.3 Implement MLE
- [ ] Write MLE estimator for MINFLUX position
  - Likelihood function: product of Poisson probabilities
  - Optimization: scipy.optimize.minimize or gradient descent
- [ ] Time the MLE implementation fairly
  - Multiple runs, average time
  - Compare: our MLE vs literature estimates (1-10 ms)
- [ ] Compare MLE accuracy to XGBoost accuracy

---

### Phase 2: Model Improvements

#### 2.1 Fix Boundary Bias
- [ ] Analyze why bias occurs (regression to mean)
- [ ] Try solutions:
  - Quantile regression instead of mean regression
  - Bias correction layer (post-hoc calibration)
  - Train on wider distance range and crop
  - Loss function that penalizes bias more

#### 2.2 Better Features
- [ ] Feature importance analysis (which features matter most?)
- [ ] Try new features:
  - Ratios between adjacent positions (X+/X-, Y+/Y-)
  - Fisher Information estimate
  - Second-order statistics
- [ ] Feature selection: remove redundant features

#### 2.3 Uncertainty Calibration
- [ ] Check current MAPIE calibration (is 90% CI actually 90%?)
- [ ] Calibration plot: predicted vs actual coverage
- [ ] If miscalibrated: apply isotonic regression or Platt scaling
- [ ] Distance-dependent uncertainty (larger uncertainty at boundaries?)

#### 2.4 Try Other Models (optional)
- [ ] Neural network (MLP)
- [ ] Gaussian Process (for built-in uncertainty)
- [ ] Compare: accuracy vs inference time trade-off

---

### Phase 3: Bayesian Comparison

#### 3.1 Read Bayesian MINFLUX Paper
- [ ] Schultze et al. paper in `v1/original_paper/schultze_et_al/`
- [ ] Understand Bayesian approach
  - Prior distribution
  - Posterior computation
  - How do they get uncertainty?

#### 3.2 Implement or Use Bayesian MINFLUX
- [ ] Check if code is available
- [ ] If not: implement basic version
- [ ] Compare on same test data:
  - Accuracy (RMSE)
  - Inference time
  - Uncertainty quality (calibration)

#### 3.3 Write Comparison
- [ ] Table: ML vs MLE vs Bayesian
- [ ] When to use which method?

---

### Phase 4: Experimental Validation

#### 4.1 Prepare for Real Data
- [ ] Understand Hell Lab data format
- [ ] Write data loader
- [ ] Check: are features the same as simulation?

#### 4.2 Test on Experimental Data
- [ ] Run XGBoost on real data
- [ ] Compare to MLE results from Hell Lab
- [ ] Analyze failures: where does ML fail?

#### 4.3 Retrain if Needed
- [ ] If sim-to-real gap too large: fine-tune on real data
- [ ] Domain adaptation techniques?

---

## Key Physics Concepts

### MINFLUX Principle
- Donut beam with intensity minimum at center
- 6 scan positions: X-, X0, X+, Y-, Y0, Y+
- Less signal = closer to minimum = better localization

### Modulation Depth
```
mod_x = n_X- + n_X+ - 2*n_X0
mod_y = n_Y- + n_Y+ - 2*n_Y0
```
High modulation = molecule off-center = high Fisher Information

### Cramér-Rao Bound
σ ∝ L/√N (theoretical precision limit)
- L = scan range
- N = total photons

## Timeline
- Working at MPINAT over Easter (March/April 2026)
- Experimental data expected then
