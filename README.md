# 🛍️ UK Online Retail Analysis (Kaggle Dataset)

## 🎯 Business Problem
Management at an international online gift retailer wanted insights into operational trends to address revenue gaps. They needed answers to three key questions:
1. *When do transaction volumes peak during the day to target ad placements?*
2. *Which core products generate the highest financial return?*
3. *How strong is their international footprint compared to their primary domestic market (UK)?*

## 🧹 Data Cleaning Highlights (The Heavy Lifting)
Using Python (`Pandas`), I processed over 540,000 raw transaction records:
* Filtered out **10,000+ cancellation transactions** (identified via invoice IDs starting with `C` and negative item quantities).
* Handled missing values by dropping null `CustomerID` entries to safeguard user-segmentation accuracy.
* Engineered custom columns including `TotalRevenue` (`Quantity * UnitPrice`) and extracted temporal variables (`Hour`, `DayOfWeek`, `MonthYear`).

## 📈 Key Insights & Business Impact
* **Peak Purchasing Behavior:** Revenue spikes drastically between **11:00 AM and 3:00 PM**, showing clear user midday shopping intent. Recommendation: Allocate paid social media push notifications explicitly for late morning windows.
* **Product Catalog Concentration:** A small handful of items (such as decorative vintage storage items) heavily skew the total revenue pool, meaning inventory stock-outs on these items pose an immediate risk to financial targets.
* **Geographic Spread:** While the UK market dominates, strong secondary purchasing signals emerge from European hubs like Germany and France, presenting cross-border shipping optimization opportunities.

## 📊 Visual Artifacts
![Kaggle Insights](kaggle_ecommerce_insights.png.png)
