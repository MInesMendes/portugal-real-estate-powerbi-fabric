# Real Estate Listings in Portugal — Microsoft Fabric & Power BI Analytics

End-to-end Business Intelligence solution built in **Microsoft Fabric** and **Power BI** to analyze pricing dynamics, regional disparities, and property feature impacts across **12,092 real estate listings in Portugal (2018–2024)**.

## Business Context & Objectives
Acting as a real estate consultancy agency (*Portuguese Real Estate*), this solution transforms raw listing data into strategic insights for buyers, investors, and market analysts across three core business needs:

1. **Temporal Variance Impact on Property Prices (BN1):** Track how average prices, €/m² rates, and quarterly listing volumes evolve over time and across districts.
2. **Geographical Relevance for Property Listings (BN2):** Identify high-growth districts, construction-era distributions, and regions with the strongest concentration of amenities and energy-efficient homes.
3. **Feature Impact on Property Prices (BN3):** Quantify how bedroom/bathroom counts and energy efficiency certificates correlate with listing prices.

---

## Dimensional & Semantic Model

![Semantic Model](assets/semantic_model.png)

Designed following **Kimball's Star Schema** methodology at the individual listing grain (`F Listing`), connected via `*:1` relationships to 6 conformed dimensions:

* **Fact Table (`F Listing`):** `Price`, `Total Area`, `Living Area`, `Built Area`, `Total Rooms`, `Number of Bedrooms`, `Number of Bathrooms`.
* **Dimensions:** `D Date`, `D Location`, `D Feature`, `D Type`, `D Construction`, and `D Conservation`.
* **Semantic Layer Best Practices:** User-friendly naming conventions, hidden technical keys (`sk_*`, `bk_*`, `fk_*`), and 4 analytical drill-down hierarchies:
  * **Date:** `Year` → `Quarter` → `Month` → `Weekday` → `Day of Month`
  * **Location:** `District` → `City` → `Town`
  * **Property Type:** `High-Level Category` → `Sub-Category` → `Property Type` → `Scale Classification`
  * **Conservation:** `Is Habitable` → `Conservation Status`

---

## DAX Measures & Strategic KPIs
All 10 DAX expressions (6 analytical measures + 4 YoY KPI/target formulas) are documented in [`dax/measures_and_kpis.dax`](dax/measures_and_kpis.dax), including:
* **Pricing & Volume:** `AVG Price`, `Median Property Price`, `AVG Price/square meter`, `Total Listing`, `Total Listing with Main features`.
* **Statistical Correlation:** Custom Pearson correlation in DAX (`Correlation Energy Certificate vs Price`) mapping energy ratings (`NC` to `A+`) to numeric ranks.
* **YoY Growth KPIs:** `%KPI Price Growth` (vs. **6%** annual target) and `%KPI Square Meter Price Growth` (vs. **5%** annual target).

---

## Interactive Power BI Dashboards

### 1. Average Price per m² Over Time & Location (BQ1)
Geospatial map, interactive year slicer, district breakdown table, and multi-year trend line tracking regional €/m² shifts.

![Dashboard BQ1 - Price per m2](assets/dashboard_bq1_price_m2.png)

### 2. Annual Listing Market Performance (BQ2)
Year-over-year price appreciation tracked against the 6% target using KPI cards, trend lines, conditional formatting, and a Decomposition Tree.

![Dashboard BQ2 - Price Growth](assets/dashboard_bq2_growth.png)

### 3. Square Meter Price Evolution (BQ3)
Evaluates unit-level (€/m²) appreciation against the 5% benchmark, highlighting the post-pandemic rebound (+304.12% in 2022) and stabilization (+42.09% in 2024).

![Dashboard BQ3 - Square Meter Price Growth](assets/dashboard_bq3_m2_kpi.png)

### 4. Quarterly Listing Volume Dynamics (BQ4)
Tracks market liquidity and seasonality across quarters using an Animated Bar Race chart and quarterly stacked column breakdown (peaking at 4,792 listings in Q3 2024).

![Dashboard BQ4 - Quarterly Listings](assets/dashboard_bq4_quarters.png)

---

## Paginated Reports
Three print-ready operational reports exported from Microsoft Fabric are included in [`paginated-reports/`](paginated-reports/):
* **BN1 (`BN1_Temporal_Variance.pdf`):** District-by-year breakdown of listing volume, €/m², and YoY growth KPIs.
* **BN2 (`BN2_Geographical_Relevance.pdf`):** City-level inventory by construction era, energy rating, main features, and median price.
* **BN3 (`BN3_Feature_Impact.pdf`):** City-level analysis of 4+ bedroom and 3+ bathroom properties alongside energy certificate price correlations.

---

## Key Analytical Insights
* **Strong Appreciation Since 2020:** Overall property prices grew **+22.07%** and price per square meter rose **+49.37%** across the analyzed period, with 2024 achieving **+19.50%** YoY price growth (well above the 6% target).
* **Location & Quality Outweigh Size:** Overall statistical correlation between energy certificate ratings and price is weak (`r = 0.1080`), and additional bedrooms produce only moderate price increases compared to location and construction era.
* **Strong Q3 Seasonality:** Listing activity peaks consistently in **Q3** (4,792 listings in Q3 2024 vs. 1,230 in Q1 2024).

---

## Team & Contribution
Academic group project developed for Business Intelligence II (NOVA IMS) with Beatriz Oliveira, Cíntia Santos, Joana Carrapiço, and Maria Mendes.
