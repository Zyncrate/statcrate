# StatCrate

**Statistics that show its work.**

StatCrate is an open-source statistical computing engine and desktop workspace built by [Zyncrate](https://github.com/Zyncrate) as an alternative to tools such as Minitab, JASP, and R.

> **Status: early development.** There is no public release yet. Features below describe the target v1.0 scope.

## Why StatCrate

* **Assumptions first.** Checks for autocorrelation, non-normality, collinearity, and unequal variances before reporting headline results.

* **No hidden defaults.** Discloses estimators, degrees-of-freedom conventions, and test variants alongside every output.

* **Reproducible.** Records methods, RNG seeds, and a SHA-256 checksum of the input data in a run manifest.

* **Headless and GUI.** Designed to run both as a Python/C++ library (for scripts and notebooks) and as a desktop interface.

* **Built for speed.** A C++20 numerical core handles heavy linear algebra and reductions, with Python for orchestration and UI.

## Planned features

| Area | Scope | 
| ----- | ----- | 
| Descriptive statistics | Moments, robust summaries, missing-value and tie checks | 
| Statistical process control | I-MR, X̄-R, and EWMA charts; run-rule diagnostics | 
| Process capability | Cp, Cpk, Pp, Ppk with confidence intervals | 
| Modelling and testing | OLS regression, ANOVA, Welch's t-test, Mann-Whitney U | 
| Resampling and DOE | Bootstrap intervals, full and fractional factorial designs | 

## How it works

1. Import tabular data (CSV and XLSX planned first; columnar formats like Parquet as optional I/O)

2. Run pre-flight assumption checks

3. Select and disclose estimators

4. Compute in the C++20 core

5. Inspect diagnostics and residuals

6. Export results with an audit manifest

## Technology

C++20 · Python 3.11+ · Eigen · nanobind · CMake · PySide6

## Roadmap

* \[ \] **Phase 1:** C++20 core, `nanobind` bridge, and basic test harness

* \[ \] **Phase 2:** SPC charts, capability indices, and assumption gates

* \[ \] **Phase 3:** Regression, ANOVA, and reproducible audit manifests

* \[ \] **Phase 4:** Parallel resampling, NIST StRD validation, and benchmarks

## Accuracy

Numerical kernels will be validated against NIST Statistical Reference Datasets (StRD) and cross-checked against SciPy. Benchmark scripts and results will be published as milestones land.

## Contributing

StatCrate is currently maintained as a solo project. Bug reports and design discussions are welcome via [GitHub Issues](https://github.com/Zyncrate/statcrate/issues); please open an issue before submitting a pull request.

## License

StatCrate is licensed under the [Apache License 2.0](LICENSE). See the [NOTICE](NOTICE) file for copyright and attribution details.

StatCrate is an independent project and is not affiliated with or endorsed by the makers of Minitab, JASP, or R.