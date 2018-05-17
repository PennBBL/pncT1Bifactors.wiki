## Data preparation 
Use the script `/data/jux/BBL/projects/pncT1AcrossDisorder/scripts/pncT1Bifactors/DataPrep_T1Bifactors.R` to preprocess the data. The script will:
* Load all data files.
* Transform age from months to years and define age squared.
* Recode male as 0 and female as 1 and make sex a factor.
* Define a dichotomous race variable (white=1, non-white=0) and make it a factor.
* Remove redundant variables.
* Prep the Jacobian and Ravens (18 components) files for merging.
* Create lobe variables.
* Merge the data files.
* Exclude based on healthExcludev2 and t1Exclude (and calculate how many are missing at each step).
* Exclude those missing clinical data.
* Calculate how many were on psychiatric psychotropic medications at the time of scanning.
* Define the psychopathology screening diagnoses (1=diagnosis, 0=typically developing).
* Create summary diagnostic variables for the anxious-misery disorders, psychotic disorders, behavioral disorders, fear disorders, and all disorders).
* Save the subject level data in a .rds file.
* Exclude those on psychiatric psychotropic meds and save as a separate data file for sensitivity analyses.

## NMF analyses for CT data 
Please see the NMF wiki: https://github.com/PennBBL/pncNMF/wiki

## GAM analyses 
Use the script `/data/jux/BBL/projects/pncT1AcrossDisorder/scripts/pncT1Bifactors/GamAnalyses_T1Bifactors_ctNMF.R` to run the GAM analyses. The script analyzes which ctNMF networks are significantly associated with the fear dimension of the bifactor model. It will:
* Load the preprocessed subject data (n=1394)
* Run GAM model (18 NMF components ~ spline age, sex, average manual rating, bifactor scores)
* Generate summary tables for the 18 GAM models (one for each ctNMF network)
* Generate FDR-corrected p-values

The results from this script goes to "Table 2_CT 18 NMF components." 
* ``Nmf_fear_fdr`` : prints the significant ctNMF networks.
* ``fear_coeff`` : prints the model summaries for the significant ctNMF networks.  
     - Under "formula," you can check which network component is of interest for that table.  
     - Under "parametric coefficient" section, use the row "phobia_4factorsv2" to get the B, SE, t* values (B=estimate, SE = std.error,t*=t-value) (Round values to the nearest hundredth).  
     - We don't get p-values from here because we need FDR-corrected p-values.  
* ``p_fear_fdr_round`` : prints FDR-corrected p-values rounded to the thousandth (p_fdr).

## Sensitivity analyses
Use the script `/data/jux/BBL/projects/pncT1AcrossDisorder/scripts/pncT1Bifactors/GamAnalyses_T1Bifactors_ctNMF_combined.R` to run the sensitivity analyses. The script analyses which ctNMF networks are significantly associated with the fear dimension of the bifactor models, after taking account into additional factors (maternal level of education and total brain volume in no psychiatric medication sample). It will:
* Load the preprocessed subject data (n=1239, uses no psych med sample)
* Run GAM model (18 NMF components ~ spline age, sex, average manual rating, maternal level of education, total brain volume, bifactor scores)
* Generate summary tables for the 18 GAM models (one for each ctNMF network)
* Generate FDR-corrected p-values

The results from this script goes to "Supplemental Table 1_ctNMF vs fear_SensitivityCombined." 
* ``Nmf_fear_fdr`` : prints the significant ctNMF networks
* ``models`` : prints the model summary for the entire networks; we report values for thirteen ctNMF networks that were significant in the main GAM analysis (which are network 1, 2, 3, 5, 7, 9, 10, 11, 12, 13, 14, 16, and 18)  
     - under "formula," you can check which network component is of interest for that table.  
     - under "parametric coefficient" section, use the row "phobia_4factorsv2" to get the B, SE, t* values (B=estimate, SE = std.error,t*=t-value) (Round values to the nearest hundredth).  
* ``p_fear_fdr_round`` : prints FDR-corrected p-values rounded to the thousandth (p_fdr).

## Demographics
Use the script `/data/jux/BBL/projects/pncT1AcrossDisorder/scripts/pncT1Bifactors/Demographics.R` to obtain the demographics for Table 1. Demographics include:
* Mean age, standard deviation of the age, age range
* Number of males and females
* Number of Caucasians and non-Caucasians
* Maternal level of education (<12 years, >12 years, missing)
* Lifetime prevalence of psychiatric disorders
* Percentages on psychiatric medications

## Figures and Scatterplots
* Use the script `/data/jux/BBL/projects/pncT1AcrossDisorder/scripts/pncT1Bifactors/Scatterplots.R` to make scatterplots of ct by fear.
* Use the scripts Figure_BifactorsByDiagnoses.R and Figure_CorrTraitsByDiagnoses.R to make the bifactor or correlated traits by diagnosis figures.

## NMF components as predictors of Fear
* Use the script NmfPredictsFear_T1Bifactors.R to test whether NMF components provide predictive power above and beyond demographics info only. 


