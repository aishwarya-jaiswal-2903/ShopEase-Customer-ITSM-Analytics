# ShopEase: Customer Experience, ITSM & Transaction Analytics

## 📌 Project Overview
An end-to-end Data Analytics project analyzing **3,000+ payment transaction logs**, **1,200+ ITSM/JSM support tickets**, and **500 customer profiles**. The objective is to identify payment gateway bottlenecks, track SLA resolution efficiency, and compute **Customer Lifetime Value (CLV)** and **Net Promoter Score (NPS)** to drive customer retention.

## 🛠️ Tech Stack & Tools
* **Python (Pandas, NumPy):** Synthetic relational dataset generation, data cleaning, gateway failure isolation, and customer segmentation (VIP vs. Standard CLV).
* **SQL (SQLite):** Multi-table `LEFT JOINs`, `CTEs`, and `Window Functions` (`RANK() OVER PARTITION BY city`) to rank top revenue-generating customers regionally.
* **Power BI & DAX:** Interactive executive dashboard featuring custom DAX measures (`Overall_CLV`, `Net_Promoter_Score`, `Payment_Failure_Rate`) and cross-filtering visuals.
* **JIRA / JSM Workflow:** Modeled around 2-week Agile sprint tracking and ITSM helpdesk ticket resolution metrics.

## 📊 Key Business Insights
* **Overall CLV:** Generated **₹18.93M** in cumulative revenue across 500 customers, pinpointing top-performing regions (Mumbai, Delhi, Pune, Hyderabad, Bangalore).
* **Payment Failure Bottlenecks:** Identified a **15.03% transaction failure rate**, driven primarily by `ERR_TIMEOUT` and `ERR_BANK_DECLINE` across UPI, Credit Card, NetBanking, and Wallet gateways.
* **Customer Satisfaction (NPS):** Achieved a baseline **NPS of 12.80** (rising to **17.20** in top-performing hubs like Hyderabad), showing a direct link between faster ITSM ticket resolution and higher promoter scores.

## 📂 Repository Files
* `ShopEase_Customer_ITSM_Analytics.ipynb` – Complete Python & SQLite code notebook.
* `ShopEase_Customer_ITSM_Dashboard.pbix` – Interactive Power BI dashboard file.
* `shopease_customer_clv_nps.csv` – Cleaned customer-level CLV & NPS dataset.
* `shopease_payment_errors.csv` – Aggregated payment gateway status & error dataset.
* `dashboard_preview.png` – Visual preview of the final Power BI executive dashboard.
