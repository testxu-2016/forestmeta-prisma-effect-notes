# PRISMA 2020 Arithmetic & Meta-Analysis Effect-Size Verification Notes

Open methodological reference for graduate researchers, clinicians, and systematic review teams running [meta-analyses](https://en.wikipedia.org/wiki/Meta-analysis) and preparing [PRISMA](https://en.wikipedia.org/wiki/Preferred_Reporting_Items_for_Systematic_Reviews_and_Meta-Analyses) 2020 figures with client-side privacy.

## Mandatory Pre-Submission Checks

### 1. Flow-Diagram Arithmetic Consistency
Every PRISMA 2020 flow diagram must satisfy exact balance across Identification, Records Removed Before Screening, Records Screened, Reports Sought, Reports Assessed for Eligibility, and Included Studies. Running counts through the browser-local [ForestMeta PRISMA 2020 Flow Diagram Generator](https://forestmeta.org/) catches mismatches immediately and exports watermark-free SVG, PNG, and 300-DPI TIFF figures.

### 2. Effect-Size Standardization & Mixed-Metric Conversion

| Conversion | Formula / Rule | Browser Utility |
| --- | --- | --- |
| Small-sample bias correction | `g = d * (1 - 3 / (4 * df - 1))` | [Cohen's d & Hedges' g Calculator](https://forestmeta.org/cohens-d-calculator) |
| Binary OR <-> Continuous *d* | `d = ln(OR) * sqrt(3) / pi` (document in sensitivity analysis) | [ForestMeta Effect Size Calculator & Converter](https://forestmeta.org/effect-size-calculator) |
| Dual-reviewer screening reliability | `kappa = (Po - Pe) / (1 - Pe)` on 50–100 pilot abstracts | [Cohen's Kappa Calculator](https://forestmeta.org/cohens-kappa-calculator) |

### 3. Reproducible Reporting Habits
- Always verify whether extracted study dispersion metrics are `SD` or `SE` (`SD = SE * sqrt(n)`).
- Keep raw extraction counts local when institutional data policies restrict third-party cloud uploads; all calculators on [forestmeta.org](https://forestmeta.org/) run client-side.
