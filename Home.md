# heading1
## heading2
### heading3

### T1 Bifactors Project Wiki

########################################
#### DATA PREP ####
########################################
1. Use the script "DataPrep_T1Bifactors.R" to preprocess the data. This script will:
1.    a. Load all data files
1.    d. Transform age from months to years and define age squared
1.    e. Recode male as 0 and female as 1
1.    f. Define the white vs nonwhite groups
1.    c. Remove redundant variables
1.    d. Rename Jacobian and Ravens (18 components) variables
1.    e. Create lobe variables
1.    g. Merge the data files
1.    h. Exclude based on healthExcludev2 and t1Exclude (and calculate how many are missing at each step)
1.    i. Exclude those missing clinical data
1.    l. Calculate how many were on psychiatric psychotropic medications at the time of scanning.
1.    m. Define the psychopathology screening diagnoses
1.    n. Create summary diagnostic variables
1.    j. Save the subject level data in a .csv file
1.    m. Exclude those on psychiatric psychotropic meds and save as a separate data file for sensitivity analyses.

###########################################
#### NMF ANALYSES FOR CT DATA ####
###########################################

Please see the NMF wiki "".

######################
#### GAM ANALYSES ####
######################

1. Use the script "/data/jux/BBL/projects/pncT1AcrossDisorder/scripts/replication/02_GamAnalyses_T1Bifactors_ctNMF.R" to run the GAM analyses. This script will generate the results for "Supplemental Table 1_CT 18 NMF components." This script will also analyze which ctNMF network is significantly associated with fear dimension of the bifactor model.
   a. Run the entire script
   b. Nmf_fear_fdr <- this will print significant networks.
   c. fear_coeff <- this will print model summary for the significant networks.
      (i) under "formula," you can check which network component is of interest for that table.
      (ii) under "parametric coefficient" section, refer to the row "phobia_4factorsv2"
          Here, we get the B, SE, t* values that goes into the table (B=estimate, SE = std.error,t*=t-value)
          (Values in the table are rounded to the nearest hundredth.)
          We don't get p-values from this table because we need to do fdr-correction for the p-values.
   d. p_fear_fdr_round <- this will print fdr-corrected p-values rounded to thousandth.
      (these p-values go into p_fdr column of the table).

##############################
#### SENSITIVITY ANALYSES ####
##############################

1. Use the script "/data/jux/BBL/projects/pncT1AcrossDisorder/scripts/replication/03_GamAnalyses_T1Bifactors_ctNMF_combined.R" to run the sensitivity analyses. This script will generate the results for "Supplemental Table 2_ctNMF vs fear_SensitivityCombined." This script analyses which ctNMF network is significantly associated with the fear dimension of the bifactor models, after taking account into following additional factors: maternal level of education, total brain volume, and in no psychiatric medication sample.
   a. Run the entire script
   b. Nmf_fear_fdr <- this will print significant networks.
   c. models <- this will print model summary for the entire networks; we look at 13 networks that were significant in the main GAM analysis (which are network 1, 2, 3, 5, 7, 9, 10, 11, 12, 13, 14, 16, 18).
      (i) under "formula," you can check which network component is of interest for that table.
      (ii) under "parametric coefficient" section, refer to the row "phobia_4factorsv2"
          Here, we get the B, SE, t* values that goes into the table (B=estimate, SE = std.error,t*=t-value)
          (Values in the table are rounded to the nearest hundredth.)
   d. p_fear_fdr_round <- this will print fdr-corrected p-values rounded to thousandth.
      (these p-values go into p_fdr column of the table).

######################
#### DEMOGRAPHICS ####
######################

1. Use the script "/data/jux/BBL/projects/pncT1AcrossDisorder/scripts/replication/04_Demographics.R" to obtain the demographics for Table 1. Demographics include:
   a. Mean age, Standard Deviation of the age, age range
   b. Number of males and females
   c. Number of Caucasians and non-Caucasians
   d. Maternal level of education (<12 years, >12 years, missing)
   e. Lifetime prevalence of psychiatric disorders.
   f. Percentages on psychiatric medications.

######################
#### SCATTERPLOTS ####
######################

1. Use the script "Scatterplots.R" to make scatterplots of ct by fear.

