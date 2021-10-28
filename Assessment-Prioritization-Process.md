# Assessment Prioritization Process
Assessment prioritization involves retrieving and summarizing from various sources.  In order to create a simpler process for assessment prioritization in 2022 and in future years, detailed steps are provided below.  

# New assessment results 
The results from new assessments will be used to update multiple factors and calculations:
1. Update the "stock_year.csv" file based on the stocks assessed in the most recent assessment cycle. The name structure should be capitalized first word, lower case second word, and with area indicator for area specific assessments. As example for a coastwide assessment for big skate the name would be entered in the file as "Big skate". An example of an area based assessment would be lingcod where they are labeled either "Lingcod North" or "Lingcod South". For consistence the area naming used to data are: CA, OR, WA, South CA, North CA, North, South, Central. Finally, update the Year column to indicate the year of the new assessment.
2. Add the Report.sso file from each new assessment with a name structure that aligns with the naming structure in the Species and Year columns from the "stock_year.csv". Example: Copper_rockfish_South_CA_2021_Report.sso, Dover_sole_2021_Report.sso.
3. Update specific tables with the results from the new assessments. This is done via function `get_assess_results()` which will read the new Report files in the data folder and will update the following tables: psa.csv and assessment_history.csv. For the psa.csv a biomass weighted fraction unfished ("status") will be calculated for stock with multiple areas. Finally, a table will be created and saved to the data folder that contains the species name including area, assessment year, sigmaR, and mean age in the catch. These values are used by the "Abundance" and the "Assess Freq" Factors.

# Commercial and recreational data

# Data availability

## Survey Data

### NWFSC WCGBT Survey

### NWFSC HKL Survey

### Maturity Samples

## Commercial BDS Data

## Recreational BDS Data
