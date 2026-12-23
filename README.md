# 智慧光學瑕疵檢測與雙語良率決策戰情室
# Smart AOI Defect Detection & Bilingual Yield Decision Dashboard

> 用 AI 判讀鑄件影像是否有瑕疵，再用中英雙語戰情室找出最該優先檢查的機台與班別。
> AI classifies casting images as OK or defective, and a bilingual dashboard shows which machine and shift to check first.

`Python` · `TensorFlow / MobileNetV2` · `Google Colab` · `Google Sheets` · `Google Apps Script`

---

## 1. 專案簡介｜Overview

本專案串起一條完整流程：產線紀錄（模擬）→ AI 影像檢測 → 資料整合 → 網頁戰情室。
This project covers the full pipeline: production log (simulated) → AI image inspection → data integration → web dashboard.

> **資料性質｜Data notice**：影像由模型實際推論；機台、班別、時間、瑕疵類型與損失金額為**模擬數據**。
> Image predictions come from the model. Machine, shift, time, defect type and loss amounts are **simulated**.

---

## 2. 核心亮點與 KPI｜Highlights & KPIs

### AI 檢測成績｜Model performance

| 指標 Metric | 測試圖 651 張<br>651 test images | 戰情室 200 筆<br>200 dashboard records |
| :--- | :---: | :---: |
| 準確率 Accuracy | **98.6%** (642/651) | 97.0% (194/200) |
| 瑕疵檢出率 Defect recall | **99.3%** (450/453) | 100% (36/36) |
| 漏殺率 Escape rate | **0.7%** (3/453) | 0% (0/36) |
| 誤判率（過殺）False-alarm (overkill) rate | **3.0%** (6/198) | 3.7% (6/164) |

200 筆是從 651 張中抽出的子集，評估模型時請以 **651 張**為準。
The 200 records are a subset of the 651 images. Use the **651-image** figures to judge the model.

### 產線指標（模擬）｜Production metrics (simulated)

| 指標 Metric | 數值 Value |
| :--- | :---: |
| 良率 Yield | **82.0%** (164/200) |
| 報廢金額 Scrap loss | **USD 1,045**（36 件瑕疵 defects） |
| 最高風險組合 Highest-risk combination | **Machine_B × Night_Shift：74.1%** (20/27) |
| 相較其他組合 Versus all others | **8.0 倍 (8.0×)**；其他 others 16/173 |

> Machine_B 夜班的高瑕疵率是模擬資料**刻意設定**的產線痛點，用來展示戰情室能否找出它。
> The high defect rate on Machine_B at night was **deliberately built into** the simulated data, to show that the dashboard surfaces it.

### 亮點｜Highlights

| 中文 | English |
| :--- | :--- |
| 訓練集與測試集分開，並排除兩邊內容完全相同的 64 張圖 | Separate train and test sets; 64 byte-identical images removed from testing |
| 遷移學習（MobileNetV2）加上 EarlyStopping | Transfer learning (MobileNetV2) with EarlyStopping |
| 戰情室中英雙語切換，可依日期、機台、班別、站點篩選 | Chinese/English toggle; filter by date, machine, shift and station |
| KPI 附 95% 信賴區間，避免小樣本誤導 | KPIs show 95% confidence intervals to flag small samples |
| 自動資料健檢：缺欄位、重複編號、異常標籤、分類不一致 | Built-in data checks: missing columns, duplicate IDs, bad labels, inconsistent outcomes |

---

## 3. 系統架構／資料流｜Architecture & Data Flow

```mermaid
flowchart TD
    A["Step 1<br/>模擬產線紀錄 Simulated log"] -->|production_log.csv| B
    I["casting_data<br/>影像 Images"] --> B["Step 2<br/>AI 訓練與推論 Train & infer"]
    B -->|ai_inspection_results.csv| C["Step 3<br/>資料整合 Merge & KPI"]
    A -->|production_log.csv| C
    C -->|Master_AOI_Dashboard_Data.xlsx| D["Google Sheets<br/>分頁 Tab: AOI_Master_Data"]
    D --> E["Code.gs<br/>讀取與健檢 Read & validate"]
    E --> F["Index.html<br/>雙語戰情室 Bilingual dashboard"]
    B -.-> M["aoi_defect_model.keras"]
```

### 模型設定｜Model setup

| 項目 Item | 設定 Setting |
| :--- | :--- |
| 模型 Model | MobileNetV2（ImageNet 預訓練 pretrained，底層凍結 base frozen） |
| 輸入 Input | 224 × 224，像素除以 255 (pixels / 255) |
| 訓練資料 Training data | OK 2,875、Defect 3,758（80% 訓練 train / 20% 驗證 validation） |
| 測試資料 Test data | OK 262、Defect 453；排除重複後 after de-duplication：OK 198、Defect 453 |
| 訓練輪數 Epochs | 最多 up to 10（EarlyStopping patience = 3） |
| 判定門檻 Threshold | 0.5 |

---

## 4. 目錄結構｜Repository Structure

```text
.
├── 01_Images/
│   ├── casting_data/          # 目前使用 In use: training/、test/（各含 ok_front/、def_front/）
│   └── casting_512x512/       # 舊版素材 Legacy, not used
├── 02_Data/
│   ├── Step1_Generate_Production_Data.ipynb
│   ├── Step2_AI_Defect_Detection.ipynb
│   ├── Step3_Data_Integration_and_KPI.ipynb
│   ├── production_log.csv
│   ├── ai_inspection_results.csv
│   ├── Master_AOI_Dashboard_Data.xlsx
│   └── aoi_defect_model.keras
├── 03_GAS_Dashboard/          # v1，保留對照 Kept for comparison
│   ├── Code.gs
│   └── Index.html
├── 03_GAS_Dashboard_v2/       # v2，部署用 Deploy this one
│   ├── Code.gs
│   └── Index.html
└── README.md
```

---

## 5. 快速開始｜Quick Start

### 只看戰情室｜Dashboard only

使用現成的 Excel，不需重新訓練模型。
Uses the included Excel file; no model training needed.

| # | 中文 | English |
| :-: | :--- | :--- |
| 1 | 將 `02_Data/Master_AOI_Dashboard_Data.xlsx` 上傳到 Google 雲端硬碟，選「檔案 → 儲存為 Google 試算表」 | Upload the Excel file to Google Drive, then **File → Save as Google Sheets** |
| 2 | 確認分頁名稱為 `AOI_Master_Data` | Check the tab is named `AOI_Master_Data` |
| 3 | 開啟「擴充功能 → Apps Script」 | Open **Extensions → Apps Script** |
| 4 | 貼上 v2 的 `Code.gs`；新增名為 `Index` 的 HTML 檔並貼上 `Index.html` | Paste v2 `Code.gs`; add an HTML file named `Index` and paste `Index.html` |
| 5 | 執行函式 `testReadData` 對帳 | Run `testReadData` to verify |
| 6 | 「部署 → 新增部署作業 → 網頁應用程式」 | **Deploy → New deployment → Web app** |

`testReadData` 預期結果｜Expected result:

```text
總筆數 Total rows      : 200
True_Pass              : 158
True_Catch             : 36
Overkill_FalseAlarm    : 6
資料健檢 Data checks   : 全部為 0 (all 0)
```

### 重現完整流程｜Reproduce the pipeline

**準備｜Setup**：在 Google 雲端硬碟建立下列路徑，放入 `01_Images/casting_data/` 與 `02_Data/`。
Create this folder in Google Drive and copy `01_Images/casting_data/` and `02_Data/` into it.

```text
/content/drive/MyDrive/AI_Defect_Dashboard_Project/
```

主要套件｜Main packages: `pandas`, `numpy`, `tensorflow`, `openpyxl`

| 順序 Order | Notebook | 環境 Environment | 產出 Output |
| :-: | :--- | :--- | :--- |
| 1 | `Step1_Generate_Production_Data.ipynb` | 本機或 Colab / Local or Colab | `production_log.csv` |
| 2 | `Step2_AI_Defect_Detection.ipynb` | Colab (GPU) | `aoi_defect_model.keras`、`ai_inspection_results.csv` |
| 3 | `Step3_Data_Integration_and_KPI.ipynb` | Colab | `Master_AOI_Dashboard_Data.xlsx` |

> 重新訓練後，成績可能與上表略有不同。
> Retraining may give slightly different results from those above.

---

## 6. 限制與未來優化｜Limitations & Next Steps

### 限制｜Limitations

| 中文 | English |
| :--- | :--- |
| 產線紀錄與損失金額為模擬數據 | Production records and loss amounts are simulated |
| 只能排除內容完全相同的圖片；相似照片仍可能同時出現在訓練與測試集 | Only byte-identical duplicates are removed; near-duplicates may remain across train and test |
| 只做 OK / Defect 二分類；瑕疵類型並非 AI 判定 | Binary OK/Defect only; defect types are not predicted by the AI |
| 高風險警示 `Risk_Alert` 是人工規則，不是 AI 預測 | `Risk_Alert` is a hand-written rule, not an AI prediction |
| 判定門檻固定為 0.5 | The decision threshold is fixed at 0.5 |
| 戰情室 v2 已用模擬的 GAS 環境在本機測試 | Dashboard v2 was tested locally against a simulated GAS environment |

### 未來優化｜Next steps

| 中文 | English |
| :--- | :--- |
| 依漏殺與過殺成本，用驗證集調整門檻 | Tune the threshold on validation data, based on escape and overkill costs |
| 改用官方 `preprocess_input` 做影像前處理並比較 | Compare against the official `preprocess_input` preprocessing |
| 與 MobileNetV3、V4 比較準確度與推論速度 | Benchmark MobileNetV3 and V4 for accuracy and speed |
| 檢查並排除相似圖片 | Detect and remove near-duplicate images |
| 串接真實產線資料 | Connect to real production data |
