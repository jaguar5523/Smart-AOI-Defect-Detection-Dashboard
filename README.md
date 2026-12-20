# Smart-AOI-Defect-Detection-Dashboard
End-to-end AI visual defect detection (MobileNetV2) &amp; bilingual yield dashboard built with Python and Google Apps Script.
# 🏭 Smart AOI Defect Detection & Bilingual Yield Dashboard
### 智慧光學瑕疵檢測與雙語良率決策戰情室

![Python](https://shields.io)
![TensorFlow](https://shields.io)
![Google Apps Script](https://shields.io)
![Chart.js](https://shields.io)

> **🔗 Live Interactive Dashboard (線上互動戰情室展示):** [Click Here to View Live Web App]([請貼上你的AppsScript部署網址](https://script.google.com/macros/s/AKfycbzfv_C18jGRh7r1KPNPRX1q4sipy3BnAdlikSK2ak1uBl0DjTirHCL9Yz0UZ7Kiog/exec))  
> *(Note: Deployed via Google Apps Script. Supports real-time Machine ID & Shift filtering.)*

![Dashboard Preview](dashboard.png)

---

## 📌 1. Project Overview | 專案背景與目標

In modern semiconductor and precision manufacturing, Automated Optical Inspection (AOI) generates massive amounts of image and machine log data daily. However, fragmented data pipelines and manual spreadsheet reporting often delay root cause analysis (RCA).

**This end-to-end portfolio project** bridges **AI Computer Vision**, **Automated ETL Data Processing**, and **Executive Information Design** to transform raw inspection images into an actionable, bilingual web-based yield dashboard.

在現代半導體與精密製造產線中，自動光學檢測（AOI）每天產生大量影像與機台日誌。然而，數據孤島與人工整理報表往往導致異常根因分析（RCA）延遲。**本專案建置了一套端到端（End-to-End）自動化流程**，整合 AI 影像辨識、Python 數據清洗與網頁互動視覺化，協助管理層即時掌握良率並定位異常機台。

---

## 🏗️ 2. System Architecture & Workflow | 系統架構與資料流

```text
[1. Kaggle Industrial Images] ──► [2. Google Colab (MobileNetV2)] ──► ai_inspection_results.csv
         (200 Images)                     (Edge-Ready AI Model)                 │
                                                                                ▼
[4. Google Apps Script Web App] ◄── [3. Google Sheets Database] ◄── [Python Pandas ETL & KPIs]
 (Interactive Bilingual UI)          (Master_AOI_Dashboard)          (Merged with Production Log)
```

1. **AI Vision Classification (Google Colab / TensorFlow):** Trained a lightweight **MobileNetV2** transfer learning model on CPU to classify industrial casting parts (`OK` vs. `Defect`), achieving **85.0% validation accuracy** and batch-exporting confidence scores.
2. **Automated Data Integration & KPI Calculation (Python Pandas):** Merged AI inference results with simulated MES production logs (`Machine_ID`, `Shift`, `Unit_Loss_USD`). Automated the calculation of industry-standard AOI metrics: **Actual Yield**, **Overkill Rate**, and **Escape Rate**.
3. **Interactive Web Dashboard (Google Apps Script + Chart.js):** Designed a clean, grid-aligned bilingual executive dashboard featuring dynamic slicers, automated anomaly alert banners, and traceability logs.

---

## 📊 3. Key Metrics & Root Cause Insights | 核心指標與數據洞察

Based on the integrated dataset of **200 inspection records** (`100 OK` / `100 Defect`):

| Metric (核心指標) | Result (數據表現) | Business & Engineering Significance (實務意義) |
| :--- | :--- | :--- |
| **Validation Accuracy (模型驗證準確率)** | **85.0%** | Trained purely on CPU, proving feasibility for low-cost Edge device deployment. |
| **Overall Inference Accuracy (全體推論準確率)** | **83.0%** | Consistent performance across 200 sequential production samples (`True Pass` + `True Catch`). |
| **Overkill Rate (過殺率 / 良品誤判)** | **2.0%** | Minimizes unnecessary manual re-inspection and prevents production bottlenecks. |
| **Total Scrap Loss (總報廢損失估算)** | **\$2,695 USD** | Quantifies financial impact to prioritize engineering maintenance resources. |

### 🔍 Actionable Root Cause Discovery (異常根因發現):
* **Anomaly Spike:** Cross-tabulation and visual charts immediately pinpointed **Machine_B during Night Shift** as the primary anomaly source (40 defect units logged).
* **Pareto Principle (80/20 Rule):** **Scratch (刮傷)** accounted for the highest financial scrap loss among all defect modes (`Scratch`, `Dent`, `Crack`), prompting a targeted recommendation for immediate preventive maintenance (PM) on Machine_B.

---

## 🎨 4. Design & Engineering Highlights | 跨領域設計與技術亮點

* **Information Design & Visual Hierarchy:** Applied graphic design grid systems and intentional color coding—using **Navy Blue (`#1B365D`)** for baseline operations and reserving **Coral Red (`#E63946`)** strictly for high-risk anomalies—to reduce executive decision-making time.
* **Resilient Data Pipeline (Troubleshooting):** Resolved data schema inconsistencies (case normalization, timestamp serialization, and loop indexing) between Python and Google Apps Script to ensure 100% data integrity.
* **Bilingual Accessibility:** Built with full English/Traditional Chinese terminology tailored for cross-functional global teams.

---

## 📂 5. Repository Files | 專案檔案說明

* `Step2_AI_Defect_Detection.ipynb`: MobileNetV2 model training & batch inference script (Google Colab).
* `Step3_Fix_and_Merge.ipynb`: Production log generation, Pandas data cleaning, Overkill/Escape KPI calculation & Excel export.
* `production_log.csv` & `ai_inspection_results.csv`: Input datasets (200 records).
* `Code.gs` & `Index.html`: Google Apps Script backend API and responsive frontend web dashboard.
* `dashboard_preview.png`: Full preview of the deployed bilingual web dashboard.

---

## 👤 About the Author | 關於作者

**Bilingual Data & Visual Specialist** | *Applied English Background • Graphic Design • AI Smart Manufacturing*  
Combining cross-cultural English communication, visual information design, and Python/AI data integration to drive operational efficiency and data-driven decision-making.
