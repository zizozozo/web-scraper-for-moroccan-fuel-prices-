# web-scraper-for-moroccan-fuel-prices-
# Automated Data Scraping & High-Precision Visualization Pipeline for Fuel Distribution Pricing

An automated data engineering pipeline written in Python designed to extract, sanitize, serialize, and visually analyze regional fuel distribution metrics in Morocco. This tool targets localized pricing disparities, parsing structured DOM elements and standardizing raw tabular data for downstream analytics.

## 1. Project Overview

Retail fuel markets display sharp geographical volatility due to logistical supply chain overheads, port proximity, and localized distribution networks. This project implements an automated Extract-Transform-Load (ETL) routine that:
1. **Extracts** live raw HTML tabular data without relying on static external datasets.
2. **Transforms** and sanitizes non-standardized localized string formatting into clean floating-point numerical arrays.
3. **Loads** the normalized data directly into flat serialized storage formats (`.csv`) and exports a high-resolution localized price distribution chart.

---

## 2. Data Engineering & Sanitization Pipeline

The core execution pipeline (`fuel_scraper.py`) processes raw web data through several strict validation and isolation stages:

* **In-Memory Stream Parsing:** Utilizes `io.StringIO` to transition raw web server responses into isolated virtual file streams, mitigating disk I/O latency during dataframe initialization via Pandas.
* **Data Sanitization Wrapper:** Automated string scrubbing filters out non-numeric currency suffixes (`DH`, `L`, `/`), standardizes floating-point decimal indicators (`.`), and flushes leading or trailing whitespace metrics.
* **Data Type Enforcement:** Explicitly coerces categorical text parameters into structural floats while mapping an isolated execution timestamp (`YYYY-MM-DD`) onto every batch entry to ensure complete analytical reproducibility over temporal tracking loops.

---


## 3. Execution & Installation

### Prerequisites
Ensure your local Python environment has the necessary tracking, parsing, and serialization libraries installed:

```bash
pip install requests beautifulsoup4 pandas matplotlib numpy
```
Run the Pipeline
Execute the script from your terminal to trigger the web request, data sanitization, and visualization generation:
```Bash
python fuel_scraper.py
```
## 4. Analytical Visualization & Resolution Tuning
Because regional fuel prices within a closed economy often vary by mere fractions of a currency unit, standard automated charting scales frequently flatten out critical data spikes.To overcome this, the visualization module dynamically isolates local extrema bounds ($y_{min}$, $y_{max}$) at runtime. It adjusts the vertical plotting limits using an optimized scalar offset and forces a tight interval grid tracking resolution fixed at exactly 0.1 DH/L.
