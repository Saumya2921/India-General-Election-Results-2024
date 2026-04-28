# India General Election Results 2024 – Advanced Power BI Dashboard

## Overview

This project is an advanced and interactive **Power BI Dashboard** developed to analyze the **India General Election Results 2024** at both constituency and state levels. The dashboard provides real-time style analytics, dynamic filtering, demographic insights, and detailed candidate performance tracking using advanced Power BI visualizations and DAX calculations.

The goal of this project is to transform raw election data into meaningful business intelligence and visual storytelling. The dashboard helps users easily understand voting trends, constituency-level outcomes, party performance, and vote share distribution through an interactive reporting system.

---

# Key Features

### Interactive Dashboard

* Fully interactive report pages
* Dynamic constituency selection
* Real-time filtering and drill-down functionality
* User-friendly navigation experience

### Election KPI Analysis

* Total Votes Count
* Total EVM Votes
* Total Postal Votes
* Total Candidates Participating
* Winning Candidate Analysis
* Runner-Up & Second Runner-Up Analysis

### Constituency-Level Insights

* Detailed analysis for each constituency
* Winner and runner-up comparison
* Candidate vote share percentage
* Party-wise performance tracking

### State-Level Analysis

* State demographics visualization
* Regional election trends
* State-wise vote comparison
* Party dominance analysis

### Professional Dashboard Design

* Modern UI design
* Custom color themes
* Responsive layout
* Clean and structured visuals

---

# Dashboard Pages

## 1. Landing Page

The landing page acts as the main navigation interface for the dashboard. It provides easy access to different report pages with a clean and professional design.

### Includes:

* Navigation buttons
* Dashboard introduction
* Interactive menu system

---

## 2. Overview Dashboard

This page provides a high-level summary of election performance across India.

### Visuals Included:

* Total seats overview
* Party-wise seat distribution
* Overall election statistics
* National-level insights

---

## 3. State Demographics

This page focuses on state-wise election data and demographic analysis.

### Features:

* State-wise voting trends
* Regional participation comparison
* Performance by states
* Interactive filters

---

## 4. Constituency Analysis

This is one of the core pages of the dashboard where users can select a constituency and analyze detailed election results.

### Includes:

* Winner candidate details
* Runner-up comparison
* Vote share percentage
* Total votes analysis
* Party-wise candidate performance

### Example Insights:

* Winner candidate name
* Party name
* Total votes secured
* Vote percentage comparison

---

## 5. State Analysis

This page compares election performance across different states.

### Key Insights:

* State-level winner comparison
* Party performance trends
* Vote share analysis
* Comparative visual reporting

---

# Technologies Used

* Microsoft Power BI
* Power Query Editor
* DAX (Data Analysis Expressions)
* Data Modeling
* Data Cleaning & Transformation
* Excel / CSV Dataset

---

# Advanced DAX Measures

## Total Votes

```DAX id="m1v7kd"
Total Votes = SUM(ElectionData[Total Votes])
```

## Total EVM Votes

```DAX id="b8x4fr"
Total EVM Votes = SUM(ElectionData[EVM Votes])
```

## Total Postal Votes

```DAX id="n5q2pl"
Total Postal Votes = SUM(ElectionData[Postal Votes])
```

## Vote Share Percentage

```DAX id="z3u8tk"
Vote Share % =
DIVIDE(
    SUM(ElectionData[Candidate Votes]),
    [Total Votes]
) * 100
```

## Winning Candidate

```DAX id="r4c9yw"
Winning Candidate =
FIRSTNONBLANK(ElectionData[Candidate Name], 1)
```

---

# Business & Analytical Insights

* BJP showed strong constituency-level performance in several states.
* EVM votes formed the majority of total votes across constituencies.
* Interactive filtering allows users to compare constituency results dynamically.
* Vote share visualization helps identify close election contests.
* State-wise demographic analysis improves understanding of regional political trends.

---

# Skills Demonstrated

This project demonstrates skills in:

* Power BI Dashboard Development
* Advanced DAX Calculations
* Data Visualization
* Data Cleaning & Transformation
* Business Intelligence Reporting
* Interactive Report Design
* Analytical Thinking
* Data Storytelling

---

# Learning Outcomes

Through this project, I learned:

* Building advanced Power BI dashboards from scratch
* Designing interactive and responsive reports
* Creating reusable DAX measures
* Handling large election datasets efficiently
* Implementing professional UI/UX in dashboards
* Creating real-world analytical projects for portfolio development

---

# Future Enhancements

Planned improvements for future versions:

* Real-time election API integration
* Predictive analytics for election forecasting
* Mobile-optimized dashboard design
* Drill-through detailed reports
* AI-powered election insights

---


# Author

## Saumya Mishra

MCA Student | Power BI Developer | Data Analytics Enthusiast

### Connect With Me

* LinkedIn: https://www.linkedin.com/in/saumya-mishra-930543252/
