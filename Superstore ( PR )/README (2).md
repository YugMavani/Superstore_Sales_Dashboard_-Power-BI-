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
- [📸 Dashboard Output](#-dashboard-output)
- [🎥 Explanation Video](#-explanation-video)
- [✨ Key Features](#-key-features)
- [🏗️ Project Structure](#️-project-structure)
- [🔄 Project Workflow](#-project-workflow)
- [📥 Part A — KPI Cards](#-part-a--kpi-cards)
- [📊 Part B — Visualizations](#-part-b--visualizations)
- [🎛️ Part C — Interactive Slicers](#️-part-c--interactive-slicers)
- [🛠️ Tech Stack](#️-tech-stack)
- [📈 Results & Insights](#-results--insights)
- [🏆 Advantages](#-advantages)
- [🚀 How to Run](#-how-to-run)
- [📄 License](#-license)
- [👤 Author](#-author)
- [🙏 Acknowledgements](#-acknowledgements)

---

## 📌 Overview

The **Superstore Sales Dashboard** is an interactive **Power BI** report that analyses the sales performance of a retail store. It combines KPI cards, bar, column, area and pie charts with dynamic slicers, so users can explore the business from several angles on a single page.

This project is designed to:
- Practice **data visualization** and dashboard design in Power BI
- Summarise business performance using **KPI cards**
- Compare sales, profit, and quantity across **categories, regions, and months**
- Understand customer shipping preferences through **ship mode analysis**
- Build **interactive reports** using slicers that filter every visual at once

---

## 🎯 Problem Statement

> **Objective:** Build an interactive dashboard that helps a retail business monitor sales, profit, quantity sold, and shipping behaviour at a glance.

The store management needs a single view that answers questions like: *Which category sells the most? Which region earns the highest profit? In which months does demand peak? Which shipping mode do customers prefer?*

| 📂 Feature | 📄 Type | 🔍 Description |
|------------|---------|----------------|
| KPI Cards | Summary | Total Sales, Average Discount, Total Quantity, Total Profit |
| Total Sales by Category | Bar Chart | Compares sales of Furniture, Office Supplies, Technology |
| Total Profit by Region | Column Chart | Compares profit across West, East, South, Central |
| Total Quantity by Month | Area Chart | Shows the monthly trend of quantity sold |
| Total Ship Mode | Pie Chart | Shows the share of each shipping method |
| Region & Sub Category | Slicers | Filter the entire dashboard interactively |

---

## 📸 Dashboard Output

<p align="center">
  <img src="Output_of_Dashboard.png" alt="Superstore Sales Dashboard Output" width="100%">
</p>

---

## 🎥 Explanation Video

Click the preview below to watch the full walkthrough of the dashboard, its visuals, and the filters.

<p align="center">
  <a href="Superstore_Sales_Dashboard_video.mp4">
    <img src="Output_of_Dashboard.png" alt="Click to watch the explanation video" width="80%">
  </a>
</p>

<p align="center">
  <a href="Superstore_Sales_Dashboard_video.mp4"><b>▶️ Watch the Explanation Video</b></a>
</p>

<!--
TIP: To play the video directly inside this README on GitHub, edit the README on github.com,
drag & drop Superstore_Sales_Dashboard_video.mp4 into the editor, and GitHub will insert a playable link.
-->

---

## ✨ Key Features

| Feature | Description |
|--------|-------------|
| 🧾 **KPI Cards** | Four headline metrics visible instantly at the top of the page |
| 📊 **Multiple Chart Types** | Bar, column, area, and pie charts for different kinds of comparison |
| 🎛️ **Dynamic Slicers** | Region and Sub Category filters update every visual together |
| 🎨 **Consistent Theme** | Red and pink colour palette with rounded card layout and the Superstore logo |
| 🏷️ **Data Labels** | Values shown directly on the charts for easy reading |
| 📅 **Time Trend** | Month-wise view of quantity sold from January to December |
| 🚚 **Shipping Insights** | Share of Standard, Second, and First Class shipping |
| 🖥️ **Single-Page Layout** | The whole business story in one clean, well-organised view |

---

## 🏗️ Project Structure

```
📦 superstore-sales-dashboard/
│
├── 📄 Superstore_Sales_Dashboard.pbix         ← Power BI report file
│
├── 🖼️ Output_of_Dashboard.png                 ← Screenshot of the final dashboard
│
├── 🎥 Superstore_Sales_Dashboard_video.mp4    ← Explanation video
│
└── 📄 README.md                               ← Project documentation
```

---

## 🔄 Project Workflow

```
Superstore Sales Data
          │
          ▼
┌─────────────────────────────────┐
│   Load Data into Power BI       │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│   Clean & Model the Data        │
└──────────────┬──────────────────┘
               │
               ▼
┌─────────────────────────────────┐
│   Create Measures & Visuals     │
└──────────────┬──────────────────┘
               │
   ┌───────────┼─────────────┬──────────────┐
   ▼           ▼             ▼              ▼
┌───────┐  ┌────────┐  ┌──────────┐  ┌──────────┐
│  KPI  │  │ Bar /  │  │  Area    │  │   Pie    │
│ Cards │  │ Column │  │  Chart   │  │  Chart   │
└───┬───┘  └───┬────┘  └────┬─────┘  └────┬─────┘
    └──────────┴────────────┴─────────────┘
               │
               ▼
┌─────────────────────────────────┐
│  Add Slicers (Region, Sub Cat.) │
└──────────────┬──────────────────┘
               │
               ▼
     Interactive Dashboard ✅
```

---

## 📥 Part A — KPI Cards

### 🧾 1. What are KPI Cards?

KPI (Key Performance Indicator) cards show the most important numbers of the business at the top of the dashboard, so users get the overall picture before looking at the details.

| KPI | Value | Meaning |
|-----|-------|---------|
| 💰 **Total Sales** | 1,867.55K | Overall revenue generated |
| 🏷️ **Average Discount** | 1.30K | Discount value given on orders |
| 📦 **Total Quantity** | 31,129 | Total units sold |
| 📈 **Total Profit** | 226.10K | Overall profit earned |

---

## 📊 Part B — Visualizations

### 🪑 2. Total Sales by Category (Bar Chart)

> Compares the sales of the three product categories.

| Category | Total Sales |
|----------|-------------|
| 🪑 Furniture | 442.809K |
| 🖊️ Office Supplies | 350.005K |
| 💻 Technology | 261.086K |

---

### 🌍 3. Total Profit by Region (Column Chart)

> Shows how much profit each region contributes.

| Region | Total Profit |
|--------|--------------|
| 🥇 West | 31,870.45 |
| 🥈 East | 24,471.90 |
| 🥉 South | 16,226.76 |
| 📍 Central | 10,587.82 |

---

### 📅 4. Total Quantity by Month (Area Chart)

> Shows the monthly trend of units sold across the year.

| Month | Quantity | Month | Quantity |
|-------|----------|-------|----------|
| January | 120 | July | 268 |
| February | 101 | August | 246 |
| March | 247 | September | 451 |
| April | 214 | October | 302 |
| May | 257 | November | **518** |
| June | 245 | December | 499 |

---

### 🚚 5. Total Ship Mode (Pie Chart)

> Shows how orders are distributed across shipping methods.

| Ship Mode | Share |
|-----------|-------|
| 🚛 Standard Class | 62.2% |
| 📦 Second Class | 19.5% |
| ✈️ First Class | 13.5% |
| ⚡ Others (e.g. Same Day) | ≈ 4.8% |

---

## 🎛️ Part C — Interactive Slicers

### 🔽 6. Region & Sub Category Filters

> Slicers let the user filter the whole dashboard with one click.

| Slicer | Type | Effect |
|--------|------|--------|
| 🌍 **Region** | Dropdown | Filters all visuals by region (West, East, South, Central) |
| 🗂️ **Sub Category** | Dropdown | Filters all visuals by product sub-category |

**How it works:** the default value is **All**. Pick a region or sub-category, and the KPI cards and every chart update instantly to show only that selection.

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| 📊 **Power BI Desktop** | Building the report and dashboard |
| 🔄 **Power Query** | Loading and cleaning the data |
| 🧮 **DAX** | Calculated measures for KPIs |
| 📈 **Bar / Column / Area / Pie Charts** | Data visualization |
| 🧾 **Card Visuals** | Headline KPI display |
| 🎛️ **Slicers** | Interactive filtering |
| 🗃️ **Superstore Dataset** | Source sales data |

---

## 📈 Results & Insights

After analysing the dashboard, the following insights are produced:

- ✅ **Furniture** is the highest-selling category, followed by Office Supplies and Technology
- 🌍 **West** earns the highest profit, while **Central** earns the lowest
- 📅 Quantity sold rises sharply in the **second half of the year**, peaking in **November (518 units)**
- 📉 **February** records the lowest demand (101 units)
- 🚚 **Standard Class** is the most preferred shipping mode, used for over **60%** of orders
- 🎛️ Slicers make it easy to drill down into any region or sub-category

---

## 🏆 Advantages

| Advantage | Detail |
|-----------|--------|
| 👀 **At-a-Glance Insights** | KPI cards and charts summarise the business on a single page |
| 🔄 **Interactive** | Slicers let users explore the data without writing any code |
| 🎨 **Clean Design** | Consistent colours, rounded cards, and clear labels improve readability |
| 📚 **Educational** | Demonstrates KPI cards, multiple chart types, and slicers in one project |
| ⚡ **Fast Decision Making** | Managers can quickly spot top categories, regions, and peak months |
| 🧪 **Extensible** | Easy to add new visuals such as sales by state, customer segment, or year-wise trend |
| 🔁 **Reusable** | The same layout can be reused for other sales datasets |

---

## 🚀 How to Run

1. Clone or download this repository:
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   ```
2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
3. Open `Superstore_Sales_Dashboard.pbix`.
4. Use the **Region** and **Sub Category** slicers to explore the data.
5. Watch `Superstore_Sales_Dashboard_video.mp4` for a guided walkthrough.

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

**🛠️ Skills:** Power BI · Data Visualization · Dashboard Design · Data Analysis

</div>

---

## 🙏 Acknowledgements

Special thanks to the following resources and communities that made this project possible:

- 📚 [Microsoft Power BI Docs](https://learn.microsoft.com/power-bi/) — Official Power BI documentation
- 🧮 [DAX Guide](https://dax.guide/) — DAX function reference
- 🗃️ [Kaggle — Superstore Dataset](https://www.kaggle.com/datasets) — Sample retail datasets
- 📖 [Microsoft Learn — Power BI Training](https://learn.microsoft.com/training/powerplatform/power-bi) — Power BI learning paths
- 💬 [Power BI Community](https://community.powerbi.com/) — Problem-solving support

---

<div align="center">

---

*Made with ❤️ and ☕ — Last updated: 04 December, 2026*

</div>
