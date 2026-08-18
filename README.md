# Transparent Surface Solar Radiation Model Validation

This repository documents a step-by-step validation and calibration of a compact model for hourly surface downward shortwave radiation. The model combines an EPA clear-sky radiation estimate derived from solar geometry with a Kasten–Czeplak-type cloud attenuation function.

The project was designed as an interpretable alternative for settings where time, location, and total cloud fraction are available but downward shortwave radiation is not. ERA5 surface solar radiation downwards (SSRD) is used as a gridded comparison benchmark—not as observational ground truth.

## Headline results

| Development step | Evaluation design | RMSE before | RMSE after | Reduction |
|---|---|---:|---:|---:|
| Hourly cloud timing | January 1995, common daylight samples | 192.88 | 188.63 W m⁻² | 2.20% |
| Seasonal clear-sky scale | 1995 leave-one-month-out, low-cloud proxy | 40.28 | 26.69 W m⁻² | 33.74% |
| Calibrated cloud response | 1995 leave-one-quarter-out, cloudy samples | 190.90 | 107.42 W m⁻² | 43.73% |
| Frozen external evaluation | Following year, cloudy samples, no refitting | 192.16 | 108.60 W m⁻² | 43.49% |

These percentages describe different subsets and validation stages and must not be added together.

The final development-year candidate is

$$
\widehat R=
R_{\mathrm{EPA}}(A_o)
\left[1.038994+0.045024\cos\theta-0.001285\sin\theta\right]
\left(1-0.353089C^{1.359782}\right),
$$

for midpoint solar altitude $A_o>0^\circ$, with $\widehat R=0$ at night, $\theta=2\pi(J-1)/N_y$, and interval-proxy cloud fraction $C$.

## Investigation flow

1. Establish an hourly ERA5 SSRD benchmark and reproduce the EPA clear-sky calculation.
2. Align the accumulated radiation interval with midpoint solar geometry and compare two cloud-timing conventions.
3. Isolate low-cloud samples and test a constant through-origin clear-sky scale.
4. Replace the constant with a three-parameter first-harmonic seasonal scale, evaluated by leave-one-month-out validation.
5. Hold the selected clear-sky structure fixed and compare published, magnitude-only, and magnitude-plus-curvature cloud models using leave-one-quarter-out validation.
6. Freeze the selected coefficients and evaluate them on the following year without refitting.

This sequence keeps timing error, clear-sky magnitude error, and cloud attenuation error distinguishable.

## Repository contents

```text
.
├── README.md
├── PUBLICATION_CHECKLIST.md
├── requirements.txt
├── data/
│   └── README.md
├── docs/
│   ├── methodology.pdf
│   ├── methodology.tex
│   └── solar_radiation_model_validation.pptx
└── notebooks/
    ├── 01_initial_january_benchmark.ipynb
    ├── 02_timing_and_daily_diagnostics.ipynb
    ├── 03_constant_clear_sky_scale_1995.ipynb
    ├── 04_seasonal_clear_sky_scale_1995.ipynb
    ├── 05_cloud_coefficient_calibration_1995.ipynb
    └── 06_frozen_external_validation_1996.ipynb
```

The LaTeX note and its compiled PDF are the detailed methodology record. The presentation provides the shorter problem–diagnosis–improvement narrative. The notebooks retain executed tables and figures so each modelling decision can be audited chronologically.

## Methods in brief

ERA5 SSRD is accumulated energy in J m⁻² and is converted to hourly mean flux by dividing a one-hour accumulation by 3600 s. Solar geometry is evaluated at the midpoint of that accumulation. Total cloud fraction is represented over the same interval by the mean of the two bounding hourly values.

A low-cloud subset, defined operationally as interval cloud fraction below 0.05, is used to diagnose clear-sky magnitude. The seasonal scale is ordinary multiple linear regression with deterministic Fourier features. Cloud parameters are fitted by constrained least squares. Calendar-based holdouts are used instead of random row splitting to reduce leakage between strongly related space–time samples.

## Reproducing the notebooks

Create and activate an environment, then install the listed packages:

```bash
python -m venv .venv
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Download the required ERA5 fields separately and update each notebook's configuration cell or set the `SOLAR_RADIATION_DATA` environment variable. The public notebooks use generic path placeholders and do not include the original data or generated output directories.

To render the methodology note with a configured LaTeX distribution, run:

```bash
latexmk -cd -pdf docs/methodology.tex
```

## Interpretation boundaries

The fitted coefficients are calibration parameters relative to ERA5 for the evaluated domain and period. They are not universal atmospheric constants. Total cloud fraction cannot represent cloud optical depth, phase, height, overlap, aerosols, water vapour, or the direct–diffuse split. The low-cloud mask is a proxy rather than an independent clear-sky observation, and two years do not establish long-term stationarity.

## Skills demonstrated

This project demonstrates scientific Python, large gridded-data processing, solar geometry, interpretable regression, bounded nonlinear optimisation, leakage-aware time-block validation, residual diagnosis, reproducible notebook design, and technical communication.

## Publication note

This public package excludes raw data, organisation-specific context, restricted dataset references, personal computing paths, and credentials. Before publishing, complete the manual checks in `PUBLICATION_CHECKLIST.md` and confirm that you are authorised to release internship-derived code and presentation material. No software licence has been assigned yet.
