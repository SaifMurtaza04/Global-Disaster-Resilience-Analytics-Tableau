# 🌍 Global Disaster Resilience Analytics (Tableau Project)

This project presents a **data-driven analysis of global disaster resilience**, combining multiple datasets, engineered indicators, and interactive **Tableau dashboards** to explore disaster impact and recovery patterns across countries.

---

## 🚀 Project Overview

The objective of this project is to:

* Integrate multiple global datasets into a unified analytical model
* Engineer meaningful indicators for disaster impact and resilience
* Build composite indices for cross-country comparison
* Develop interactive Tableau dashboards for visualization

---

## 📁 Project Structure

```id="y2lm5q"
.
├── report.pdf / report.docx      # Final project report
├── code.ipynb                   # Data processing & feature engineering (reference)
├── Final_tableau.twb            # Tableau dashboard file
├── Merged_Data.csv              # Final fused dataset
├── WorldBank_Final.csv          # World Bank data
├── em-dat.xlsx                  # Disaster dataset
├── hdr-data.xlsx                # Human development data
├── wgidataset.xlsx              # Governance indicators
├── authors.txt
├── README.md
```

---

## 📊 Data Sources

The project integrates multiple global datasets (2000–2020):

* 🌪️ **EM-DAT** – Disaster records (losses, damages, events)
* 🌍 **UNDP HDI** – Human development indicators
* 🏛️ **World Governance Indicators (WGI)**
* 💰 **World Bank Data** – GDP, population, urbanization, etc.

---

## 🔄 Data Processing Pipeline

* Standardized country names across datasets
* Handled missing values (interpolation & defaults)
* Merged datasets using **country-year joins**
* Created a unified dataset with **36+ features** 

---

## 🧠 Feature Engineering

Key engineered features include:

* 📊 Disaster frequency
* 💸 Economic loss per event
* 📉 GDP recovery rate
* 🏙️ Infrastructure exposure
* ⚰️ Human loss ratio
* ⚖️ Severity weights by disaster type

---

## 📐 Index Construction

Five composite indices were developed:

* **DII** – Disaster Impact Index
* **RRS** – Resilience Recovery Score
* **CRI** – Composite Resilience Index
* **SEVI** – Socio-Economic Vulnerability Index
* **REI** – Recovery Efficiency Index

These indices quantify disaster impact, vulnerability, and recovery performance.

---

## 📊 Tableau Dashboards

Two interactive dashboards were created featuring:

* 🌍 Choropleth maps (global resilience distribution)
* 🧱 Treemaps (impact by country)
* 🫧 Packed bubbles (disaster mortality contribution)
* 📈 Time-series trends (recovery over time)
* 📊 Scatter plots (damage vs recovery)
* 🔲 Trellis charts (disaster type analysis)

---

## 🔍 Key Insights

* Developed countries show higher resilience due to governance and infrastructure
* High exposure regions suffer more without strong adaptive systems
* Economic strength and governance significantly affect recovery rates
* Disaster type impacts vary significantly (e.g., earthquakes vs floods)

---

## ⚠️ Limitations

* Missing or underreported disaster data
* Interpolated socio-economic values may smooth real trends
* Sensitivity of indices to extreme values

---

## 🚀 Future Improvements

* Integrate climate projections 🌡️
* Apply machine learning models for prediction 🤖
* Use satellite-based datasets 🛰️
* Improve weighting methodology

---

## 🛠️ Technologies Used

* **Python (Pandas, NumPy)**
* **Tableau (Visualization)**
* **Data Fusion & Feature Engineering**


