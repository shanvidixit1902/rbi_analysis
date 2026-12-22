# 🇮🇳 Decoding India's Payments Banking Landscape
### A Data-Driven Analysis of India's Banking Infrastructure & Digital Payment Ecosystem (2017–2026)

<p align="center">
  <img src="https://img.shields.io/badge/Python-Data%20Analysis-blue?logo=python" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Manipulation-150458?logo=pandas" />
  <img src="https://img.shields.io/badge/Plotly-Visualization-3F4F75?logo=plotly" />
  <img src="https://img.shields.io/badge/Source-Reserve%20Bank%20of%20India-green" />
  <img src="https://img.shields.io/badge/Project-Financial%20Analytics-orange" />
</p>

---

## 📌 Overview

India's financial ecosystem has undergone a significant transformation over the past decade. The expansion of digital banking, payment infrastructure, and financial accessibility has changed how individuals and businesses interact with financial institutions.

But what does this transformation actually look like in the data?

**Decoding India's Payments Banking Landscape** is an exploratory data analysis project that investigates the evolution of India's banking and payment infrastructure using publicly available data published by the **Reserve Bank of India (RBI)**.

The project focuses on six Payments Banks — Airtel, Fino, India Post, Jio, NSDL, and Paytm — and compares their performance and infrastructure with other banking categories.

Using monthly banking records, Python-based data processing, and exploratory visualizations, the project aims to uncover patterns in banking infrastructure, payment activity, and the changing dynamics of India's financial ecosystem.

> **The objective:** Transform raw regulatory data into meaningful insights about the evolution of India's banking and payments landscape.

---

## 🎯 Project Objectives

- **Track Infrastructure Growth:** Examine changes in ATMs, Point of Sale (PoS) terminals, Micro ATMs, and QR-based payment infrastructure.
- **Understand Payment Behaviour:** Explore transaction volumes and values across different payment channels.
- **Compare Banking Institutions:** Study Payments Banks alongside public sector, private sector, foreign, and small finance banks.
- **Identify Long-Term Trends:** Investigate monthly and yearly patterns in banking infrastructure and payment activity.
- **Build a Structured Dataset:** Consolidate inconsistently formatted RBI Excel reports into standardized analytical datasets.

---

## 🏦 Banks Covered

The analysis focuses on the following six Payments Banks:

| Payments Bank | 
|---|
| Airtel Payments Bank |
| Fino Payments Bank |
| India Post Payments Bank |
| Jio Payments Bank |
| NSDL Payments Bank |
| Paytm Payments Bank |

For comparative analysis, the project also processes records belonging to:

- Public Sector Banks
- Private Sector Banks
- Foreign Banks
- Small Finance Banks

This broader comparison helps place the Payments Banking ecosystem within India's larger financial infrastructure.

---

## 📊 Data & Scope

**Primary Data Source:** Reserve Bank of India (RBI)

**Source Portal:** [RBI – ATM, Acceptance Infrastructure and Card Statistics](https://www.rbi.org.in/scripts/ATMView.aspx)

The project uses monthly Excel reports published by RBI, covering the period from January 2017 to October 2026 at the source-data level.

The availability of individual banking records varies across years. Payments Bank records in the consolidated analysis begin in April 2018.

### Key data dimensions

| Category | Parameters |
|---|---|
| Banking Infrastructure | On-site ATMs, off-site ATMs |
| Payment Infrastructure | PoS terminals, Micro ATMs, Bharat QR, UPI QR |
| Card Infrastructure | Credit cards and debit cards issued |
| Credit Card Transactions | PoS, online, other and ATM cash transactions |
| Debit Card Transactions | PoS, online, other and ATM cash transactions |
| Time Dimensions | Month and Year |

The dataset captures both transaction volumes and transaction values, allowing the analysis to examine activity from multiple perspectives.

---

## ⚙️ Methodology & Workflow

The project follows a structured data analytics workflow:

```text
         RBI Official Data Portal
                   |
                   ▼
          Monthly Excel Reports
                   |
                   ▼
             Data Collection
             & Web Scraping
                   |
                   ▼
          Data Extraction using
              Python & Pandas
                   |
                   ▼
         Data Cleaning & Standardization
                   |
                   ▼
          Banking Category Separation
                   |
            ┌──────┴──────┐
            ▼             ▼
      Payments Banks   Other Banks
            |             |
            └──────┬──────┘
                   ▼
        Exploratory Data Analysis
                   |
                   ▼
        Trend Analysis & Visualization
                   |
                   ▼
          Financial Insights
```

### 1. Data Collection

Monthly Excel reports were collected from the RBI's official statistics portal.

The collection process involved handling historical reports available in different Excel formats and organizing them into a structured directory.

### 2. Data Preprocessing

Raw RBI reports were not consistently structured across all years.

To address this, the preprocessing workflow involved:

- Identifying relevant banking records.
- Handling changes in column names and spreadsheet layouts.
- Standardizing column names across different reporting formats.
- Extracting month and year information from filenames.
- Separating Payments Banks from other banking categories.
- Combining monthly records into consolidated datasets.

### 3. Data Consolidation

The processed records were consolidated into two primary analytical datasets:

| Dataset | Records |
|---|---:|
| Payments Banks | 611 |
| Other Banks | 4,796 |

*These are the recorded dimensions of the consolidated DataFrames in the analysis notebook.*

### 4. Exploratory Data Analysis

The consolidated datasets serve as the foundation for exploring changes in banking infrastructure and payment activity over time.

The analysis uses Python-based data manipulation and visualization to investigate temporal patterns and differences across banking categories.

---

## 🛠️ Tech Stack

| Technology | Application |
|---|---|
| Python | Core programming and analysis |
| Pandas | Data manipulation, cleaning and consolidation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Plotly | Interactive visualizations |
| OpenPyXL | Reading Excel `.xlsx` files |
| xlrd | Reading legacy Excel `.xls` files |
| Jupyter Notebook | Analysis and experimentation |

---

## 📁 Repository Structure

```text
rbi_analysis/
│
├── RBI_Dataset/
│   ├── 2017/
│   ├── 2018/
│   ├── ...
│   └── 2026/
│
├── web_scraping.ipynb
│
├── master.ipynb
│
├── dataset_workbook.xlsx
│
└── README.md
```

| File / Directory | Description |
|---|---|
| `RBI_Dataset/` | Raw monthly RBI datasets organized by year |
| `web_scraping.ipynb` | Notebook for data collection |
| `master.ipynb` | Main data preprocessing, consolidation and analysis notebook |
| `dataset_workbook.xlsx` | Consolidated dataset workbook |

---

## 🚀 Getting Started

Follow these steps to explore the project locally.

### 1. Clone the repository

```bash
git clone https://github.com/shanvidixit1902/rbi_analysis.git
cd rbi_analysis
```

### 2. Create a virtual environment (recommended)

```bash
python -m venv venv
```

Activate it:

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn plotly openpyxl xlrd jupyter
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the analysis

Open `master.ipynb` and execute the notebook cells.

**Note:** The notebook expects the `RBI_Dataset/` directory to be available in the project root. Run the data collection workflow first if the required source files are not already present.

---

## 💡 Why This Project Matters

Beyond the technical aspects of data cleaning and visualization, this project explores an important question:

**How has India's banking and payment infrastructure evolved, and where do Payments Banks fit into that transformation?**

By bringing together years of regulatory data, the project creates a foundation for:

- Understanding the expansion of banking infrastructure.
- Comparing the operational footprint of different banking categories.
- Exploring the relationship between payment infrastructure and transaction activity.
- Identifying long-term changes in India's digital payment ecosystem.
- Supporting data-driven discussions around financial accessibility and banking evolution.

The project demonstrates how publicly available financial data can be transformed into a structured analytical resource.

---

## 🔮 Future Scope

There are several opportunities to extend this analysis:

- Develop an interactive Power BI dashboard for dynamic exploration.
- Introduce additional financial indicators and comparative performance metrics.
- Build year-over-year growth and compound annual growth rate (CAGR) analyses.
- Investigate relationships between payment infrastructure and transaction volumes.
- Automate monthly RBI data collection and dataset updates.
- Extend the analysis to additional payment systems and banking indicators.

---

## 📚 Data Attribution

All underlying banking statistics used in this project are sourced from publicly available reports published by the **Reserve Bank of India**.

Official source: [Reserve Bank of India – ATM, Acceptance Infrastructure and Card Statistics](https://www.rbi.org.in/scripts/ATMView.aspx)

This is an independent academic and analytical project. It is not affiliated with or endorsed by the Reserve Bank of India.

---

## 👩‍💻 Author

**Shanvi Dixit**

Data Analytics | Python | Financial Data Analysis

[GitHub Profile](https://github.com/shanvidixit1902)

---

<p align="center">
  <b>Turning financial data into meaningful insights.</b>
  <br/>
  If you find this project interesting, consider giving the repository a ⭐!
</p>
