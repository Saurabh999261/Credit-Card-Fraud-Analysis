# Credit Card Fraud Detection Analysis

## Project Overview

This project analyses approximately 1.05 million credit card transactions to identify patterns and factors associated with fraudulent transactions using Python and Power BI.

The objective is to explore transaction behaviour, identify patterns in fraudulent activity, and present actionable business insights through exploratory data analysis and an interactive Power BI dashboard.

**This is an analytical project, not a machine learning prediction model.**

## Project Objectives

- Understand the distribution of legitimate and fraudulent transactions.
- Analyse fraud patterns across transaction amounts, merchant categories, time and customer age groups.
- Examine transaction distance and geographic patterns.
- Analyse card-level fraud behaviour and transaction frequency.
- Build an interactive Power BI dashboard to communicate findings.

## Dataset

- **Source:** [Credit Card Fraud Transactions – Hugging Face](https://huggingface.co/datasets/santosh3110/credit_card_fraud_transactions)
- **Records:** 1,048,575 transactions
- **Original columns:** 23
- **Analysis period:** January 2019 – March 2020
- **Target column:** `is_fraud` (0 = Legitimate, 1 = Fraud)

The raw dataset is not included in this repository.

## Tools and Technologies

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Power BI
- DAX
- Power Query

## Project Workflow

### 1. Data Understanding and Cleaning
- Examined dataset dimensions, data types and column names.
- Checked missing values and duplicate records.
- Converted transaction timestamps and dates of birth into datetime format.
- Corrected future DOB values.
- Removed the unnecessary index column.

### 2. Feature Engineering

Created the following features:

- `transaction_hour`
- `transaction_day`
- `is_weekend`
- `customer_age`
- `age_group`
- `distance_km`
- `amount_category`

### 3. Exploratory Data Analysis

Performed analysis across:

- Fraud distribution and transaction amounts.
- Fraud rates by amount category.
- Fraud patterns by transaction hour and weekday.
- Merchant category and customer age group.
- Gender and geographic patterns.
- Fraud-related transaction amounts.
- Card-level fraud behaviour and transaction frequency.

### 4. Data Visualisation

Created six Python visualisations:

1. Legitimate vs Fraudulent Transactions
2. Fraud Rate by Transaction Amount Category
3. Fraud Rate by Transaction Hour
4. Fraud Rate by Merchant Category
5. Fraud Rate by Customer Age Group
6. Fraud Card Rate by Transaction Frequency

### 5. Power BI Dashboard

Developed a three-page interactive report:

**Page 1 – Fraud Overview**
- Total transactions
- Fraud transactions
- Legitimate transactions
- Fraud percentage
- Legitimate percentage
- Fraud distribution

**Page 2 – Fraud Pattern Analysis**
- Fraud rate by amount category
- Merchant category
- Transaction hour
- Customer age group
- Transaction day
- Gender

**Page 3 – Merchant & Geographic Analysis**
- Top 10 merchants by fraud rate (100+ transactions)
- Top 10 states by fraud rate (1,000+ transactions)

## Key Findings

- The dataset contains 6,006 fraudulent transactions, representing approximately 0.57% of all transactions.
- High and Very High transaction amount categories account for 75.77% of fraudulent transactions.
- The Very High amount category has a fraud rate of approximately 23.14%.
- Shopping Net has the highest fraud rate among merchant categories at approximately 1.74%.
- Transaction hours 22 and 23 show notably higher fraud rates than most daytime hours.
- The 56–65 age group has a fraud rate of approximately 0.76%.
- 596 out of 943 cards have at least one fraudulent transaction in this dataset.
- Distance between customer and merchant locations shows very similar average values for legitimate and fraudulent transactions.

## Business Recommendations

- Apply additional monitoring to high and very high transaction amounts.
- Pay closer attention to merchant categories with comparatively higher fraud rates.
- Examine transaction activity during hours with elevated fraud rates.
- Use minimum transaction-volume thresholds when comparing merchant and state fraud rates.
- Monitor repeated fraudulent activity at card level.

These findings indicate associations in the dataset and should not be treated as proof of causation.

## Repository Structure

```text
Credit-Card-Fraud-Analysis/
│
├── Python/
│   └── Credit_Card_Fraud_Analysis.ipynb
│
├── Power-BI/
│   └── Credit_Card_Fraud_Analysis.pbix
│
├── Screenshots/
│   ├── Fraud_Overview.png
│   ├── Fraud_Pattern_Analysis.png
│   └── Merchant_Geographic_Analysis.png
│
└── README.md
```

## How to Run the Project

1. Download the dataset from the Hugging Face source linked above.
2. Upload it to your Google Drive under `MyDrive/Dataset/`.
3. Open the notebook in Google Colab.
4. Mount Google Drive and run the notebook cells in order.
5. The notebook exports the prepared Power BI dataset as `credit_card_fraud_powerbi.csv`.
6. Open the Power BI file to explore the completed dashboard.

## Important Note

The raw dataset contains fields that look like personal and financial identifiers. The raw dataset and transaction-level exported CSV are intentionally excluded from this repository.

Only analytical code, aggregate findings, and dashboard materials should be published.

## Author

**Saurabh Mekhe**

GitHub: [Saurabh999261](https://github.com/Saurabh999261)
