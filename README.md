# Prostate cancer competing-risk calculator (research version)

Web calculator for 1- to 10-year risks of prostate cancer death, death from other causes and all-cause
death after diagnosis of prostate adenocarcinoma. It implements a discrete-time multinomial logistic
regression (restricted cubic splines) developed on the SEER Research Data, 17 registries, November 2025
submission: 130,634 men with first primary prostate adenocarcinoma diagnosed 2010–2015 with complete
clinical information.

Inputs: age, PSA, biopsy grade group, clinical T stage, regional nodes (cN), distant metastasis
(M0, M1a, M1b, M1c), numbers of positive and examined biopsy cores, race and ethnicity, marital status,
county median household income and county type.

**Research use only. Not validated for clinical decision-making.**

The page summarizes the 2026 American Cancer Society screening update and the
study's exploratory post-diagnosis outcomes by tumor features. The calculator
estimates outcomes after diagnosis. Its output does not determine screening
eligibility. [ACS guideline](https://doi.org/10.3322/caac.70112).

- Live page: https://immuneresponse.github.io/prostate-risk-calculator/
- Runs entirely in the browser; no data are sent anywhere.
- The file contains only model coefficients and scaling constants; no individual-level data.

Manuscript in preparation (Song J, Chavarriaga Soto J, Herrera-Caceres J, Raman JD;
Department of Urology, Penn State Health Milton S. Hershey Medical Center).
