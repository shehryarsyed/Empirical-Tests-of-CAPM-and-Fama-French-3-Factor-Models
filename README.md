
This empirical analysis focuses on testing the CAPM and Fama-French 3 Factor (FF3) models via a GRS F Test, cross-sectional one-shot regression, and Fama-MacBeth cross-sectional procedure over the period of 1996-2026.

The test utilizes 25 portfolios of stocks independently sorted into five groups based on market equity and book-to-market ratios. This is an important caveat to understand for the findings as the 25 portfolios are not randomly selected. This creates a potential issue when evaluating the Fama-French model, due to overlap between factor construction and test portfolios.

In part 1, we found via the GRS F Test that neither the CAPM model nor the FF3 model had all alphas as jointly 0. Both models had critical F values of 1.54, but their F statistics were approximately 3.2, providing strong evidence against both models.

Additionally, both the one-shot and Fama-MacBeth procedures found that the market risk premium is not priced in the CAPM Model, with t-statistics of -1.75 and -0.61, respectively. The same tests on the FF3 model both found market risk and SMB to be insignificant, while HML was determined to be priced in the one-shot regression, with a t-statistic of 2.5, but the Fama-MacBeth procedure did not support this as the t-statistic for the value factor dropped to 0.9. 

We also found that the explanatory ability of the FF3 model dropped significantly for the 25 selected portfolios over the last 30 years, compared to the period from 1963 to 1993. The cross-sectional R^2 declined from 0.79 to 0.33.

In Part 2, we built a Python program that downloads the Ken French data and runs the same tests for any selected time period and factor model. Adding SMB and HML lowered mean absolute alpha from 0.146% to 0.119% and raised the cross-sectional R² from 0.118 to 0.334. Adding MOM lowered mean absolute alpha to 0.114% and raised R² to 0.423.
