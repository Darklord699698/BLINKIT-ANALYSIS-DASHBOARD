# 🛒 Blinkit Analysis Dashboard (Power BI)

An interactive **Power BI** business intelligence dashboard analyzing Blinkit's grocery sales, customer ratings, item performance, and outlet metrics across tiers and sizes.

[![Tool](https://img.shields.io/badge/Tool-Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)]()
[![Data](https://img.shields.io/badge/Data-Excel_(.xlsx)-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)]()
[![GitHub Repo](https://img.shields.io/badge/GitHub-BLINKIT__ANALYSIS__DASHBOARD-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Darklord699698/BLINKIT_ANALYSIS_DASHBOARD)

---

## 📊 Key Performance Indicators (KPIs)

| Metric | Value |
| :--- | :--- |
| 💰 **Total Sales** | **$1.20M** |
| 📈 **Average Sales** | **$141** |
| 📦 **Number of Items** | **8,523** |
| ⭐ **Average Rating** | **3.9** |

---

## ✨ Dashboard Features & Visuals

### 🎛️ Interactive Filter Panel & Navigation
* **Slicers:** Filter the entire report dynamically by:
  * **Outlet Location Type** (Tier 1, Tier 2, Tier 3)
  * **Outlet Size** (Small, Medium, High)
  * **Item Type** (Fruits & Vegetables, Snack Foods, Household, Dairy, etc.)
* **Dynamic Metric Switcher:** Toggle between **Total Sales**, **Avg Sales**, **No of Items**, and **Avg Rating**.
* **Navigation Icons:** Quick-action sidebar icons for Home, Refresh, Calendar, and Info.

### 📈 Sales & Product Insights
* **🥛 Fat Content (Donut Chart):** Compares sales distribution between **Low Fat** and **Regular** products (`$776.32K` vs `$425.36K`).
* **🏪 Fat by Outlet (Clustered Bar Chart):** Breaks down Low Fat vs. Regular sales across **Tier 1**, **Tier 2**, and **Tier 3** outlets.
* **🛍️ Item Type Performance (Bar Chart):** Ranks all product categories by sales, led by **Fruits and Vegetables** and **Snack Foods** (`$0.18M` each).

### 🏢 Outlet & Regional Analysis
* **📅 Outlet Establishment (Area Chart):** Tracks total sales trend by establishment year (2011–2022), highlighting the peak in **2018 (`$205K`)**.
* **📐 Outlet Size (Donut Chart):** Shows sales contribution across **Medium** (`$507.89K`), **Small** (`$444.79K`), and **High** (`$248.99K`) outlets.
* **📍 Location Outlet (Funnel Chart):** Visualizes sales distribution across **Tier 3** (`$472.13K`), **Tier 2** (`$393.15K`), and **Tier 1** (`$336.40K`).
* **📋 Outlet Type Summary (Matrix Table):** Detailed breakdown of **Grocery Store**, **Supermarket Type1**, **Supermarket Type2**, and **Supermarket Type3** across *Total Sales*, *No of Items*, *Avg Sales*, *Avg Rating*, and *Item Visibility*.

---

## 📁 Repository Structure

```text
BLINKIT_ANALYSIS_DASHBOARD/
├── BlinkIT Grocery Data.xlsx          # Raw dataset
├── BLINKIT_ANALYSIS_DASHBOARD.pbix    # Power BI source file
├── BLINKIT_ANALYSIS_DASHBOARD.pdf     # Exported PDF report
├── *.png                              # Custom dashboard icons & assets
└── README.md
```

---

## 🚀 How to Use

1. **Clone or Download** this repository:
   ```bash
   git clone https://github.com/Darklord699698/BLINKIT_ANALYSIS_DASHBOARD.git
   ```
2. Open the **`.pbix`** file in **Microsoft Power BI Desktop**.
3. If prompted, update the data source path to point to your local copy of **`BlinkIT Grocery Data.xlsx`**.
4. Click **Refresh** to load the visuals and explore with the slicers.

*(You can also view the exported **`BLINKIT_ANALYSIS_DASHBOARD.pdf`** directly in the repository.)*

---

## 👤 Author

**Ujjwal Tomar**  
GitHub: [@Darklord699698](https://github.com/Darklord699698)