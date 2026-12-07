# Smart Grid Cyber Risk Assessment

When several cyber risks compete for attention, how do you decide which ones to review first? I built a Python notebook that compares 10 hypothetical scenarios across five smart-grid components using the same scoring method.

[View the notebook and its saved outputs](./smart_grid_cyber_risk_model.ipynb)
![Smart-grid cyber risk ranking under illustrative inputs](./risk%20ranking%20.png)## How I scored the risks

I used pandas to build a risk register and calculate a score for each scenario:

**Risk score = Likelihood × Operational impact × ESG impact**

The inputs represent how likely a scenario is, how it could affect grid operations, and its potential environmental, social, and governance (ESG) impact. I sorted the scores and used Matplotlib to visualize the ranking.

## What the ranking shows

Under the illustrative ratings, control system tampering, network denial of service, and privilege escalation ranked highest. The ratings are entered directly in the notebook, so the ranking reflects the assumptions used in this example.

## Run the notebook

Open the notebook in Jupyter and run the cells from top to bottom using Python 3 with pandas and Matplotlib installed.
