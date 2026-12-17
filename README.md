# FMCG Retail & Inventory Analysis

## Project Overview
This project demonstrates an end-to-end data analysis pipeline for a retail environment. Using a dataset of 1,000+ transactions, I applied Python to extract financial insights and develop an automated inventory management system.

**What I did:** I built this analysis end to end: the cleaning, the reorder-point logic, the stock-status tagging, the priority risk score, and the dashboard.

## Core Features & Business Logic
I implemented three key analytical layers to transform raw data into decision-making tools:

1. **Automated Reorder Point (ROP):** Established a logic-based trigger calculated as 15% of Sales Volume. This creates a safety buffer to prevent stock-outs during peak demand.
2. **Stock Status Classification:** Engineered a row-by-row automated classification system that tags inventory as **Healthy** or **REORDER**.
3. **Priority Risk Scoring:** Developed a custom weighted index (scaled 0-100) that ranks replenishment tasks. This allows management to focus on high-revenue categories with the most critical stock levels first.

## Tech Stack & Methodology
* **Data Processing:** Python (Pandas, NumPy) for cleaning and feature engineering.
* **Visualization:** Matplotlib for creating a multi-dimensional Executive Dashboard.
* **Decision Support:** Designed the analysis to identify regional profit variances across Urban, Suburban, and Rural locations.

## Dashboard Preview
* The dashboard features four distinct views: Category Profitability, Regional Matrix, Overall Strategic Performance, and the Top 5 Urgent Risks.

<p align="center">
  <img src="Dashboard.png" width="800">
</p>
