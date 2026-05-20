## Project Overview: Oil Well Location Optimization & Risk Analysis
> 
> 
> **Objective**
> Developed a data-driven strategy for the OilyGiant mining company to identify the most profitable region for a new oil well development project. This analysis directly informs a **$100 million budget allocation** across 200 prospective wells by predicting oil reserves and quantifying financial risk.
> **The Solution & Methodology**
> Because business constraints strictly limited model training to Linear Regression, the project focuses heavily on advanced post-prediction analysis and statistical simulation. The workflow involved:
> * **Predictive Modeling:** Built and evaluated regional Linear Regression models to forecast reserve volumes (in thousand barrels) and analyzed performance using Root Mean Squared Error (RMSE).
> * **Break-Even Analysis:** Calculated the baseline reserve volume required per well to ensure the $100M development budget operates without financial losses.
> * **Risk Assessment via Bootstrapping:** Implemented a **1,000-sample Bootstrapping technique** to generate a distribution of potential profit. This allowed for the calculation of average profit, a **95% confidence interval**, and the precise **risk of financial loss** (filtering for a strict business threshold of less than 2.5% risk).
