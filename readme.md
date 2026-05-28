# E-Commerce Customer Segmentation — RFM Analysis

以 UCI Online Retail Dataset 為基礎，對英國電商的 4,338 位顧客進行 RFM 行為分群，並以 K-Means 交叉驗證分群結果的可信度，最終提供各客群的商業策略建議。

---

## 專案結構

```
├── 01_setup_and_eda.ipynb        # 資料清理與探索性分析（EDA）
├── 02_rfm_segmentation.ipynb     # RFM 計算、分群、K-Means 驗證
├── 03_Insights_Summary.ipynb     # 專案總結、策略建議
├── data/
│   └── retail.db                 # 清理後資料（SQLite）
├── requirements.txt
└── README.md
```

> 原始資料 `Online_Retail.xlsx` 因檔案大小未納入版本控制，
> 請至 [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/352/online+retail) 下載後放入專案根目錄。

---

## 分析流程

### Notebook 1：資料清理與 EDA

**資料清理**
- 刪除 CustomerID 空值（541,909 → 406,829 筆）
- 刪除 Quantity ≤ 0（退貨）與 UnitPrice ≤ 0
- 最終保留 397,884 筆，存入 SQLite（`data/retail.db`）

**EDA 關鍵發現**
- 2011 年 9–11 月營收明顯上升，推測與節慶備貨有關
- 營收與銷售數量相關係數 0.992，與單價相關係數 -0.132，**營收由數量驅動**
- Netherlands、EIRE、Australia 客單價分別為英國的 17、47、8 倍，推測為批發客戶

---

### Notebook 2：RFM 分群與 K-Means 驗證

**RFM 計算**（基準日：2011-12-10）

| 指標 | 定義 |
|------|------|
| Recency | 距最後購買天數（越少越好） |
| Frequency | 不重複發票數 |
| Monetary | 總消費金額（GBP） |

**切點選擇**

| 變數 | 方法 | 切點 |
|------|------|------|
| Recency | Empirical Quantile | 17, 50, 141.75 天 |
| Frequency | Empirical Quantile | 1, 2, 5 次 |
| Monetary | Log-Normal MLE | 311, 728, 1,704 GBP |

**RFM 分群結果（五群）**

| 客群 | 人數 | Recency | Frequency | Monetary |
|------|------|---------|-----------|----------|
| Champions | 451 | ~7 天 | ~6 次 | ~9,600 GBP |
| Loyal Customers | 822 | ~23 天 | ~6 次 | ~2,500 GBP |
| Potential Customers | 731 | ~25 天 | ~1 次 | ~900 GBP |
| At-Risk Customers | 401 | ~100 天 | ~16 次 | ~2,300 GBP |
| Churned Customers | 1,933 | ~165 天 | ~1 次 | ~600 GBP |

**K-Means 驗證**

手肘法與輪廓係數均建議 K=3 為統計最佳群數。額外以 K=5 對齊 RFM 五群進行交叉驗證：

- Champions 一致性 **86%**、Churned Customers 一致性 **99%**，標籤可信度高
- At-Risk 與 Churned 在特徵空間高度重疊，建議合併規劃召回策略

---

### Notebook 3：專案總結與策略建議

整合 EDA 與 RFM 發現，說明各客群特徵，並提出對應的行銷策略建議。詳見 `03_Insights_Summary.ipynb`。

---

## 環境設定

```bash
# 建立虛擬環境
python -m venv venv
venv\Scripts\activate        # Windows
source venv/bin/activate     # macOS / Linux

# 安裝套件
pip install -r requirements.txt
```

**主要套件版本**

| 套件 | 用途 |
|------|------|
| pandas | 資料處理 |
| scikit-learn | K-Means、PCA、StandardScaler |
| matplotlib / seaborn | 視覺化 |
| scipy | 分配檢驗 |
| openpyxl | 讀取 Excel |
| ipython-sql | Notebook 內執行 SQL |

---

## 方法論說明

**為什麼 RFM 不做 log 轉換，K-Means 要做？**

RFM 分位數分群基於排名（rank-based），對數值分佈形狀不敏感，無需轉換。K-Means 基於歐式距離，對偏態與量綱敏感，因此對 Frequency 與 Monetary 進行 log1p 轉換並標準化，兩者方法論本質不同，基準差異合理。

**分群結果能保證有效嗎？**

分群為描述性分析，不存在 ground truth。本專案透過 K-Means 交叉驗證提升結論可信度，但策略成效仍需透過後續 A/B 測試或行銷活動追蹤才能驗證。

---

## 資料來源

Daqing Chen, Sai Liang Sain, and Kun Guo (2012).
*Data mining for the online retail industry: A case study of RFM model-based customer segmentation using data mining.*
Journal of Database Marketing and Customer Strategy Management, 19(3), 197–208.

UCI Machine Learning Repository: https://archive.ics.uci.edu/dataset/352/online+retail