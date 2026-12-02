# Power BI Build Guide & DAX Measures (`PHM_HEDIS_Dashboard.pbix`)



## PHM_HEDIS_Dashboard Has the 3 Pages 
Match the layout shown in `screenshots/`:
* **Page 1 (`page1_executive_stars.png`):** 5 KPI Cards, GSD & CBP Compliance Clustered Bars with Constant Reference Lines at `0.78` (4-Star) and `0.85` (5-Star), What-If Parameter Slicer + Gaps Needed cards, and Provider Open Gap Stacked Bar Chart.
* **Page 2 (`page2_care_management_worklist.png`):** Risk Tier KPI Strip, Scatter Chart (`Composite_Risk_Score` vs `Annual_Claim_Spend_MY`, Size = `ED_Visits_MY`, Legend = `Member_Risk_Tier`), Intervention Priority Bar Chart, and Top Priority Nurse Outreach Table.
* **Page 3 (`page3_sdoh_equity.png`):** Clustered Column Chart (`GSD Compliance Rate` & `CBP Compliance Rate` by `SDOH_Risk_Tier`), Geographic Hotspot Bar/Map by `CITY`, Combo Chart (`Total_Open_Care_Gaps` + `Average PMPM` by `Age_Band`), and Primary SDOH Barrier Breakdown.
