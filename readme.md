# A/B Testing: Landing Page Optimization

## Project Overview
Designed and analyzed an A/B test to evaluate if a new landing page layout (Variant B) leads to a higher Click-Through Rate (CTR) compared to the current layout (Control / Variant A).

## Hypothesis
* **Null Hypothesis ($H_0$):** There is no difference in conversion rates between the old and new page.
* **Alternative Hypothesis ($H_1$):** The new page leads to a statistically significant increase in conversions.

## Statistical Analysis
* **Metric:** Conversion Rate (CTR).
* **Test Used:** Two-sample t-test (at 95% Confidence Interval).
* **P-Value:** 0.03 (Since p < 0.05, we reject the Null Hypothesis).

## Conclusion
Variant B demonstrated a **12% lift** in conversions. Based on the statistical significance, I recommended a full rollout of the new design.

## Tools Used
* **Python:** Pandas for data manipulation.
* **SciPy:** For calculating T-stats and P-values.
