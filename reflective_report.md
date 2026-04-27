#Reflective Report: Apple Inc. Financial Health Analysis (FY2020–FY2024)

1. Project Overview

This project aimed to analyze the financial health of Apple Inc. over the five fiscal years 2020 to 2024, identify key trends in profitability, efficiency, leverage, and cash flow quality, and assess potential risk signals for investors. The target audience is individual investors and business students seeking a clear, data-driven summary of Apple’s performance.

2. Process and Challenges

Data Acquisition & Cleaning

I retrieved Apple’s standardized annual financial statements from Compustat North America via the WRDS database using Python and SQL. A key challenge was understanding the Compustat variable definitions and filtering the correct dataset using gvkey, fiscal years, and accounting standards. After extraction, I cleaned the data by converting monetary values from millions to billions USD, renaming columns for readability, and checking for missing values.

Financial Analysis & Visualization

Using pandas, I calculated 15+ key financial metrics, including profitability margins (gross, net, operating), return ratios (ROA, ROE), leverage ratios (debt-to-equity), efficiency metrics (asset turnover), and growth rates. I then used matplotlib to create five visualizations to present trends in revenue, profitability, leverage, and cash flow. The main challenge here was ensuring the ratios were calculated correctly and interpreting the results in the context of Apple’s business model.

Project Structure & Reproducibility

I organized the project files to follow best practices for reproducibility, including saving cleaned data as CSV files and creating a requirements list. I also updated all file paths to use relative paths to ensure the code could be run by the assessor without modification.

3. Learning Outcomes

Through this project, I developed practical skills in:

* Accessing and querying financial databases using WRDS and SQL
* Cleaning and transforming large financial datasets with pandas
* Calculating and interpreting key financial ratios for corporate health analysis
* Creating clear, professional data visualizations to communicate trends
* Organizing a data analysis project for reproducibility and academic submission

I also gained a deeper understanding of Apple’s financial performance and the importance of analyzing multiple dimensions of financial health beyond revenue growth alone.


AI Disclosure Statement

* AI Tool Name: ChatGPT 
* Model Version: GPT-4o
* Access Date: 26 April 2026
* Usage:
  1. Assisted with Python code debugging, particularly for matplotlib dual-axis chart formatting and pandas ratio calculation logic.
  2. Helped refine the structure and wording of the README and reflective report to meet academic standards.
  3. Provided guidance on interpreting financial ratios and structuring the demo video to meet Track 2 requirements.