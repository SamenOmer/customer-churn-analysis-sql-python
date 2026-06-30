# &#x20;**Customer Churn Analysis – Telco Dataset**



A complete churn analysis built on the Telco Customer Churn dataset, combining data cleaning, SQL-based analysis, and visualization in a single Jupyter notebook. The objective was to understand which customers are churning, why they are leaving, and the financial impact of that churn — without introducing a predictive model.



###### **Project Overview**



This is a diagnostic analysis rather than a predictive one. Rather than building a churn classifier, the focus here is on establishing a clear, evidence-based understanding of churn patterns through cleaned data, targeted SQL queries, and supporting visualizations. The intent is to surface findings that would directly inform a retention strategy.



###### **Dataset**



The Telco Customer Churn dataset (Kaggle), containing 7,043 customer records across 33 original columns. Fields include contract type, internet and phone service details, payment method, tenure, monthly and total charges, customer lifetime value (CLTV), churn status, and stated reason for leaving.



###### **Methodology**





&#x20;**Cleaning (Python / pandas)**



Column names were standardized and duplicate records removed. Missing values in the `Churn\_Reason` column were investigated and confirmed to correspond entirely to customers who had not churned; these were filled with "Not Churned" rather than removed, preserving the full dataset. Several columns offering no analytical value were dropped, including `Count` and the location fields `Country`, `State`, `Zip\_Code`, `Lat\_Long`, `Latitude`, and `Longitude`, since the dataset covered a single state.



###### **Analysis (SQL via SQLite)**



The cleaned dataset was loaded into a local SQLite database and queried using `pandas.read\_sql\_query`. Queries were structured around specific business questions, including:



\- Overall churn rate across the customer base

\- Churn rate by contract type, internet service, and phone service

\- Revenue lost to churn as a percentage of total revenue

\- Differences in average monthly charges between churned and retained customers

\- Most common stated reasons for churn

\- Churn rate by senior citizen status and payment method

\- Differences in tenure and total charges between churned and retained customers

\- Customer lifetime value (CLTV) comparisons across churn status



###### **Visualization (Python / matplotlib \& seaborn)**



Each SQL finding was paired with a corresponding visualization to verify and illustrate the result, including a churn rate distribution chart, contract and service breakdowns, top churn reasons, tenure and charge distributions, a correlation heatmap, and CLTV comparisons by churn status.



###### &#x20;**Key Findings**



\- Overall churn came out to 26.5% (1,869 of 7,043 customers) — a meaningful portion of the customer base, not a minor edge case.

\- Contract type was the strongest factor identified. Month-to-month customers churned at 42.7%, one-year contracts dropped to 11.3%, and two-year contracts fell to just 2.8%. The size of this gap indicates that longer contract terms have a substantial effect on retention, whether through customer loyalty or the friction of switching providers.

\- Fiber optic customers churned at 41.9%, compared to 19% for DSL — a somewhat counterintuitive result, since fiber is generally considered the superior service. The likely explanation is cost, as fiber customers are typically paying a premium that may be driving dissatisfaction.

\- Churned customers paid more per month on average ($74.44 vs $61.27) but had significantly lower total charges ($1,531 vs $2,549) and shorter tenure (approximately 18 months vs 37.6 months). This suggests churn is concentrated among newer customers rather than long-tenured ones.

\- Churn resulted in approximately $139,130.85 in lost revenue, equivalent to 30.5% of total revenue in the dataset.

\- The most common stated reason for churn was "attitude of support person" at 10.27%, narrowly ahead of competitors offering faster speeds (10.11%) and competitors offering more data (8.67%). Service experience appears to be as significant a driver of churn as pricing or competition.

\- Customers paying by electronic check churned at 45.3%, well above mailed check, bank transfer, and credit card, which all ranged between 15% and 19%. This gap is unlikely to be explained by payment method alone and likely reflects a distinct underlying customer segment.

\- Senior citizens churned at nearly double the rate of other customers (41.7% vs 23.6%).

\- CLTV was relatively similar between churned and retained customers ($4,149 vs $4,491), indicating that churn is not concentrated among the highest-value customers but is instead distributed broadly across the customer base.

###### &#x20;

###### **Tools Used**

###### 

\- Python (pandas, matplotlib, seaborn)

\- SQL (SQLite, queried through pandas)

\- Jupyter Notebook



###### **Project Structure**



├── CUSTMER\_CHURNfinal.ipynb   # Full pipeline: data cleaning, SQL analysis, visualizations

└── Readme telco.md





