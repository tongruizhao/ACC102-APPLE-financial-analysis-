# Apple Inc. Financial Health Analysis (FY2020–FY2024)
Github Repository: https://github.com/tongruizhao/ACC102-APPLE-financial-analysis-.git
## 1. Problem and User

**Analytical Problem:** How has Apple Inc.'s financial health evolved over the five fiscal years from 2020 to 2024? Are there any emerging risk signals that investors should be aware of?

**Target Audience:** Individual investors and business students who need a clear, data-driven summary of Apple's financial performance and trends.

**Business Relevance:** Understanding a company's profitability, efficiency, leverage, and cash flow quality is essential for informed investment decisions and corporate financial analysis.

---

## 2. Data

**Source:** Compustat North America (via WRDS)  
**Access Date:** 25 April 2026  
**Dataset:** `comp.funda` — Standardised annual financial statements  

**Key Fields Used:**

| Field | Description |
|-------|-------------|
| `sale` | Revenue / Sales |
| `ni` | Net Income |
| `gp` | Gross Profit |
| `ebitda` | EBITDA |
| `at` | Total Assets |
| `ceq` | Shareholders' Equity |
| `lt` | Total Liabilities |
| `oancf` | Operating Cash Flow |

**Company Identifier:** `gvkey = '001690'` (Apple Inc.)

---

## 3. Methods

The analysis was performed in Python using a structured workflow:

1. **Data Extraction:** Connected to WRDS and queried the Compustat `funda` table using SQL to retrieve Apple's standardised annual financials for fiscal years 2020–2024.
2. **Data Cleaning:** Converted all monetary values from millions to billions USD for readability.
3. **Financial Ratio Calculation:** Computed 15+ financial metrics including profitability margins, return ratios (ROA, ROE), leverage ratios, and year-over-year growth rates.
4. **Visualisation:** Generated five professional charts using `matplotlib`.

**Key Python Libraries:** `wrds`, `pandas`, `matplotlib`, `numpy`

---

## 4. Key Findings

- **Revenue Growth:** Apple's revenue showed steady growth from FY2020 to FY2024, driven by continued strength in its Services segment and premium product pricing.
- **Strong Profitability:** Gross margins remained consistently high, demonstrating strong pricing power and operational efficiency.
- **High Return on Equity:** ROE remained elevated throughout the period, indicating effective use of shareholder capital.
- **Healthy Cash Flow:** Operating cash flow as a percentage of revenue stayed robust, reflecting strong earnings quality.
- **Growth Quality:** Net income growth generally tracked revenue growth, suggesting genuine earnings expansion rather than cost-cutting-driven growth.

---

## 5. How to Run

### Prerequisites
- Python 3.8+
- WRDS account (XJTLU credentials)

### Installation
```bash
pip install wrds pandas matplotlib numpy
