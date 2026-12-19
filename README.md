Churning Detection: Which Broker Is Churning Client Accounts?

An interactive compliance dashboard that flags possible broker churning using FINRA's turnover and cost-equity benchmarks. Built in Excel and Tableau, with k-means clustering as a machine learning cross-check.

Live dashboard: https://public.tableau.com/app/profile/ervin.vartanian/viz/ChurningDetectionWhichBrokerIsChurningClientAccounts/ChurningIncicatorDashboard


THE PROBLEM

Churning is when a broker trades a client's account excessively to earn commissions. FINRA Rule 2111 points to three red flags: turnover rate (purchases divided by average equity), cost-equity ratio (commissions divided by average equity), and in-and-out trading (positions closed within 30 days). A turnover of 6 or a cost-equity ratio above 20% is the common benchmark for excessive trading. This project screens 60 accounts across 6 reps to find which broker is churning.


KEY FINDINGS

Rep R-104 shows a clear churning pattern, with 9.11 turnover and a 21.4% cost-equity ratio. All 10 of their accounts were escalated, including 6 conservative clients aged 66 or older.

Rep R-102 is borderline, with 4.00 turnover. Six accounts were flagged for review, but none were escalated.

The other four reps look normal, with turnover between 1.1 and 1.4.

K-means clustering, given only the three metrics and no rules, separated R-104's accounts from everyone else. It did not single out R-102, which shows why rule-based thresholds still matter for borderline cases.


HOW TO USE THE DASHBOARD

Move the sliders to change the turnover, cost-equity and in-and-out limits, and every chart updates. Click a rep to filter the account table and scatter plot. Hover over any point for details.


METHOD

Excel: monthly activity was rolled up into one row per account with SUMIFS. Turnover, cost-equity and in-and-out percentage were calculated for each account, then compared against limits set by risk profile with VLOOKUP. Accounts breaking two or more limits are escalated, and accounts breaking one are flagged for review.

Limits: aggressive clients use FINRA's 6x and 20% benchmarks. Conservative (2x, 8%) and moderate (4x, 12%) limits step down, because FINRA has found lower levels excessive for cautious investors. These step-downs and the 25% in-and-out limit are this project's own screening assumptions.

Tableau: parameters power the sliders, calculated fields recalculate flags live, filter actions link the charts, and k-means clustering provides an independent check.


LIMITATIONS

All data is fictional. A flag is a lead for review, not proof of churning, since proving it also requires evidence of control and intent.


AI USE

K-means clustering (unsupervised machine learning) validated the results. An LLM was used to generate the synthetic dataset and help troubleshoot formulas.


Author: Ervin Vartanian
<img width="2489" height="1098" alt="image" src="https://github.com/user-attachments/assets/0e672457-be33-4fcb-b18a-dd6b8640b914" />
