# 📊 Data Jobs Dashboard — Power BI Project

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

---

## Introduction

This dashboard was created for **Job Seekers, Job Transitioners, and Job Swappers** to solve a common problem: information about the data job market is scattered and hard to grasp. Using a real-world dataset of 2024 data science job postings (including titles, salaries, and locations), this project provides a single, easy-to-use interface to explore market trends and compensation.

### Dashboard File
You can find the file for the dashboard here: [`Data_Jobs_Dashboard.pbix`](Data_Jobs_Dashboard.pbix)

---

## Skills Showcased

This project was a journey through key Power BI features. Here's a look at what was mastered:

- **⚙️ Data Transformation (ETL) with Power Query:** Cleaned, shaped, and prepared raw data by handling blanks, changing data types, and creating new columns
- **🧮 DAX Measures:** Formulated measures to derive key KPIs like `Median Yearly Salary`, `Median Hourly Salary`, and `Job Count`
- **📊 Core Charts:** Utilized **Line Charts, Bar Charts, Scatter Plots,** and **Tables** to compare job counts and track trends over time
- **🗺️ Geospatial Analysis:** Leveraged **Map Charts** (powered by Microsoft Bing) to visualize the global distribution of jobs by role
- **🔢 KPI Cards & Tables:** Used **Cards** to display key metrics and **Job Stats tables** with sparkline trend indicators for granular, sortable data
- **⭐ Custom Visuals:** Implemented a **Salary Star Rating** visual for quick compensation benchmarking
- **🎨 Dashboard Design:** Designed an intuitive, clean blue-themed layout with consistent card-style panels across both pages
- **🖱️ Interactive Reporting:**
  - **Slicers:** Dynamic filtering by Job Title across the entire report
  - **Buttons & Bookmarks:** "Drill Through to Job Title" button for seamless page navigation
  - **Drill-Through:** Navigate from the high-level market summary to a deep-dive view for any specific job title

---

## Dashboard Overview

*This report is split into two distinct pages to provide both a high-level summary and a detailed role-specific analysis.*

### Page 1: High-Level Market View

![Data Jobs Dashboard Page 1](Page1_Dashboard.png)

This is your mission control for the data job market. Key highlights visible on this page:

| KPI | Value |
|---|---|
| Total Job Count | 479K |
| Median Yearly Salary | $113.25K |
| Median Hourly Salary | $48.00 |
| Salary Star Rating | ★★★☆☆ |

- **Jobs Over Time** (Jan–Dec 2024) — Line chart tracking monthly hiring volume across the year
- **Hourly vs Median Salary Scatter Plot** — Positions each job title by both yearly and hourly compensation to reveal which roles offer the best pay overall
- **Job Counts Bar Chart** — Data Engineer (129K) leads, followed by Data Analyst (113K) and Data Scientist (98K)
- **Job Stats Table** — Sortable table showing Job Title, Job Count, Yearly Salary, Hourly Salary, and a sparkline Job Trends column

---

### Page 2: Job Title Drill Through

![Data Jobs Dashboard Page 2](Page2_Dashboard.png)

This is the deep-dive page. From the main dashboard, drill through on any job title to get role-specific details. Shown here for **Data Analyst**:

| Metric | Value |
|---|---|
| Median Yearly Salary | $90K (range: $18K–$445K) |
| Median Hourly Salary | $32 (range: $8–$140) |
| Work From Home % | 10% True |
| No Degree Mention % | 39% True |
| Health Insurance % | 15% True |

- **Where are jobs globally?** — World map showing Data Analyst job concentration across North America, Europe, Asia, Africa, and South America
- **What platform has most jobs?** — LinkedIn dominates, followed by BeBee, Indeed, and ZipRecruiter
- **What are the Types of Jobs?** — 88% Full-time, with small shares of Contract (7%), Internship (2%), and Part-time roles

---

## 💡 Key Insights

- **Data Engineers are the most in-demand role** with 129K job postings — nearly 15% more than Data Analysts
- **Machine Learning Engineers command the highest pay** — positioned top-right in the scatter plot with the highest hourly and yearly salaries
- **Only 10% of Data Analyst roles offer remote work**, making it far less remote-friendly than assumed
- **39% of Data Analyst postings don't mention a degree requirement** — a significant opportunity for non-traditional candidates
- **LinkedIn is the dominant hiring platform** by a large margin, making it the most critical channel for job seekers
- **Job postings peaked early in 2024** and declined through mid-year before recovering toward year-end

---

## 🛠️ Tools Used

| Tool | Purpose |
|---|---|
| Power BI Desktop | Dashboard design, data modeling, DAX |
| Power Query (M) | Data cleaning and transformation |
| DAX | KPI measures, median calculations |
| Microsoft Bing Maps | Geospatial job distribution visual |

---

## 📁 Files in This Repository

```
📦 Data-Jobs-Dashboard
 ┣ 📊 Data_Jobs_Dashboard.pbix     → Power BI project file
 ┣ 🖼️ Page1_Dashboard.png          → Screenshot of Page 1 (Market Overview)
 ┣ 🖼️ Page2_Dashboard.png          → Screenshot of Page 2 (Job Title Drill Through)
 ┣ 📄 README.md                    → Project documentation
```

---

## 🚀 How to Use

1. Download the `.pbix` file from this repository
2. Open it in **Power BI Desktop** (free download from Microsoft)
3. Use the **Select Job Title** slicer on Page 1 to filter the entire report
4. Click **"Drill Through to Job Title"** to navigate to the detailed Page 2 view for any role
5. Use the **back arrow** on Page 2 to return to the main dashboard

---

## 👤 About the Author

**Binal Desai** — Data Analytics Professional | Power BI Developer | Aspiring Data Analytics Educator

📍 Vadodara, Gujarat, India  
🎯 6+ years of experience in Data Analytics, Reporting & MIS across Healthcare and Insurance sectors  
📚 Passionate about making Data Analytics accessible to everyone through education and content creation

🔗 [GitHub Portfolio](https://github.com/binaldesai26)  
🔗 [LinkedIn](https://www.linkedin.com/in/binaldesai26)

---

> *"Data is the new oil — but only if you know how to refine it."*
>
> This project is part of my ongoing portfolio-building journey to master Power BI and demonstrate real-world data storytelling skills.

---

⭐ **If this project added value, consider starring the repository!**
