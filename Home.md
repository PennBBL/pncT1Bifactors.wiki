# T1 Bifactors Project Wiki
## DATA PREP 
Use the script "DataPrep_T1Bifactors.R" to preprocess the data. The script will:
* Load all data files
* Transform age from months to years and define age squared
* Recode male as 0 and female as 1
* Define the white vs nonwhite groups
* Remove redundant variables
* Rename Jacobian and Ravens (18 components) variables
* Create lobe variables
* Merge the data files
* Exclude based on healthExcludev2 and t1Exclude (and calculate how many are missing at each step)
* Exclude those missing clinical data
* Calculate how many were on psychiatric psychotropic medications at the time of scanning.
* Define the psychopathology screening diagnoses
* Create summary diagnostic variables
* Save the subject level data in a .csv file
* Exclude those on psychiatric psychotropic meds and save as a separate data file for sensitivity analyses

## NMF ANALYSES FOR CT DATA 
Please see the NMF wiki.

## GAM ANALYSES 
Use the script "/data/jux/BBL/projects/pncT1AcrossDisorder/scripts/replication/02_GamAnalyses_T1Bifactors_ctNMF.R" to run the GAM analyses. The script analyzes which ctNMF networks are significantly associated with the fear dimension of the bifactor model. It will:
* Load the preprocessed subject data (n=1396)
* Run GAM model (18 NMF components ~ spline age, sex, average manual rating, bifactor scores)
* Generate summary tables for the 18 GAM models (one for each ctNMF network)
* Generate FDR-corrected p-values

The results from this script goes to "Table 2_CT 18 NMF components." 
1. Run the entire script
1. ``Nmf_fear_fdr`` : prints the significant ctNMF networks.
1. ``fear_coeff`` : prints the model summaries for the significant ctNMF networks.  
     - Under "formula," you can check which network component is of interest for that table.  
     - Under "parametric coefficient" section, use the row "phobia_4factorsv2" to get the B, SE, t* values (B=estimate, SE = std.error,t*=t-value) (Round values to the nearest hundredth).  
     - We don't get p-values from here because we need fdr-corrected p-values.  
1. ``p_fear_fdr_round`` : prints FDR-corrected p-values rounded to the thousandth (p_fdr).

## SENSITIVITY ANALYSES
Use the script "/data/jux/BBL/projects/pncT1AcrossDisorder/scripts/replication/03_GamAnalyses_T1Bifactors_ctNMF_combined.R" to run the sensitivity analyses. The script analyses which ctNMF networks are significantly associated with the fear dimension of the bifactor models, after taking account into additional factors (maternal level of education and total brain volume in no psychiatric medication sample). It will:
* Load the preprocessed subject data (n=1239, uses no psych med sample)
* Run GAM model (18 NMF components ~ spline age, sex, average manual rating, maternal level of education, total brain volume, bifactor scores)
* Generate summary tables for the 18 GAM models (one for each ctNMF network)
* Generate FDR-corrected p-values

The results from this script goes to "Supplemental Table 1_ctNMF vs fear_SensitivityCombined." 
1. Run the entire script
1. ``Nmf_fear_fdr`` : prints the significant ctNMF networks
1. ``models`` : prints the model summary for the entire networks; we report values for thirteen ctNMF networks that were significant in the main GAM analysis (which are network 1, 2, 3, 5, 7, 9, 10, 11, 12, 13, 14, 16, and 18)  
     - under "formula," you can check which network component is of interest for that table.  
     - under "parametric coefficient" section, use the row "phobia_4factorsv2" to get the B, SE, t* values (B=estimate, SE = std.error,t*=t-value) (Round values to the nearest hundredth).  
1. ``p_fear_fdr_round`` : prints FDR-corrected p-values rounded to the thousandth (p_fdr).

## DEMOGRAPHICS
Use the script "/data/jux/BBL/projects/pncT1AcrossDisorder/scripts/replication/04_Demographics.R" to obtain the demographics for Table 1. Demographics include:
* Mean age, standard deviation of the age, age range
* Number of males and females
* Number of Caucasians and non-Caucasians
* Maternal level of education (<12 years, >12 years, missing)
* Lifetime prevalence of psychiatric disorders
* Percentages on psychiatric medications

## SCATTERPLOTS
Use the script "Scatterplots.R" to make scatterplots of ct by fear.

