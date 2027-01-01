# Online Retail II – Data Cleaning Project

## 📌 Project Overview
This project focuses on cleaning and preparing a real-world retail transaction dataset using Python and Pandas.

The dataset contains over one million retail transaction records from a UK-based online retailer. It includes missing values, duplicate records, negative quantities, zero prices, and unusual transaction entries.

The objective was to investigate these data-quality issues, understand their possible business meaning, and make appropriate cleaning decisions without blindly deleting potentially meaningful records.

## 🛠️ Tools & Technologies
- **Python**
- **Pandas**
- **Google Colab** – Development and execution environment
- **ChatGPT** – Learning assistance, debugging support, and guidance during data investigation

## 📂 Dataset
**Online Retail II**

Source: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

The dataset contains transactions from December 2009 to December 2011.

**Original dataset dimensions:**
- Rows: 1,067,371
- Columns: 8

## 🔍 Data Cleaning Process

### 1. Dataset Loading and Preparation
- Loaded both sheets from the Excel workbook.
- Combined them into a single DataFrame.
- Inspected dataset structure, column names, data types, and missing values.

### 2. Duplicate Removal
- Identified and removed exact duplicate records.
- Removed **34,335 duplicate rows**.

### 3. Missing Value Investigation
Identified missing values in:
- Description: 4,275
- Customer ID: 235,151

Rather than blindly deleting or filling these values, we retained them because missing customer identifiers and descriptions do not necessarily make every transaction unusable.

### 4. Negative Quantity Investigation
- Identified 22,496 records with negative quantities.
- Investigated cancellation-related and other negative-quantity transactions.
- Retained these records because they may represent returns, cancellations, or other business adjustments.

### 5. Zero Price Investigation
- Identified 6,014 records with zero prices.
- Investigated their associated quantities and descriptions.
- Retained them for further business validation instead of assuming they were all invalid transactions.

### 6. Negative Price Investigation
- Identified 5 records with negative prices.
- Found that these records were associated with the description "Adjust bad debt".
- Retained them as potential accounting adjustments rather than treating them as ordinary product sales.

## 📊 Final Dataset Status

| Description | Result |
|---|---:|
| Original records | 1,067,371 |
| Exact duplicates removed | 34,335 |
| Remaining records | 1,033,036 |
| Remaining columns | 8 |
| Exact duplicates remaining | 0 |

## 💡 Key Learnings
- Understanding real-world data-quality issues.
- Using Pandas for data inspection and cleaning.
- Distinguishing exact duplicates from repeated transactions.
- Investigating missing values and unusual numerical values.
- Making data-cleaning decisions based on business context.
- Understanding why not every unusual value should be deleted.

## 🤝 Tools and Assistance
This project was developed and executed using Google Colab.

ChatGPT was used as a learning and problem-solving assistant to understand Pandas operations, debug implementation issues, investigate data-quality problems, and evaluate cleaning decisions.

The investigation and cleaning decisions were reviewed throughout the project.

## 📌 Conclusion
This project demonstrates a practical approach to retail data cleaning. Instead of automatically removing unusual records, the focus was on investigating their meaning and preserving potentially valuable business information.

**The final dataset is a prepared working dataset with documented exceptions that may require further business validation.**
