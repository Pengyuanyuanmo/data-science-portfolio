---
layout: default
title: PENG YUANYUAN | Data Science Portfolio
---

# PENG YUANYUAN
## Data Science Learning Portfolio

I am a student studying data science and data visualization in CISC7204. This portfolio presents two completed course projects, an individual regression analysis and a team research project, and documents their methods, findings, limitations and next improvements.

**Projects:** [College tuition and graduate earnings (team project)](#college-tuition-and-graduate-earnings-team-project) · [House price analysis in King County](#house-price-analysis-in-king-county-usa)

### Technical skills practiced
Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · statsmodels · Plotly Dash · Jupyter · Git and Git LFS · exploratory data analysis · regression · model evaluation · data visualization

## College Tuition and Graduate Earnings (team project)
**Research question:** Is higher published college tuition associated with higher median earnings seven years after completion at U.S. four-year colleges, and does the association differ between public and private nonprofit institutions?

**Status:** Completed CISC7204 Semester Project, Class F Team 05 (six members), November 2026.

**My role:** team coordinator and dashboard lead. I organised meetings and minutes, reviewed outputs for consistency, built the interactive Plotly Dash dashboard (institution, state-price, field, model-result and methods views), led the final report integration, and published the public repository and final project archive.

The project combines College Scorecard institution and field-of-study data with BLS CPI-U and BEA Regional Price Parities. Tuition from 2011–12 to 2015–16 is aligned with the graduating cohorts and expressed in 2024 dollars. The main analysis covers 1,473 public and private nonprofit institutions; adjusted models use the same 1,230 institutions throughout.

<aside style="border-left:4px solid #26749b;background:#eef6fa;padding:16px 20px;margin:24px 0;" aria-label="Key Takeaways: college tuition project">
<h3 style="margin-top:0;">Key Takeaways</h3>
<ul>
<li><strong>Main finding:</strong> A 10% higher tuition is associated with about 2.5% higher earnings at public colleges and 3.5% at private nonprofits (log-log slopes 0.261 and 0.366).</li>
<li><strong>After adjustment:</strong> Adding SAT and family income lowers the slopes by about 34% and 43%; adding state price levels lowers them further to 0.153 and 0.166, still above zero.</li>
<li><strong>By field:</strong> 15 of 16 field-by-sector slopes are positive, but public nursing is essentially flat.</li>
<li><strong>Main limitation:</strong> These are observational associations across institutions, not the return an individual student would get from paying more.</li>
</ul>
</aside>

![Tuition and seven-year earnings by institution type](tuition_vs_earnings.png)

Each point is one college. Both panels share the same log-scale axes, and the shaded bands are 95% confidence intervals, so the two sectors can be compared without exaggerating either slope. The two groups barely overlap in tuition, which is one reason their slopes cannot be told apart statistically.

**Limitation:** Published tuition is not the net price students pay, student background is only partly observed, and an institution's state is only a proxy for where graduates work. Next steps would use net price, student debt and graduates' work locations.

[View the project repository: data, notebook, codebook, figures and dashboard](https://github.com/Pengyuanyuanmo/cisc7204-team05-semester-project)

## House Price Analysis in King County, USA
**Research question:** How are house characteristics associated with sale prices, and how well can regression models predict those prices?

**Status:** Completed coursework; portfolio published and updated after feedback.

The project analyzes 21,613 house sale records from May 2014 to May 2015. It combines data cleaning, visual exploration and linear, polynomial and Ridge regression.

<aside style="border-left:4px solid #26749b;background:#eef6fa;padding:16px 20px;margin:24px 0;" aria-label="Key Takeaways">
<h3 style="margin-top:0;">Key Takeaways</h3>
<ul>
<li><strong>Strongest finding:</strong> Above-ground living area is positively associated with house price (Pearson r ≈ 0.606).</li>
<li><strong>Best test result:</strong> Of the two models evaluated on the same test set, polynomial Ridge achieved the higher R², approximately 0.700. This describes explained variation, not prediction accuracy.</li>
<li><strong>Main limitation:</strong> Missing values were imputed before the train/test split, allowing test-set information into preprocessing.</li>
</ul>
</aside>

![Price versus above-ground area](area_vs_price.png)

Above-ground living area is positively associated with price (Pearson r ≈ 0.606). The spread shows that area alone cannot account for every price difference.

![Prices by waterfront status](waterfront_prices.png)

The boxplots summarize differences in price distributions. Unequal group sizes mean absolute outlier counts should not be interpreted as outlier rates.

The completed assignment reports test R² of approximately 0.648 for Ridge regression and 0.700 for polynomial Ridge. These are explained-variation measures, not prediction accuracy percentages.

**Limitation:** The original assignment fills missing values before splitting the data. My next improvement is to move imputation into a training-only pipeline and evaluate prediction errors and residuals. The historical, single-region data also limits wider generalization.

[View the reproducible project repository](https://github.com/Pengyuanyuanmo/data-science-project)

[View the original project and notebook](https://github.com/Pengyuanyuanmo/CISC7204-MC663623-2026GitHub/tree/main/Module06)

The project is based on an IBM Skills Network course notebook. AI assistance helped prepare this portfolio adaptation. Feedback received: add a short Key Takeaways box so readers can identify the strongest finding, best model result and main limitation at a glance. The box above implements this suggestion.
