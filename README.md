# PhonePe Pulse Power BI dashboard

## Open it (Windows, Power BI Desktop, recent version)
1. Extract the whole zip to a short path such as C:\PhonePe.
2. Double-click **PhonePe Pulse.pbip**.
3. Click **Home > Refresh**. Visuals stay empty until you do this. The data is stored inside the model, so there is no file path to set.
4. If the project will not open, go to File > Options > Preview features, turn on the Power BI Project (.pbip), TMDL and enhanced report format (PBIR) options if listed, then restart.
5. If the map is blank, enable map visuals under File > Options > Security. Work or school accounts may need an administrator to enable Azure Maps.
6. To get a .pbix for submission: File > Save as > Power BI file.

## Publish it (the "live" dashboard)
Home > Publish, choose a workspace, then share from the Power BI service. This needs a work or school account, and sharing may need a Pro licence.

## Pages
Overview, India Map, Metric Explorer, Top Performers, Growth, Users, Insights

## Dropdowns (10)
Year, Quarter, Region, State, Transaction type, District, Device brand, Metric (15 choices), Top N, Growth basis

## Check your numbers (no filters, after refresh)
| KPI | Expected |
|---|---|
| Transaction value | about ₹121.41 trillion |
| Transactions | about 71.72 billion |
| Average ticket | about ₹1,693 |
| Registered users (Q4 2022) | about 433.95 million |
| Value YoY (Q4 2022 vs Q4 2021) | about 62.8% |
| Value CAGR 2018-2022 | about 150.8% |

## Data notes
- merged_data/ holds the merged tables as CSV. District transactions and district users are joined into Districts.
- Transaction totals in the state-level and district-level files match in every quarter.
- The two "top" files repeat district figures already in the map files (Delhi "central" is named "central delhi" there), so rankings are calculated from the full district data.
- Device brand data ends at Q1 2022.
- Registered users are running totals and are never added across quarters.
- The data has no revenue field. Transaction value is money moved, not PhonePe's revenue.
- Map positions are approximate state centre points; regions are a grouping added for this project.
