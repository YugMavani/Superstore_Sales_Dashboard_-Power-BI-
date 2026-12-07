<div align="center">

# -- ! Superstore Sales Dashboard ! --
### *Interactive Power BI Dashboard for Sales, Profit, Quantity & Shipping Analysis*

<br/>

> *"Data is only as useful as the story it tells — build dashboards that make the numbers speak."*

</div>

---

## 📋 Table of Contents

- [📌 Overview](#-overview)
- [🎯 Problem Statement](#-problem-statement)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🎬 Video Explanation](#-video-explanation)
- [🖼️ Dashboard Output](#️-dashboard-output)
- [🔄 Project Workflow](#-project-workflow)
- [📊 Dashboard Components](#-dashboard-components)
- [🗃️ Data Fields Used](#️-data-fields-used)
- [🛠️ Tech Stack](#️-tech-stack)
- [📈 Results & Insights](#-results--insights)
- [▶️ How to Open the Dashboard](#️-how-to-open-the-dashboard)
- [🏆 Advantages](#-advantages)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 📌 Overview

The **Superstore Sales Dashboard** is an interactive **Power BI** report that analyses retail sales performance for *The SuperStore*. It brings together key business metrics — **sales, profit, quantity, discount and shipping** — into a single, easy-to-read page with a consistent red theme.

This project is designed to:
- Summarise overall business performance using KPI cards
- Compare sales across product categories
- Compare profit across regions
- Track monthly quantity trends across the year
- Understand how orders are distributed across shipping modes
- Let users explore the data interactively using **Region** and **Sub Category** slicers

### 🔗 Quick Links

| Resource | Link |
|----------|------|
| 🎬 Video Explanation | [Watch on Google Drive](https://drive.google.com/drive/folders/1kOGn0oAMUdpWgpNumIKPp-U0HEr80kvc?dmr=1&ec=wgc-drive-hero-goto) |
| 📷 Output Photo | [View on Google Drive](https://drive.google.com/file/d/1uVcAfsvaiCtfvx2ny_E8nvItnHeGZ4xa/view?usp=sharing) |
| 📊 Power BI File | [`Superstore_Sales_Dashboard.pbix`](Superstore_Sales_Dashboard.pbix) |

---

## 🎯 Problem Statement

> **Objective:** Build an interactive Power BI dashboard that turns raw Superstore sales data into clear, actionable business insights.

A retail business needs to quickly answer questions such as: *Which category sells the most? Which region earns the most profit? When does demand peak? How are orders being shipped?* This dashboard answers all of them on one page.

| 📂 Visual | 📄 Type | 🔍 Description |
|-----------|---------|----------------|
| Total Sales | KPI Card | Overall sales value |
| Average Discount | KPI Card | Average discount given |
| Total Quantity | KPI Card | Total units sold |
| Total Profit | KPI Card | Overall profit earned |
| Total Sales by Category | Bar Chart | Sales comparison across product categories |
| Total Profit by Region | Column Chart | Profit comparison across regions |
| Total Quantity (Monthly) | Area Chart | Month-wise quantity trend |
| Total Ship Mode | Pie Chart | Share of orders by shipping mode |
| Region / Sub Category | Slicers (Dropdown) | Interactive filters for the whole page |

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 📌 **KPI Cards** | Four headline metrics visible at a glance |
| 📊 **Category Analysis** | Horizontal bar chart comparing Furniture, Office Supplies and Technology |
| 🌍 **Regional Profit** | Column chart ranking West, East, South and Central |
| 📈 **Monthly Trend** | Smooth area chart with data labels from January to December |
| 🥧 **Ship Mode Split** | Pie chart showing Standard, Second, First Class (and more) shares |
| 🎛️ **Interactive Slicers** | Filter every visual by Region and Sub Category |
| 🎨 **Custom Theme** | Consistent red colour palette with the SuperStore logo |
| 🖥️ **Single-Page Layout** | Clean, card-based design with no clutter |

---

## 🏗️ Project Structure

```
📦 superstore-sales-dashboard/
│
├── 📊 Superstore_Sales_Dashboard.pbix   ← Power BI report file
│
├── 🖼️ Output_of_Dashboard.png           ← Screenshot of the final dashboard
│
└── 📄 README.md                         ← Project documentation
```

| File | Description |
|------|-------------|
| [`Superstore_Sales_Dashboard.pbix`](Superstore_Sales_Dashboard.pbix) | The complete Power BI dashboard (open with Power BI Desktop) |
| [`Output_of_Dashboard.png`](Output_of_Dashboard.png) | Static image of the dashboard output |

---

## 🎬 Video Explanation

A complete walkthrough of the dashboard — how it was built and how to read each visual — is available here:

### 👉 [▶️ Watch the Video Explanation on Google Drive](https://drive.google.com/drive/folders/1kOGn0oAMUdpWgpNumIKPp-U0HEr80kvc?dmr=1&ec=wgc-drive-hero-goto)

---

## 🖼️ Dashboard Output

<div align="center">

[![Superstore Sales Dashboard Output](Output_of_Dashboard.png)](https://drive.google.com/file/d/1uVcAfsvaiCtfvx2ny_E8nvItnHeGZ4xa/view?usp=sharing)

*Final output of the Superstore Sales Dashboard built in Power BI — click the image to open the full-size photo on Google Drive*

### 🔗 [📷 View Output Photo on Google Drive](https://drive.google.com/file/d/1uVcAfsvaiCtfvx2ny_E8nvItnHeGZ4xa/view?usp=sharing)

</div>

---

## 🔄 Project Workflow

```
Raw Superstore Data
        │
        ▼
┌─────────────────────────────┐
│  Load Data into Power BI    │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│  Clean & Transform Data     │  ← Power Query
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│  Create Measures (Sales,    │
│  Profit, Quantity, Discount)│  ← DAX
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│  Build Visuals & Slicers    │
└──────────────┬──────────────┘
               ▼
┌─────────────────────────────┐
│  Apply Theme, Logo & Layout │
└──────────────┬──────────────┘
               ▼
     Final Interactive Dashboard ✅
```

---

## 📊 Dashboard Components

### 📌 1. KPI Cards

| KPI | Value |
|-----|-------|
| 💰 Total Sales | **1,867.55K** |
| 🏷️ Average Discount | **1.30K** |
| 📦 Total Quantity | **31,129** |
| 📈 Total Profit | **226.10K** |

---

### 📊 2. Total Sales by Category *(Bar Chart)*

| Category | Total Sales |
|----------|-------------|
| 🪑 Furniture | 442.809K |
| 🖊️ Office Supplies | 350.005K |
| 💻 Technology | 261.086K |

---

### 🌍 3. Total Profit by Region *(Column Chart)*

| Region | Total Profit |
|--------|--------------|
| West | 31,870.4454 |
| East | 24,471.9002 |
| South | 16,226.7589 |
| Central | 10,587.8242 |

---

### 📈 4. Total Quantity by Month *(Area Chart)*

| Month | Qty | Month | Qty |
|-------|-----|-------|-----|
| January | 120 | July | 268 |
| February | 101 | August | 246 |
| March | 247 | September | 451 |
| April | 214 | October | 302 |
| May | 257 | November | 518 |
| June | 245 | December | 499 |

---

### 🥧 5. Total Ship Mode *(Pie Chart)*

| Ship Mode | Share |
|-----------|-------|
| 🚚 Standard Class | 62.2% |
| 📦 Second Class | 19.5% |
| ⚡ First Class | 13.5% |
| 🔹 Other (remaining slice) | ~4.8% |

---

### 🎛️ 6. Slicers

| Slicer | Purpose |
|--------|---------|
| 🌍 **Region** | Filter all visuals by region (default: *All*) |
| 🗂️ **Sub Category** | Filter all visuals by product sub-category (default: *All*) |

---

## 🗃️ Data Fields Used

| Field | Used In |
|-------|---------|
| `Sales` | Total Sales card, Sales by Category, Ship Mode pie |
| `Profit` | Total Profit card, Profit by Region |
| `Quantity` | Total Quantity card |
| `Discount` | Average Discount card |
| `Category` | Sales by Category bar chart |
| `Region` | Profit by Region chart, Region slicer |
| `Sub Category` | Sub Category slicer |
| `Ship Mode` | Ship Mode pie chart |
| `Order Date` / `Ship Date` | Monthly trend (area chart) |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| 📊 **Power BI Desktop** | Dashboard design and report building |
| 🔧 **Power Query** | Data loading, cleaning and transformation |
| 🧮 **DAX** | Measures and calculations for KPIs |
| 🗃️ **Superstore Dataset** | Source data for sales, profit, quantity and shipping |
| 🎨 **Custom Theme** | Red colour palette and SuperStore logo branding |

---

## 📈 Results & Insights

- 🪑 **Furniture** is the top-selling category (442.809K), followed by Office Supplies and Technology.
- 🌍 **West** is the most profitable region (≈ 31.9K), while **Central** is the lowest (≈ 10.6K).
- 📈 **Quantity sold is highest in November (518) and December (499)**, with a strong secondary peak in September (451) — indicating a clear year-end demand surge.
- 📉 **February is the weakest month** (101 units sold).
- 🚚 **Standard Class dominates shipping** with 62.2% of orders.
- 💵 Overall, the store generated **1,867.55K in sales** and **226.10K in profit** on **31,129 units**.

---

## ▶️ How to Open the Dashboard

1. Download or clone this repository.
2. Install **[Power BI Desktop](https://powerbi.microsoft.com/desktop/)** (free, Windows).
3. Double-click **`Superstore_Sales_Dashboard.pbix`** to open it.
4. Use the **Region** and **Sub Category** dropdowns to filter the visuals.
5. Prefer a quick look? View the [output photo](https://drive.google.com/file/d/1uVcAfsvaiCtfvx2ny_E8nvItnHeGZ4xa/view?usp=sharing) or watch the [video explanation](https://drive.google.com/drive/folders/1kOGn0oAMUdpWgpNumIKPp-U0HEr80kvc?dmr=1&ec=wgc-drive-hero-goto).

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 🎓 **Beginner Friendly** | Covers KPIs, charts, slicers and theming in one project |
| 🖱️ **Interactive** | Slicers let users drill into any region or sub-category instantly |
| 👀 **At-a-Glance Insights** | Key business answers visible on a single page |
| 🎨 **Consistent Design** | Unified red theme with brand logo for a professional look |
| 🧪 **Extensible** | Easy to add new visuals such as Sales vs Profit by Sub-Category, year filters or maps |
| 📚 **Educational** | Demonstrates the full workflow: load → transform → model → visualise |

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for full details.

```
MIT License — Free to use, modify, and distribute with attribution.
```

---

## 👤 Author

<div align="center">

### Yug Mavani

[![GitHub](https://img.shields.io/badge/GitHub-yourhandle-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/)

> *"Every dataset has a story — build the dashboard that tells it."*

**🎓 Role:** Engineering Student | Data Visualisation Enthusiast \
**📍 Location:** India \
**🛠️ Skills:** Power BI · DAX · Power Query · Data Visualisation · Data Analysis

</div>

---

## 🙏 Acknowledgements

- 📊 [Microsoft Power BI Documentation](https://learn.microsoft.com/power-bi/) — Official Power BI guides
- 🧮 [DAX Guide](https://dax.guide/) — DAX function reference
- 🛒 Superstore Sales Dataset — Sample retail dataset used for analysis
- 📖 [Kaggle Learn](https://www.kaggle.com/learn) — Data analysis and visualisation courses
- 💬 [Stack Overflow Community](https://stackoverflow.com/) — Problem-solving support

---

<div align="center">

---

*Made with ❤️ and ☕ — Last updated: 06 December, 2026*

</div>
