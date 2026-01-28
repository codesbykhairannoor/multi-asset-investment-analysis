
<h1 align="center">📈 Multi-Asset Quantitative Investment Analysis (2022–2024)</h1>

<p align="center">
  <i>Automated data pipeline and quantitative benchmarking of 50+ global financial instruments.</i>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-Quantitative_Finance-gold?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Data-Cleaning-blue?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Library-Pandas-150458?style=flat-square&logo=pandas" />
  <img src="https://img.shields.io/badge/Library-NumPy-013243?style=flat-square&logo=numpy" />
  <img src="https://img.shields.io/badge/Visualization-Matplotlib-11557C?style=flat-square" />
  <img src="https://img.shields.io/badge/Analysis-Sharpe_Ratio-success?style=flat-square" />
</p>

---

## 🔬 Executive Summary

This research project provides a rigorous **Quantitative Analysis** of the global financial landscape between **2022 and 2024**. During this period of high inflation, interest rate hikes, and geopolitical shifts, understanding asset correlation and risk-adjusted returns became paramount.

By leveraging **Automated Data Pipelines**, I've extracted and processed historical data for over **50 instruments** across diverse classes, including:
- **Equities:** S&P 500, NASDAQ, and IDX (Indonesia Stock Exchange) Blue-chip stocks.
- **Crypto-Assets:** Tier-1 assets (BTC, ETH) and market-cap leaders.
- **Commodities & Bonds:** Gold, Oil, and Government Treasury yields.

The objective is to determine which asset classes provided the most resilient returns relative to their volatility using institutional-grade financial metrics.

---

## 🚀 Technical Core Capabilities

### 1. Automated ETL Pipeline (Extract, Transform, Load)
Unlike static datasets, this project utilizes a custom **Web Scraping Engine** built with Python. 
- **Dynamic Scraping:** Navigates complex financial HTML structures using `BeautifulSoup4`.
- **API Integration:** Fallback mechanisms to RESTful financial APIs for high-precision price action.
- **Data Integrity:** Implements rigorous data cleaning to handle stock splits, missing ticks, and currency conversions.

### 2. Quantitative Financial Modeling
I applied mathematical frameworks to normalize performance data:
- **CAGR (Compound Annual Growth Rate):** To assess smoothed annual returns.
- **Sharpe Ratio:** To calculate the excess return per unit of deviation (Risk-Adjusted Return).
- **Volatility (Standard Deviation):** To quantify market risk and price fluctuations.
- **YoY (Year-over-Year) Growth:** For granular periodic performance tracking.

### 3. Exploratory Data Visualization
Using `Seaborn` and `Matplotlib`, I engineered a series of heatmaps and line plots that visualize:
- Cumulative returns over a 3-year horizon.
- Asset correlation matrices (identifying hedges vs. speculative assets).
- Drawdown analysis during market corrections.

---

## 🛠️ The Stack

```python
# Technical Environment
Project_Architecture = {
    "Core": "Python 3.10 (High-performance Data Handling)",
    "Manipulation": ["Pandas (DataFrame Operations)", "NumPy (Vectorized Math)"],
    "Scraping_Engine": ["BeautifulSoup4", "Requests", "LXML Parser"],
    "Visual_Intelligence": ["Matplotlib (Static Plots)", "Seaborn (Statistical Graphics)"],
    "Notebook": "Jupyter (Interactive Documentation)"
}

```

---

## 📦 Project Architecture

```txt
investment-analysis/
 ┣ 📂 core/
 ┃ ┣ 📜 scraper.py           # Logic for data extraction
 ┃ ┗ 📜 processor.py         # Data cleaning & normalization logic
 ┣ 📂 data/
 ┃ ┣ 📜 raw_assets.csv       # Unprocessed scraped data
 ┃ ┗ 📜 refined_metrics.csv  # Final processed results
 ┣ 📂 notebooks/
 ┃ ┗ 📜 main_analysis.ipynb  # Comprehensive Research & Visualization
 ┣ 📜 requirements.txt       # Dependency manifest
 ┗ 📜 README.md              # Project Documentation

```

---

## 📑 Analytical Workflow

```mermaid
graph TD
    A[Scraping Engine] -->|Unstructured Data| B(Preprocessing & Cleaning)
    B -->|Time-Series Alignment| C{Quantitative Engine}
    C -->|Calculate CAGR| D[Result Aggregator]
    C -->|Calculate Sharpe| D
    C -->|Calculate Volatility| D
    D -->|Plotting| E[Visual Reports]
    E -->|Final Conclusion| F[Asset Performance Rankings]

```

---

## 🎯 Key Findings (2022–2024)

* [x] **Sector Decoupling:** Analysis proved that Commodities (Gold/Oil) acted as a primary hedge during the 2022 Tech sell-off.
* [x] **Crypto Volatility:** Despite high CAGR, BTC/ETH showed Sharpe Ratios that were highly sensitive to interest rate pivots.
* [x] **IDX Resilience:** Identified specific Indonesian Blue-chips that outperformed S&P 500 components in dividend yield and stability.

---

## 🚦 Installation & Usage

1. **Clone the repository:**
```bash
git clone [https://github.com/your-username/investment-analysis.git](https://github.com/your-username/investment-analysis.git)

```


2. **Install Dependencies:**
```bash
pip install -r requirements.txt

```


3. **Run the Analysis:**
Open `main_analysis.ipynb` in Jupyter and execute all cells to reproduce the findings.

---

<p align="center">
<b>Developed by Khairan Noor</b>




<sub>FinTech Enthusiast | Full Stack Developer | Data Researcher</sub>
</p>

```
