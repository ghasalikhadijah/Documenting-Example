# Hospital Analysis Project

## Table Of Contents
- [Project Overview](#project-overview)
- [Recommendations](#recommendations)

### Project Overview

This data project aims to provide insight into the performance of Iye Hospital over the past year by analyzing various aspects of the hospital data we seek
identify trens, make data-driven recommendations and gain a deeper understanding of the hospital's performance.


<img width="1368" height="727" alt="18 DECEMBER" src="https://github.com/user-attachments/assets/2a851597-9ab7-4d02-be3c-d37a9ebe4074" />


### Data Sources

Patient Data: The primary dataset used for this analysis is the "patient_data.csv" file, containing detailed information about each patient attended to.

### Tools
- Excel - This was used for data cleaning [Download here](https://microsoft.com)
- SQL server - This was used for data analysis
- PowerBI - This was used for creating reports

### Data Cleaning/Preparation

In the initial data preparation phase, we performed the following tasks;
1. Data Loading and Inspection
2. Handling Missing Values
3. Data Cleaning and Formatting

###Exploratory Data Analysis

EDA involves exploring the patient data to answer key questions, such as;

1. What is the overall encounter trend?
2. What diseases do we treat the most?
3. When do we have hospital rush hours?

### Data Analysis

Some  of the codes used during this stage include
```sql
SELECT *
FROM patient
WHERE id = 2;
```

### Results/Findings

The analysis results are summarized as follows;
- The hospital's performance has increased steadily over the past year
- Cardiac section of the hospital is where we generate the most revenue
- The pediatric section should be targeted for better insurance coverage.

### Recommendations
Based on the analysis, I recommend the following actions;
- Collaboate with insurance companies to get more coverage for pediatrics
- Focus on improving Antenatal services

### Limitations
I had to remove all zero values from my revenue columns and replace with nulls because they would affect the conclusions from my analysis

### References
1. Storytelling with Data by whoever
2. [Stack Overflow](www.tack.com)
