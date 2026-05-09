# Hospital Readmission Risk Predictor & Analyzer

## Project Description 
This project focuses on analyzing and predicting hospital readmission risk using patient clinical data. The goal is to help healthcare providers identify high-risk patients before discharge and enable early interventions that can reduce readmission rates and improve patient outcomes.
An interactive dashboard was developed to visualize key risk factors, trends and patient segments associated with hospital readmissions.

## Project Objectives
- Identify patients at high risk of readmission
- Analyze how clinical factors influence readmission rates
- Track patterns across diagnoses, comorbidities, hospital stay and vital signs
- Provide actionable insights through an interactive dashboard

## Dataset
Source: synthetic (ChatGPT)
Size: 9001 rows × 12 columns
Features: Patient_ID, Age, Diagnosis, Length of stay, Vital signs, Commodity, Medication, Readmitted in 30 days. 

## Methodology 
### Data Preparation
Performed data cleaning using Python (Pandas) to ensure data quality and consistency
Handled missing values and removed inconsistencies across patient records
Standardized categorical variables such as diagnosis, medication, and risk groups

### Feature Engineering
Created risk group classifications (e.g., High Risk vs Low Risk patients)
Derived comorbidity counts to quantify patient health complexity
Categorized length of stay (short vs long) to analyze its impact on readmission
Generated grouped variables for age categories.

### Exploratory Data Analysis (EDA)
- Analyzed readmission trends across diagnoses to identify high-risk conditions
- Evaluated the relationship between length of stay and readmission rates
- Explored age group vs comorbidity interactions using heatmaps
- Compared vital signs (normal vs abnormal) against readmission likelihood
- Identified patterns in multi-factor risk combinations
- Exported the cleaned dataset into a structured Excel format for further analysis

### Analytical Approach
Used Excel formulas and aggregations to compute:
- Readmission rates
- Risk distributions
- Percentage breakdowns across segments
- Applied segmentation techniques to distinguish between:
  - High-risk vs low-risk patients
  - Single vs multiple comorbidity groups

### Risk Factor Analysis
Conducted multi-variable analysis to understand combined effects of:
Comorbidities
Vital abnormalities
Diagnosis type
Identified that patients with ≥2 risk factors show significantly higher readmission probability
Evaluated how stacked risk factors amplify outcomes rather than acting independently

### Insight Generation
- Determined key drivers of readmission, including: Specific diagnoses, Increased length of stay, Multiple comorbidities
- Highlighted non-linear relationships, where risk increases disproportionately with combined factors.

### Dashboard Development
Built an interactive Excel dashboard to present insights visually
Designed features for:
Risk segmentation (High vs Low)
Filtering by medication and patient attributes
Comparative analysis across clinical variables
Focused on clarity and usability for healthcare decision-making

![Hospital Patient Dashbaord](Hospital_Patient.jpg)
![Readmission Probability](Hospital_Admission.jpg)

### Tech Stack
**Python** (Pandas, NumPy) – Data cleaning and analysis

**Excel** – Data visualization and dashboard development

## Key Result
- Patients with multiple comorbidities are significantly more likely to be readmitted
- Length of hospital stay is a strong indicator of readmission risk
- Abnormal vital signs increase the likelihood of readmission

## Final Recommendations
Prioritize monitoring of patients with multiple comorbidities
Implement early intervention strategies for high-risk groups before discharge
Pay closer attention to patients with:
Longer hospital stays
Abnormal vital signs
Use risk segmentation to optimize hospital resource allocation and reduce readmission

## Conclusion 
This project demonstrates how data analytics can support healthcare decision-making by:
- Enabling early identification of high-risk patients
- Supporting better discharge planning
- Reducing hospital readmission rates and associated costs
- Improving overall patient care and outcomes
