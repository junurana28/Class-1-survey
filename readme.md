
#Final Project on "High ACE Exposure and Recency of Preventive Care: A Gender-Focused Analysis"

## Project Description
This repository includes the description of dataset and R code used to analyze it. The project is part of an exercise to practice working with real-world data in R. This analysis was done using 2023 Behavioral Risk Factor Surveillance System (BRFSS) data, including adults ≥18 years.

## Files Included in the assignment
- `LLCP2023.XPT`: BRFSS 2023 dataset
- `ADA Analysis.R`: R script used to summarize and visualize the data
- `readme.md`: This file

## What codes were used in the whole analysis
- Required packages were loaded first. 
- Imported the 2023 BRFSS SAS transport file (LLCP2023.XPT) using read_xpt().
- Created a new dataset with a subset to variables of interest BRFSS2 with age group (_AGE_G), sex (SEXVAR), preventive care question (CHECKUP1), race/ethnicity (RRCLASS3), education (EDUCA), income (_INCOMG1), and the 11 ACE items.
- Cleaned and recoded raw BRFSS categories
- Defined ACE groups (ace_yesno, ace_freq) to streamline recoding for making the response consistent to calculate ACE score later.
- Recoded “Don’t know”, “Refused”, and blank codes (7, 9, 77, 99) to NA for ACEs, CHECKUP1, RRCLASS3, income, and education, keeping meaningful categories (e.g., RRCLASS3=7 retained).
- Droped observations with missing data on analysis variables to create the final analytic dataset BRFSS3.
- Created a main outcome and exposure variables
- Recoded the outcome variable CHECKUP1 into checkup_cat with three levels: recent (≤1 year), intermediate (2-5 years), and rare (≥5 years/never), with recent as the reference category.
- Recoded each ACE item to binary (0/1) and combined ACE parental divorce/separation categories appropriately.
- Summed up all ACE items to create a total ACE score (ace_total).
- Created ace_high4 / ace_exposure to indicate high ACE exposure (≥4 ACEs vs 0-3 ACEs).
- Converted sex, age group, race/ethnicity, education, and income into labeled factor variables with appropriate reference categories.
- Did Descriptive statistics by using summary(), table(), and describe() to examine distributions of checkup_cat, ACE exposure, and covariates.
- Created a Table 1 of sample characteristics stratified by ACE exposure using gtsummary::tbl_summary() and add_p().
- Exported Table 1 as PNG file.
- Fitted an unadjusted multinomial model (model1) with checkup_cat as the outcome and ace_exposure as the main predictor.
- Extracted odds ratios and 95% CIs for intermediate and rare vs recent checkups using broom::tidy(..., exponentiate = TRUE).
- Fitted an adjusted multinomial model (model_adj) including ACE exposure plus sex, age category, race, education, and income.
- Obtained adjusted ORs and CIs and interpret the association between high ACE exposure and less recent preventive care.
- Fitted an interaction model with ace_exposure * sex and performed a likelihood ratio test (lrtest) comparing models with and without the interaction to assess whether sex modifies the ACE–preventive care association.
- Created a forest plot to visually present ORs in adjusted and unadjusted models.

## How to Run the Code
1. Download or clone this repository to your computer
2. Open `analysis_code.R` in RStudio
3. Make sure your working directory is set to the folder where the files are saved
4. Run the script

## Author
- Name: Junu Rana Magar  
- Course: Advanced Data Analysis 
- Date: Dec 2025
