# 🇮🇳 UPI Pulse – Digital Payments Analytics

An end-to-end data analytics project exploring the growth of India's Unified Payments Interface (UPI) ecosystem from 2016 to 2026 using Python, Pandas, Jupyter Notebook and Microsoft Power BI.

## 📊 Dashboard Preview

![UPI Pulse Dashboard](assets/dashboard.png)

**[📄 View Full Power BI Dashboard (PDF)](assets/UPI_Dashboard.pdf)**

## 🎯 Project Overview

UPI Pulse analyzes India's rapidly evolving digital payments ecosystem, providing insights into transaction growth, digital payment adoption, banking participation and UPI application-level performance.

The project combines aggregate monthly UPI statistics with application-level transaction data to explore the evolution of digital payments in India.

## 📌 Key Performance Indicators

| Metric | Dashboard Value |
|---|---:|
| Total Transaction Volume | 726.44 Billion |
| Total Transaction Value | 1.07K Lakh Crore |
| Peak Monthly Transaction Volume | 22.20K Million |
| Average Transaction Value | 1.76K |
| Total Banks on UPI | 688 |

## 📈 Dashboard Analysis

The Power BI dashboard covers five major analytical areas:

### 1. UPI Growth by Year (2016–2026)
Analyzes the growth of UPI transaction volume over the years and highlights the expansion of digital payments in India.

### 2. Banks Live on UPI Growth
Tracks the increasing participation of banks in the UPI ecosystem.

### 3. Average Transaction Value
Explores changes in average transaction value over time and the shift towards mass adoption of digital payments.

### 4. UPI Application Comparison
Compares transaction activity across major UPI applications, including:
- PhonePe
- Google Pay
- Paytm

### 5. Monthly Transaction Volume Trend
Examines monthly transaction patterns to identify changes in payment activity throughout the year.

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data cleaning and transformation |
| Jupyter Notebook | Exploratory data analysis |
| Microsoft Power BI | Interactive dashboard and visualization |
| CSV / Excel | Dataset storage and processing |

## 🔄 Project Workflow

1. **Data Collection:** Collected aggregate UPI statistics and application-level transaction datasets.
2. **Data Exploration:** Inspected datasets, columns, missing values and data structures using Python.
3. **Data Cleaning:** Used Pandas to clean, standardize and transform raw datasets.
4. **Data Preparation:** Prepared monthly aggregate and application-level datasets for analysis.
5. **Data Visualization:** Developed a Power BI dashboard to visualize key metrics and trends.
6. **Insight Generation:** Analyzed transaction growth, banking participation, average transaction value and application-level activity.

## 📂 Repository Structure

```text
UPI-Pulse/
│
├── assets/
│   ├── dashboard.png
│   └── UPI_Dashboard.pdf
│
├── cleaned/
│   └── upi_master_final.csv
│
├── npci_product_statistics/
│   └── NPCI source datasets
│
├── app_column_names.csv
├── app_data_sample.csv
├── upi_app_market_share.csv
├── upi_app_market_share_cleaned.csv
├── upi_cleaning.ipynb
├── upi_data_enhanced.csv
├── .gitignore
└── README.md
```

## 📚 Data Sources

- **NPCI UPI Product Statistics:** Aggregate monthly transaction volume, transaction value and participating bank statistics.
- **UPI Application-Level Statistics:** Application-wise transaction data used for comparative analysis.

## 💡 Key Analytical Focus

- Long-term growth of India's UPI ecosystem.
- Expansion of banking participation in digital payments.
- Changes in average transaction value.
- Comparative analysis of major UPI applications.
- Monthly transaction activity and trends.

## ⚠️ Data Interpretation Note

Aggregate UPI ecosystem statistics and application-level transaction statistics are sourced from separate datasets.

Application-level comparisons represent the reported app-level dataset and should not automatically be interpreted as the complete UPI market share.

## 👨‍💻 Author

**Raghav Baijal**

B.Tech Computer Science Engineering | Data Analytics | FinTech

- GitHub: [@raghavbaijal](https://github.com/raghavbaijal)
- Project Repository: [UPI Pulse](https://github.com/raghavbaijal/upi-pulse)

---

⭐ If you find this project interesting, feel free to explore the repository!
