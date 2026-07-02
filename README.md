# HR Analytics Dashboard (Power BI)

## Project Overview
This project is a **Power BI HR Analytics Dashboard** designed to help HR teams and business leaders monitor workforce health, uncover attrition patterns, and support data-driven decisions on hiring, retention, and performance.

The dashboard is delivered as a Power BI report file: **`HR_Analytics_Dashboard.pbix`**.

## Dashboard Features
- **Interactive filters/slicers** to explore HR data by department, role, gender, age band, tenure, and other attributes (depending on the report model).
- **Drill-down and cross-filtering** across visuals for quick root-cause exploration.
- **KPI cards** for at-a-glance HR metrics.
- **Trend and distribution views** to identify outliers and emerging patterns.

## KPIs
Common KPIs covered in HR analytics (and typically included in this report) include:
- **Headcount**
- **Attrition count**
- **Attrition rate**
- **Average age**
- **Average tenure**
- **Average monthly income / salary (if available)**
- **Performance / satisfaction indicators (if available)**

## Dashboard Pages
The Power BI file may include pages similar to:
- **Overview**: headline KPIs and overall workforce summary
- **Attrition Analysis**: attrition by department/role/age/tenure and key drivers
- **Demographics**: workforce distribution by gender, age band, education, etc.
- **Compensation / Performance** (if modeled): pay and performance comparisons

## Business Insights
This dashboard can help answer questions such as:
- Which departments and roles show the **highest attrition**?
- Do attrition patterns vary by **tenure, age band, or gender**?
- Are there **salary or performance differences** associated with attrition?
- What segments should HR prioritize for **retention initiatives**?

## Technologies Used
- **Microsoft Power BI Desktop** (`.pbix`)
- **Power Query** (data preparation)
- **DAX** (measures / calculated columns)

## Data
- **Dataset location**: If no raw HR dataset file is present in this repository, the data is assumed to be **embedded inside the `.pbix` file** (or connected via Power BI data sources).
- If you add a raw dataset later, place it in `sample_data/` and update this README with the file name and schema notes.

## Folder Structure
```
HR-Analytics-Dashboard/
├─ HR_Analytics_Dashboard.pbix
├─ README.md
├─ LICENSE
├─ .gitignore
├─ assets/        # Images/screenshots for README & documentation
├─ docs/          # Extra documentation (model notes, refresh steps, etc.)
└─ sample_data/   # Optional: anonymized sample dataset files
```

## Author
**Meghana**  
GitHub: https://github.com/meghana064

