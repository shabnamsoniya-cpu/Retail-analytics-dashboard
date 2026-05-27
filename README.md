# 🛒 FreshMart Retail Analytics Dashboard

## 📌 Business Context
FreshMart is a grocery chain with 12 stores across Gurgaon 
with annual revenue of INR 8-12 Crores. The objective was 
to replace manual Excel reporting with automated Power BI 
dashboards giving real-time visibility to store managers 
and senior management.

## 🛠️ Tools Used
- Python (pandas) — Data cleaning
- Power Query — Data transformation  
- Power BI — Dashboard & DAX measures
- DAX — KPI calculations

## 📊 Dataset
- 500,000+ sales transactions
- 12 stores | 49 SKUs | 3,100 customers
- Jan 2024 – Dec 2024
- 6 tables: Sales, Inventory, Customers, SKUs, Stores, Promotions
- Note: sales_transactions.csv excluded due to GitHub 
  25MB file size limit

## 🔍 Key Insights
- Manesar, Badshahpur & New Colony had 4-5x higher 
  stockout rates — root cause of underperformance
- Sales improved 15-17% after fixing delivery schedules
- 48.56% customers use UPI — opportunity for digital promos
- Dairy and Frozen promotions give highest ROI
- Majority of customers have no loyalty card — big 
  opportunity for retention program

## 📋 Dashboard Pages
| Page | Description |
|------|-------------|
| Executive Summary | Revenue KPIs, store performance, regional breakdown |
| Product Performance | Top/Bottom SKUs, category analysis, monthly heatmap |
| Inventory & Stockouts | Stockout % by store/category, monthly heatmap |
| Customer Behaviour | MAU trend, stickiness, payment methods, loyalty |
| Promotions ROI | Promo vs non-promo, uplift by category, best/worst promos |

## 🧹 Data Cleaning Performed
- Fixed 3 mixed date formats
- Removed ~1% duplicate rows
- Standardized category typos (bverages, Snakcs, Dairi etc.)
- Removed negative quantities and outlier amounts
- Trimmed whitespace from ID columns
- Standardized Payment Method values (UPI, Cash, Card)

## 📈 Results
- 15-17% sales improvement in underperforming stores
- 25% reduction in stockouts
- 90% manual Excel reporting replaced by automated dashboard
