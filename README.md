# Workforce Compensation and Salary Analysis

**Author:** Sherrelle Tanner  
**Portfolio:** Payroll and Data Analytics  
**Tools:** Python | Pandas | Matplotlib | Jupyter Notebook | Kaggle

## Project Overview

This project applies data analytics techniques to workforce compensation data to evaluate salary distribution, departmental expenditures, compensation cost concentrations, and financial data integrity.

The objective is to transform workforce data into actionable business insights that support management decisions, compensation planning, financial controls, and strategic workforce management.

## Business Objectives

- Analyze workforce compensation across departments.
- Identify departments with the highest salary expenditures.
- Evaluate compensation concentration by job title.
- Validate financial data accuracy through reconciliation.
- Develop actionable recommendations for management.

## Dataset Overview

| Metric | Result |
|---|---:|
| Original employee records | 4,968 |
| Active employee records | 3,113 |
| Active USD salary records | 2,785 |
| Percentage of active records analyzed | 89.46% |
| Total analyzed salary | $218,373,500 |

**Data Source:** Kaggle — Human Resource Data Set (The Company), published by Koluit.

## Technical Skills Demonstrated

- Python programming
- Pandas data manipulation
- Data cleaning and filtering
- Exploratory data analysis
- Financial reconciliation
- Data aggregation
- Statistical calculations
- Matplotlib data visualization
- Business intelligence and reporting
- Workforce compensation analysis

## Analytical Methodology

1. Imported the workforce dataset into Python.
2. Examined dataset structure and employee records.
3. Filtered active employees.
4. Isolated USD-denominated salary records.
5. Validated missing salary values and duplicate employee IDs.
6. Aggregated salaries by department and job title.
7. Calculated compensation distribution percentages.
8. Reconciled departmental salary totals.
9. Developed visualizations and business recommendations.

## Key Business Findings

### Departmental Salary Distribution

| Department | Total Salary (USD) | Percentage |
|---|---:|---:|
| Technology | $97,869,000 | 44.82% |
| Customer Service | $40,082,500 | 18.36% |
| Sales | $36,259,500 | 16.60% |
| Corporate | $23,111,000 | 10.58% |
| Marketing | $21,051,500 | 9.64% |
| **Total** | **$218,373,500** | **100.00%** |

### Compensation Concentration

- Technology represents the largest departmental salary expenditure at 44.82%.
- Technology, Customer Service, and Sales collectively represent 79.78% of analyzed salary expenditure.
- Software Engineers account for $53,853,000, representing 24.66% of analyzed salary expenditure.

## Financial Reconciliation and Data Quality

| Validation Control | Result |
|---|---:|
| Departmental reconciliation difference | $0.00 |
| Departmental percentage reconciliation | 100% |
| Missing salary values | 0 |
| Duplicate employee IDs | 0 |

These validation results apply to the analyzed USD salary records.

## Data Visualizations

### Total Salary by Department

![Total Salary by Department](department_salary_chart.png)

Technology represents the largest share of analyzed salary expenditure at 44.82%.

### Software Engineer Salary Concentration

![Software Engineer Share of Total USD Salary](software_engineer_salary_chart.png)

Software Engineers account for 24.66% of total analyzed USD salary.

## Management Recommendations

- Prioritize compensation budget monitoring across the three departments with the highest salary expenditures.
- Conduct periodic compensation benchmarking.
- Evaluate departmental headcount and average salary trends.
- Establish recurring financial reconciliation and data validation controls.
- Explore AI-assisted payroll anomaly detection as a future initiative, incorporating data privacy and human oversight.

## Business Value

This analysis demonstrates how payroll expertise and data analytics can work together to support:

- Strategic workforce planning
- Compensation management
- Financial reporting
- Budget optimization
- Payroll data integrity
- Management decision-making

## Project Limitations

The financial analysis is limited to active employee records with USD-denominated salaries. The results do not represent the organization's complete global payroll costs or verified payroll disbursements.

Dataset redistribution permissions and employee privacy must be reviewed before public release.

## Future Enhancements

- Payroll variance and exception analysis
- Workforce compensation dashboards
- Labor cost forecasting
- Automated data quality controls
- AI-assisted payroll anomaly detection

## About the Author

Sherrelle Tanner is a payroll and accounting professional with experience in multi-state payroll administration, financial reconciliation, enterprise financial systems, regulatory compliance, and data analytics.

**Education and Credentials**

- Master of Business Administration (MBA)
- Bachelor of Science in Business Administration
- Google Data Analytics Professional Certificate

**Professional Focus:** Payroll Analytics, Workforce Analytics, Financial Systems, Business Intelligence, and Artificial Intelligence.
## Data Source and Licensing

**Dataset:** Human Resource Data Set (The Company)

**Creator:** Koluit

**Source:** Kaggle — [Original Dataset](https://www.kaggle.com/datasets/koluit/human-resource-data-set-the-company)

Dataset Version Note: The source dataset receives automatic updates. The exact version used for final validation could not be independently confirmed. Future dataset versions may produce different results.
**License:** [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/)

**Data Transformations:**
- Filtered active employee records.
- Selected USD-denominated salary records.
- Aggregated compensation by department and job title.
- Performed data validation and financial reconciliation.
- Created statistical summaries and visualizations.

This project was developed for educational and professional portfolio purposes. Any adaptations of the licensed dataset shared in this repository are subject to CC BY-SA 4.0.
