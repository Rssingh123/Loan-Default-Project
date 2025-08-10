# Loan Default - Dashboard

### Dashboard Link : https://app.powerbi.com/groups/96e2e73e-4995-4424-9abd-0bfa53909237/reports/e7af15d9-c6c6-4e04-99cc-37f75b74d390/573699c953e38177d971?experience=power-bi

## Problem Statement
The Loan Default Dataset contains information about borrowers who have applied for loans, along with details about their financial status, loan characteristics, and repayment behavior.

### Data Dictionary

- LoanID: A unique identifier for each loan in the dataset.
- Age:	The borrower's age at the time the loan was issued.
- Income: The borrower's annual income
- LoanAmount:	The total amount of the loan that the borrower is - requesting or has been approved for.
- CreditScore: A numerical representation of the borrower's creditworthiness, typically ranging from 300 to 850. A higher credit score indicates the borrower is more likely to repay the debt.
- MonthsEmployed:	The number of months the borrower has been employed at their current job or with their current employer.
- NumCreditLines:	The total number of active credit lines (e.g., credit cards, loans) the borrower has at the time of applying for the loan.
- InterestRate:	The annual percentage rate (APR) charged for borrowing the loan amount, usually expressed as a percentage.
- LoanTerm:	The length of time (in months) over which the loan is to be repaid.
- DTIRatio:	The Debt-to-Income ratio, which measures the borrower’debt payments relative to their income. A higher ratio can indicate greater financial stress.
- Education:	The highest level of education the borrower has completed (e.g., High School, Bachelor’s, Master’s, etc.).
- EmploymentType:	The type of employment the borrower is engaged in (e.g., Full-Time, Part-Time, Self-Employed, etc.).
- MaritalStatus:	The marital status of the borrower (e.g., Single, Married, Divorced, etc.).
- HasMortgage:	An  indicator (e.g., Yes/No) that shows whether the borrower has an existing mortgage on a property.
- HasDependents:	An  indicator (e.g., Yes/No) that shows whether the borrower has dependents (children, other family members) to support.
- LoanPurpose:	The primary reason for taking out the loan (e.g., Home Purchase, Debt Consolidation, Education, etc.).
- HasCoSigner:	An  indicator (e.g., Yes/No) that shows whether the borrower has a co-signer for the loan (someone who agrees to take responsibility if the borrower defaults).
- Default:	An  indicator (e.g., Yes/No) that shows whether the borrower defaulted on the loan or failed to make timely payments.
- Loan Date: (DD/MM/YYYY)	The date the loan was issued or originated.


### Steps followed 

To load and prepare CSV data in Power BI, the key steps are as follows:

- Step 1: Import Data -> Open Power BI Desktop,Click on "Get Data" and select "Text/CSV."

- Step 2: Locate and select the CSV file to import.

- Step 3: Preview the data and click "Load" to bring it into Power BI.

- Step 4: Transform Data -> Use Power Query Editor to clean and shape the data.

- Step 5: Fix data types, e.g., date columns should be Date type, numeric columns should be decimal or whole number type.

- Step 6: Rename columns for clarity if needed.

- Step 7: Handle missing or null values by filling, removing, or replacing them,Remove duplicates if any.Split or merge columns if required for analysis.

- Step 8: Format date columns consistently (e.g., convert claim dates or policy dates to proper date format).

- Step 9: Create Measures and Calculated Columns:

- Step 10: Create derived columns or measures such as claim acceptance rates, total claims amount, or age groups from the age column.

- Step 11: Build Visualizations -> Use the cleaned and prepared data to build dashboards and reports, Filter by key attributes like claim status, policy type, or demographic groups.

- Step 12: Visualize trends over time using date columns like claim date or policy start/end date.

- Step 13 : Publish or Share
  Save and optionally publish the report to the Power BI Service. 

# Dashboard (Power BI Service)

## Loan Default & Overview Dashboard
#### Power BI dashboard provides a comprehensive overview of loan default risk and borrower characteristics, designed to help financial and risk managers identify patterns and drivers behind loan defaults.

Key Dashboard Components:

1) Header:
- The dashboard title "Loan Default & Overview" clearly presents its focus on analyzing and monitoring loan performance and default risk.

2) Visualizations:
- Loan Amount By Purpose: A step line chart displaying total loan amounts segmented by purpose categories (Home, Business, Education, Auto, Other), highlighting which loan types have the largest exposure.

- Average Income By Employment Type: A line graph showing the average income of borrowers within each employment category (Full-time, Self-employed, Part-time, Unemployed), indicating income variation and its potential relation to risk.

- Default Rate (%) By Employment Type: A step line chart displaying loan default rates among different employment categories, helping to spot riskier segments (higher default rates for Unemployed and Self-employed).

- Average Loan Amount By Age Groups: An area chart illustrating loan amounts by age bracket (Adults, Middle Age Adults, Senior Citizens, Teens), useful for targeting strategies and understanding borrower profiles.

- Default Rate (%) By Year: A line graph tracking default rates yearly (2013–2018), enabling trend analysis to see periods of increased or decreased default risk.

3) Navigation Panel (Left Sidebar):

- Quick links to other related analysis pages: "Applicant Demographic...", "Financial Risk Metrics".

![Snap_1](https://github.com/Rssingh123/Loan-Default-Project/blob/d56d95cc4ab80a1ced7d20982f58151b3bd5df4d/Loan%20Default%20%26%20Overview.png)

## Applicant Demographics & Financial Profile Dashboard  
#### Dashboard offers an analytical overview of loan applicants’ demographic and financial characteristics, aiding financial institutions in understanding their client base and uncovering patterns relevant to risk assessment and lending strategy.

1. Median Loan Amount By Credit Score Category (Top Left):
Area chart showing how the median loan amount varies across applicants of different credit score categories – Low, Medium, Very Low, High. Lower credit scores tend to be associated with slightly higher median loan amounts.

2. Average Loan Amount (High Credit) by Age Groups and Marital Status (Top Center):
Donut chart combining age group (Adults, Middle Age Adults, Senior Citizens, Teen) and marital status (Single, Married, Divorced) to display average loan amounts for high-credit applicants, along with percentage shares for each segment. This helps visualize which age and marital status combinations are most significant in the high-credit portfolio.

3. Total Loan (Adults) By Credit Score Bins (Middle Left):
Area chart presenting the total loan amount among adult applicants, segmented by credit score bins (Medium, High, Very Low, Low). Highest totals are for Medium and High scores.

4. Loan for (Middle Age Adults) By Mortgage/Dependents (Middle Center):
Clustered column chart compares loan totals for middle age adults based on the presence of mortgage and dependents. Bars show that the loan amount remains fairly consistent, regardless of these factors.

5. Numbers of Loan By Education Type (Middle Right):
Area chart mapping the number of loans disbursed by education type (Bachelor’s, High School, Master’s, PhD). Applicants with Bachelor’s and High School diplomas constitute the majority of loans.

      
![Snap_2](https://github.com/Rssingh123/Loan-Default-Project/blob/d56d95cc4ab80a1ced7d20982f58151b3bd5df4d/Profile.png)

## Financial Risk Metrics Dashboard
#### Dashboard provides an interactive summary of key financial risk indicators for a lending institution, focusing on loan amount changes, default trends, and borrower segmentation. Its visuals are designed to support risk managers and analysts in quickly identifying areas of rising concern and actionable opportunities for intervention.

YOY Loan Amount Change by Year (Top Left):

- Type: Line/Area Chart

- Purpose: Tracks year-over-year change in total loan amounts from 2013 to 2018.

- Insight: Highlights periods of loan growth and contraction, with peak increases in 2015 and 2018, and notable declines in 2014 and 2017. This helps managers spot trends in lending activity.

YOY Default Loans Change by Year (Top Right):

- Type: Line/Area Chart

- Purpose: Monitors annual fluctuations in the number of loan defaults.

- Insight: Shows instability in default trends, peaking in 2015 and dipping in 2017. Useful for correlating lending practices or economic conditions with risk levels over time.

YTD Loan Amount by Credit Score Bins and Marital Status (Bottom Left):

- Type: Sankey Diagram (Flow Chart)

- Purpose: Visualizes how loan amounts are distributed across different credit score categories (Medium, High, Very Low, Low) and further segmented by marital status (Divorced, Married, Single).

- Insight: Makes clear which borrower segments account for the largest share of loans, helping target credit policy or product offers.

Loan Amount by Income Bracket and Employment Type (Bottom Right):

- Type: Hierarchical Bar/Tree Map

- Purpose: Breaks down the sum of loan amounts by income bracket (High, Medium, Low) and employment type (Unemployed, Part-time, Self-employed, Full-time).

- Insight: Reveals the composition of the loan portfolio across economic groups and employment categories, supporting more granular risk assessment.

![Snap_3](https://github.com/Rssingh123/Loan-Default-Project/blob/d56d95cc4ab80a1ced7d20982f58151b3bd5df4d/Financial%20Risk%20metrices.png)


## Publishing report to the Power BI Service.  
![Snap_4](https://github.com/Rssingh123/Loan-Default-Project/blob/d56d95cc4ab80a1ced7d20982f58151b3bd5df4d/Publishing%20to%20PowerBI.png)

