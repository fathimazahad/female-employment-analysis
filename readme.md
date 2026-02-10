# Female Employment Recovery in Germany (2009–2024)

## Project Overview
This project analyzes long-term trends in **female employment rates in Germany**, focusing on women aged **25–54**. The goal is to understand how employment was affected by the COVID-19 pandemic and how long it took to recover to pre-pandemic levels.

The analysis uses official **OECD labor market data** and applies **time-series techniques** to quantify employment declines and recovery patterns.

---

## Data Source
- **Source:** OECD Employment Statistics  
- **Population:** Women aged 25–54  
- **Geography:** Germany  
- **Time period:** 2009–2024  
- **Metric:** Employment rate (%)  

---

## Methodology

### 1. Data Preparation
- Filtered data to include only:
  - Female population  
  - Age group 25–54  
  - Annual employment rates  
- Sorted data chronologically by year  

### 2. Measuring Year-over-Year Changes
Year-over-year changes were calculated using:

```python
df["yoy_change"] = df["employment_rate"].diff()
Measures absolute percentage-point changes to identify largest drops and recoveries

3. Identifying the Largest Employment Decline

The year with the largest decline was determined by:

df.loc[df["yoy_change"].idxmin()]


Result: 2020 (−1.0 percentage point)

4. Defining Recovery

Pre-COVID benchmark: 2019 employment rate

Recovery is defined as the first year after 2020 when employment returned to or exceeded the 2019 level:

pre_covid = df[df["year"] == 2019]["employment_rate"].values[0]
post_2020 = df[df["year"] > 2020].copy()
recovery_year = post_2020[post_2020["employment_rate"] >= pre_covid]["year"].min()


Result: Recovery year = 2021

Recovery duration: 2 years

Key Findings

Largest employment drop: 2020 (−1.0 percentage point)

Recovery year: 2021

Years to recover: 2 years

Female employment dropped sharply due to COVID-19 but recovered relatively quickly, showing resilience in the labor market for women aged 25–54.

Visualization

The chart below shows the employment trend, highlighting the 2020 drop and recovery in 2021:

Figure 1: Female Employment Rate (25–54) in Germany, 2009–2024. Red dashed line indicates the 2020 COVID-19 shock; green dot marks the 2021 recovery year.

Tools & Skills Used

Python

pandas (data manipulation)

matplotlib (visualization)

Time-series analysis

Data cleaning and filtering

Analytical storytelling

Possible Extensions

Compare female vs male employment recovery

Analyze other age groups

Extend analysis to other European countries

Study part-time vs full-time employment trends

Why This Project Matters

Provides insights into COVID-19’s impact on female employment

Demonstrates how to transform raw labor statistics into actionable insights

Shows skills in data analysis, visualization, and storytelling