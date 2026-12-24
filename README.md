# EnergyLens – Smart Energy Waste & Cost Optimization

## Project Overview
EnergyLens is an end-to-end data analytics project that
analyzes hourly electricity consumption across 68 office
buildings to identify high energy intensity and estimate
potential energy and financial savings.

## Business Problem
Office buildings may consume more electricity than expected
relative to their floor area. This project benchmarks energy
intensity and prioritizes buildings for further investigation.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset
- Source: Building Data Genome Project 2 (BDG2)
- Analysis period: 2017
- Selected buildings: 68 offices
- Site: Hog

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Offices | 68 |
| High-Intensity Offices | 29 |
| High-Intensity Percentage | 42.65% |
| Total Electricity Consumption | 133.74 GWh |
| Potential Energy Savings | 13.37 GWh |
| Potential Cost Savings | INR 10.70 Crore |

## Analysis Workflow
1. Data loading and exploration
2. Missing value and zero-value assessment
3. Data cleaning and quality filtering
4. Energy intensity benchmarking
5. Hourly and weekly consumption analysis
6. Energy and cost savings estimation
7. Business recommendations
8. Dashboard development

## Key Business Insights
- 29 out of 68 offices fall into the High or Very High
  energy-intensity categories.
- Nia has the highest estimated absolute cost savings.
- Gustavo and Elnora are priority candidates for
  further energy audits based on benchmark intensity.
- High energy intensity does not necessarily indicate waste.

## Dashboard

![EnergyLens Dashboard](EnergyLens_Dashboard.png)

## Savings Scenario
The potential savings assume:
- A hypothetical 10% reduction in electricity consumption.
- An assumed electricity tariff of INR 8 per kWh.

These are scenario estimates, not verified savings or
actual electricity bills.

## Project Structure
- Energy_Analysis.ipynb
- EnergyLens_Dashboard.png
- README.md
- data/ (local dataset files)

## Limitations
- Building operating hours and equipment may differ.
- Some electricity readings are missing.
- Benchmark categories use project-defined thresholds.
- Actual savings require further investigation.

## Data Source
Building Data Genome Project 2 (BDG2).