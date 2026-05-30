# Credit Risk Exploratory Data Analysis (EDA)

This repository contains an Exploratory Data Analysis (EDA) project focused on analyzing credit application data to identify risk factors associated with loan defaulting. By studying historical client patterns, this project aims to help financial institutions optimize lending decisions, minimize default rates, and balance portfolio risk.

## Project Overview

Lending to clients with high default risk leads to significant financial losses. Conversely, refusing loans to reliable clients reduces potential revenue. This analysis uses EDA techniques on customer demographic, financial, and behavioral data to uncover key indicators that differentiate loan defaulters from non-defaulters.

### Objectives
- Identify strong predictors of loan default (payment difficulties).
- Analyze structural demographics (gender, income, education, occupation) and their correlation with credit targets.
- Explore relationships between current and previous loan applications.
- Build correlation matrices, pivot tables, and visualizations to represent key data patterns.

---

## Datasets

The analysis is performed on two primary CSV datasets (excluded from this repository due to GitHub's file size limits):
1. **`application_data.csv`**: Contains comprehensive information about the client's current loan application, including demographics, income, education, family status, and the target variable (default status).
2. **`previous_application.csv`**: Contains details of the client's historical loan applications, including contract status (Approved, Refused, Canceled, Unused), acquisition channels, and yield groups.

---

## Key Insights and Conclusions

### 1. Demographics & Categorical Insights
- **Gender & Risk:** Female applicants apply for loans at twice the rate of males. However, male applicants exhibit significantly higher default goods price ratios across almost all seller industries compared to females.
- **Contract Statuses:** In historical applications, approximately 62.07% of loans were Approved, 18.94% were Canceled, and 17.40% were Refused.
- **Acquisition Channels:** "Credit and cash offices" (43.11%) and "Country-wide" partners (29.62%) serve as the primary sources of previous loan applications.

### 2. High-Risk vs. Low-Risk Segments
- **Maternity Leave & Unemployed:** Clients on maternity leave show an extremely high risk profile (near 100% default rate on merged records). Unemployed repeat clients are also extremely high-risk, showing default rates of 68.75% for Canceled previous applications and 66.67% for Refused previous applications.
- **Students & Pensioners:** Students represent the lowest risk group with a 0% default rate, while pensioners and state servants exhibit lower-than-average default rates (e.g., 1.01% for pensioners with Approved previous applications).

### 3. Financial Relationships & Correlations
- **Perfect Correlations:** Current applied credit amount (`AMT_CREDIT`), goods price (`AMT_GOODS_PRICE`), and applied amount (`AMT_APPLICATION`) show a near-perfect positive correlation (index ~0.99 to 1.0) across all contract statuses.
- **Annuities:** The annuity amount (`AMT_ANNUITY`) displays a strong positive correlation (index ~0.83) with the price of the goods.
- **Refused Loans:** Loan applications with significantly higher requested values (exceeding 340,000 to 350,000 on average) are much more frequently Refused compared to Approved loans, which average around 188,348.
- **Cancellations:** Canceled applications often involve higher average goods prices (~679,270) and annuities (~30,309), indicating that cancellation tends to occur on higher-value applications.

---

## Repository Structure

```text
├── CreditEDA.ipynb       # Main Jupyter Notebook containing the full EDA and visualizations
├── requirements.txt      # List of Python dependencies
├── .gitignore            # Excludes datasets and temporary configuration folders from Git tracking
└── README.md             # Project documentation and summary
```

---

## Getting Started

### Prerequisites
Make sure you have Python 3.8+ installed on your system.

### Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/Credit_EDA.git
   cd Credit_EDA
   ```
2. Place `application_data.csv` and `previous_application.csv` in the root folder of the project.
3. Install the required Python libraries:
   ```bash
   pip install -r requirements.txt
   ```

### Running the Analysis
Launch Jupyter Notebook to view and interact with the data analysis:
```bash
jupyter notebook CreditEDA.ipynb
```
