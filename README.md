# MINFLUX ML Acceleration - Extended

Machine Learning for MINFLUX Distance Estimation - Extended version with experimental validation.

**Author:** Luca J. Bolz
**Affiliation:** MPI for Multidisciplinary Sciences (Hell Lab) / Kiel University
**Based on:** [minflux-ml-acceleration](../multiflux-release-main) (v1.0)

---

## Project Goals

1. **MLE Implementation** - Implement MLE for fair speed comparison
2. **Own MINFLUX Simulation** - Generate training data for arbitrary distances
3. **Model Improvements** - Fix bias, improve uncertainty calibration
4. **Bayesian Comparison** - Compare with Bayesian MINFLUX approach
5. **Experimental Validation** - Validate on real MINFLUX data from Hell Lab

---

## Project Structure

```
minflux-ml-acceleration-extended/
├── README.md
├── ROADMAP.md                 # Detailed task tracking
├── src/
│   ├── mle_estimator.py       # MLE implementation
│   ├── minflux_simulator.py   # Own MINFLUX simulation
│   ├── model_v2.py            # Improved XGBoost model
│   └── uncertainty.py         # Uncertainty calibration
├── comparison/
│   ├── bayesian_minflux.py    # Bayesian MINFLUX implementation
│   └── benchmark.py           # Fair comparison benchmarks
├── experiments/
│   └── experimental_data/     # Real data from Hell Lab (when available)
├── notebooks/
│   └── analysis.ipynb         # Exploration and visualization
└── papers/
    └── notes.md               # Paper summaries and notes
```

---

## Timeline

- **Week 1:** Papers + MLE implementation
- **Week 2:** Own simulation + start model improvements
- **Week 3:** Uncertainty calibration + Bayesian comparison
- **Week 4:** Polish + prepare for experimental data

**Next meeting with Prof. Hell:** ~February 2026

---

## References

- Balzarotti et al. 2017 - Original MINFLUX
- Hensel et al. 2024 - Simulation data source
- Bayesian MINFLUX paper (TBD)

---

## Link to v1

The original XGBoost model is in: `../multiflux-release-main/`
