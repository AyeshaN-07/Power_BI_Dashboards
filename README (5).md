# 📊 Data Jobs Dashboard with Power BI

An interactive Power BI dashboard that turns **479K+ real 2024 data job postings** into a single, easy-to-explore view of the data job market: demand, salaries, hiring platforms, work-from-home trends and global locations.

<p align="center">
  <img src="images/dashboard.gif" alt="Data Jobs Dashboard Demo" width="100%">
</p>

🔗 **Screenshots:** [Page 1 – Market View](images/page1.png) · [Page 2 – Job Title Drill Through](images/page2.png)

---

## 📌 Table of Contents

- [Introduction](#-introduction)
- [Dashboard File](#-dashboard-file)
- [Dashboard Overview](#-dashboard-overview)
- [Key Insights](#-key-insights)
- [Skills Showcased](#-skills-showcased)
- [How to Use](#-how-to-use)
- [Conclusion](#-conclusion)

---

## 🎯 Introduction

Information about the data job market is scattered and hard to grasp. This dashboard was built for **Job Seekers, Job Transitioners, and Job Swappers** to answer questions like:

- Which data roles are most in demand?
- What do different roles pay (yearly and hourly)?
- How has hiring changed through 2024?
- Where are the jobs, and which platforms list the most?
- Do roles offer remote work, health insurance, or require a degree?

The data is a real-world dataset of 2024 data job postings, including titles, salaries, locations and job attributes.

## 📁 Dashboard File

Download and open the report in Power BI Desktop: [`Data_Jobs_Dashboard.pbix`](Data_Jobs_Dashboard.pbix)

---

## 🖥️ Dashboard Overview

The report has two pages: a high-level market summary and a drill-through deep dive for a single job title.

### Page 1: High-Level Market View

[![Page 1 – High-Level Market View](images/page1.png)](images/page1.png)

🔗 [Open Page 1 image](images/page1.png)

Your mission control for the data job market:

| Visual | What it shows |
|---|---|
| **KPI Cards** | Total job count (479K), average job rating, median yearly salary ($113K) and median hourly salary ($47.62) |
| **Line Chart (Jobs Over Time)** | Monthly job postings in 2024, with a date-range slider |
| **Scatter Plot** | Median hourly vs. yearly salary for each data role |
| **Bar Chart** | Job titles ranked by job count |
| **Table with Sparklines** | Job count, yearly salary, hourly salary and monthly trend per job title |
| **Job Title Slicer** | Filters the whole page by job title |
| **Drill-Through Button** | Jumps to the detail page for the selected job title |

### Page 2: Job Title Drill Through

[![Page 2 – Job Title Drill Through](images/page2.png)](images/page2.png)

🔗 [Open Page 2 image](images/page2.png)

Select a job title on Page 1 and click **Drill Through to Job Title** to get a focused view (shown here for *Data Engineer*):

| Visual | What it shows |
|---|---|
| **Gauge Charts** | Median yearly and hourly salary with min/max range |
| **Donut Charts** | % of jobs that are work-from-home, don't mention a degree, or offer health insurance |
| **Map** | Global distribution of job postings |
| **Bar Chart** | Platforms with the most postings (LinkedIn, Indeed, BeBee, ...) |
| **Treemap** | Job types: Full-time, Contractor, Internship, Temp |
| **Back Button** | Returns to the main dashboard |

---

## 💡 Key Insights

- **Volume:** Data Engineer (~129K), Data Analyst (~113K) and Data Scientist (~98K) dominate postings.
- **Pay:** Senior Data Scientist (~$156K), Machine Learning Engineer (~$155K) and Senior Data Engineer (~$147K) top the median yearly salary list; Data Analyst (~$90K) and Business Analyst (~$95K) sit at the lower end.
- **Trend:** Postings were highest early in 2024 (above 50K/month), dipped through the year to a low in November, and started to recover in December.

> Figures are read from the dashboard visuals and reflect the dataset used in this project.

---

## 🛠️ Skills Showcased

- **⚙️ Data Transformation (ETL) with Power Query:** cleaned, shaped and prepared raw data by handling blanks, changing data types and creating new columns.
- **🧮 Implicit Measures:** built key metrics such as `Median Yearly Salary` and `Job Count`.
- **📊 Core Charts:** column, bar, line and area charts to compare job counts and track trends over time.
- **🗺️ Geospatial Analysis:** map charts for the global distribution of jobs.
- **🔢 KPI Indicators & Tables:** cards for headline metrics and tables for granular, sortable data.
- **🎨 Dashboard Design:** an intuitive, visually consistent layout using both common and less common chart types (gauges, donuts, treemap, sparklines).
- **🖱️ Interactive Reporting:**
  - **Slicers** to filter by job title
  - **Buttons & Bookmarks** for seamless navigation
  - **Drill-Through** from a high-level summary to a detailed view

---

## 🚀 How to Use

1. Download this repository and open `Data_Jobs_Dashboard.pbix` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
2. Use the **Search job title** slicer to filter the page.
3. Click **Drill Through to Job Title** (or right-click a job title → *Drill through*) to open the detail page.
4. Use the **back arrow** on the detail page to return.

---

## ✅ Conclusion

This project shows how Power BI can turn raw job posting data into a practical tool for career analysis. Users can slice, filter and drill through the data to compare roles, understand pay, spot hiring trends and make better-informed career decisions.
