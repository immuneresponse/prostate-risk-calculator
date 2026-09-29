# Prostate cancer competing-risk calculator (research version)

Web calculator for 1- to 10-year risks of prostate cancer death, death from other causes and all-cause
death after diagnosis of prostate adenocarcinoma. It implements a discrete-time multinomial logistic
regression (restricted cubic splines) developed on the SEER Research Data, 17 registries, November 2025
submission (first primary prostate adenocarcinoma diagnosed 2010–2018).

**Research use only. Not validated for clinical decision-making.**

- Live page: https://immuneresponse.github.io/prostate-risk-calculator/
- Runs entirely in the browser; no data are sent anywhere.
- The file contains only model coefficients and scaling constants; no individual-level data.

Manuscript in preparation (Song J, Sahu R, Chavarriaga Soto J, Herrera-Caceres J, Raman JD;
Department of Urology, Penn State Health Milton S. Hershey Medical Center).
