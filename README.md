<div align="center">

# 🗺️ SHAPE Framework: An Evidence-Based Adaptive Policy for Human Development and Economic Growth in Central Java

**Spatial Human Capital Adaptive Policy for Evidence-Based Development — 35 Regencies/Municipalities (*Kabupaten/Kota*) of Central Java**

[![R](https://img.shields.io/badge/Language-R_4.x-276DC3?style=for-the-badge&logo=r&logoColor=white)](https://www.r-project.org/)
[![R Markdown](https://img.shields.io/badge/Workflow-R_Markdown-165CAA?style=for-the-badge&logo=markdown&logoColor=white)](https://rmarkdown.rstudio.com/)
[![Spatial Econometrics](https://img.shields.io/badge/Method-GWR_Spatial_Modeling-0F766E?style=for-the-badge)]()
[![GitHub](https://img.shields.io/badge/Author-@qorinulhuda-181717?style=for-the-badge&logo=github)](https://github.com/qorinulhuda)

---

**Compiled by:** **Qorinul Huda**  
**Scope:** 35 Regencies/Municipalities (*Kabupaten/Kota*), Central Java Province (*Provinsi Jawa Tengah*)

</div>

---

## 📌 Introduction & Research Context

Human development serves as a foundational pillar for sustainable economic growth, strengthening labor productivity, household welfare, and regional competitiveness. In **Central Java (*Provinsi Jawa Tengah*)**, however, translating human development initiatives into equitable economic gains across **35 regencies and municipalities (*kabupaten/kota*)** remains a complex policy challenge due to pronounced disparities in economic structures, demographic dynamics, infrastructure readiness, and labor market absorption.

When regional development policies rely on uniform, top-down templates that treat space as homogeneous, interventions risk becoming misaligned with local needs—over-allocating resources where marginal returns are low or under-serving areas with distinct structural bottlenecks. Capturing spatial non-stationarity is therefore essential so that regional planners can evaluate how human development indicators operate across space rather than relying solely on global averages.

This repository documents the analytical workflow, empirical dataset, and policy framework investigating how human development and labor market indicators affect **Gross Regional Domestic Product (*Produk Domestik Regional Bruto* / PDRB)** across all **35 regencies/municipalities in Central Java** using **Geographically Weighted Regression (GWR)**. Based on the spatial heterogeneity identified in the empirical model, this study proposes the **SHAPE Framework** (*Spatial Human Capital Adaptive Policy for Evidence-Based Development*) as a structured, evidence-informed approach to designing adaptive regional development policies.

---

## 🔍 Key Empirical Findings (Central Java — 35 Kabupaten/Kota)

* **Spatially Significant Drivers of PDRB:** **Life Expectancy (*Usia Harapan Hidup* / UHH)**, **Labor Force / Employment (*Jumlah Tenaga Kerja*)**, and **Open Unemployment Rate (*Tingkat Pengangguran Terbuka* / TPT)** exhibit statistically significant effects on PDRB with distinct spatial variations across regions.
* **Non-Significant Spatial Predictors in the GWR Specification:** **Mean Years of Schooling (*Rata-rata Lama Sekolah* / RLS)**, **Per Capita Expenditure (*Pengeluaran per Kapita*)**, and **Number of Poor Population (*Jumlah Penduduk Miskin*)** do not show spatially significant effects on PDRB in this model.
* **Policy Implication:** Human development policies in Central Java should move away from uniform regional templates toward localized, spatially calibrated interventions tailored to each *kabupaten/kota* profile.

---

## 🏛️ The SHAPE Framework

To translate spatial econometric evidence into regional development planning, this study proposes the **SHAPE Framework** (*Spatial Human Capital Adaptive Policy for Evidence-Based Development*), integrating five pillars:

| Pillar | Core Focus | Role in Regional Development Planning |
| :--- | :--- | :--- |
| **S — Spatial Analysis** | Mapping local parameter heterogeneity across 35 *kabupaten/kota* | Identifies where health, labor, and employment indicators have stronger or weaker local impacts on PDRB |
| **H — Human Capital** | Targeted human development & workforce alignment | Prioritizes health longevity, workforce absorption, and skills aligned with local economic structures |
| **A — Adaptive Policy** | Differentiated, context-sensitive policy design | Replaces uniform mandates with region-specific strategies suited to local socioeconomic conditions |
| **P — Collaborative Governance** | Multi-stakeholder & cross-jurisdictional coordination | Aligns provincial and *kabupaten/kota* agencies, academic institutions, and local economic actors |
| **E — Evidence-Based Evaluation** | Empirical monitoring, iterative feedback & impact review | Grounds budget allocation, policy adjustments, and performance tracking in measurable indicators |

---

## 📂 Repository Structure

```text
├── RBI_50K_2023_Jawa Tengah.x26272   # Spatial / georeference dataset for Central Java (RBI 50K, 2023)
├── SDM_Jateng.xlsx                   # Secondary socioeconomic & human development dataset (35 kabupaten/kota)
├── Hasil Final SDM Jateng.Rmd        # R Markdown workflow for spatial / GWR analysis & SHAPE findings
├── SFA Jateng.Rmd                    # Companion R Markdown analytical script for Central Java
└── README.md                         # Repository documentation
```[cite: 3]

---

## 🛠️ Analytical Workflow & Reproducibility

### 1. Prerequisites
Ensure **R** and **RStudio** (with `rmarkdown`, `knitr`, `readxl`, and spatial modeling packages such as `spgwr` / `GWmodel` / `sf` as used in the `.Rmd` scripts) are installed:

```r
# Install core R Markdown and data import packages if needed
install.packages(c("rmarkdown", "knitr", "readxl", "tidyverse", "sf", "GWmodel"))
