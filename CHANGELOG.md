# Changelog

All notable changes to LMomFit are documented here. The project follows
[semantic versioning](https://semver.org/).

## [1.0.0] — 2026-08-19

First release of LMomFit.

### Features

- **Guarded fitting in one call.** `fit_best` identifies a candidate
  family from the L-moment ratio diagram, estimates its parameters in
  closed form, and walks past any family whose estimator is undefined
  for the sample, recording what it skipped and why. Unattended fitting
  inside a batch job or optimisation loop cannot fail silently.
- **Result objects.** `fit_best` returns an `LMomentFit` with documented
  attributes (`.distribution`, `.parameters`, `.parameters_dict`,
  `.l_moments`, `.rank`, `.used_fallback`, `.skipped`, `.ranking`) and
  methods: `.pdf/.cdf/.sf/.ppf/.rvs/.interval/.frozen()` to evaluate the
  fitted distribution, `.js_div/.kl_div/.ks_stat/.ks_test()` to score
  it, `.summary()` to describe it and `.plot()` to draw it.
  `identify_dist`, `identify_dist_bootstrap` and `parameter_identify`
  likewise return `IdentificationResult`, `BootstrapIdentification` and
  `CandidateFits`. All support mapping access as well as attributes.
- **Uncertainty-aware identification.** `identify_dist_bootstrap`
  resamples, re-identifies on each resample, and reports family
  selection frequencies with percentile intervals for `(t3, t4)` and a
  clear/ambiguous flag — a candidate set rather than a single family a
  scarce sample cannot justify.
- **Binning-free goodness of fit.** `ks_stat`/`ks_test` in Python,
  `KSStat.m` in MATLAB and Octave, alongside the Jensen–Shannon and
  Kullback–Leibler divergences. Because it needs no bins, it can confirm
  that a divergence comparison is not an artefact of the chosen bins.
- **No toolbox or package dependency.** `luq_dist.m` supplies
  closed-form density, distribution and quantile functions for all ten
  families, so the MATLAB Statistics and Machine Learning Toolbox is not
  required and the sources run unmodified under GNU Octave.
- **Octave package** under `octave/`, built from the shared `.m` sources
  by `octave/build_octave_package.py`. Installs with
  `pkg install octave/lmomfit-1.0.0.tar.gz`.
- **Parallel implementations.** MATLAB and Python expose the same
  functions under the same conventions, differing only in
  capitalisation.

### Supported families

`uniform`, `normal`, `exponential`, `gumbel`, `logistic`,
`generalized extreme value`, `generalized pareto`, `lognormal`, `gamma`.
The three-parameter Weibull is supported when named explicitly, but is
deliberately excluded from automatic identification because its
ratio-diagram curve passes through other families' loci.

### Verified

- 63 Python tests pass.
- 22 MATLAB tests pass under R2026a.
- All 55 checks in `tests/octave_verify.m` pass under **GNU Octave
  11.3.0 with no packages loaded**, including a machine-precision
  equivalence check against stored Python reference cases.
- The Octave package installs, loads, and runs the full pipeline in a
  session where `norminv`, `normcdf`, `gevcdf`, `gppdf`, `wblpdf` and
  `fitdist` are all undefined.
- MATLAB and Python agree to within 1e-8 on the shared reference cases,
  and the Python implementation agrees with R's `lmom` to machine
  precision on the families where the closed forms coincide.

### Predecessor

LMomFit succeeds the author's earlier **L-UQ** toolbox, which is
archived at <https://github.com/DeepanJayaraman/L-UQ> and whose release
history is recorded there. The name changed to describe what the
software does — fit distributions using L-moments — rather than the
uncertainty-quantification framing of the earlier releases. Code written
against L-UQ needs its import updated:

```python
from lmoments_uq import fit_best      # L-UQ
from lmomfit import fit_best          # LMomFit
```

The PyPI distribution is `lmomfit`; the former `lmoments-uq` project is
deprecated and archived.

### Method background

> Jayaraman D, Ramu P. L-moments-based uncertainty quantification for
> scarce samples including extremes. *Structural and Multidisciplinary
> Optimization*. 2021;64(2):505–539.
> <https://doi.org/10.1007/s00158-021-02930-2>
