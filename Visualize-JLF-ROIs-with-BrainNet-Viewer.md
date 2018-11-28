**Author**: Antonia Kaczkurkin  
**Date**: 11/28/2018   
**Replicator**:   
**Goal**: To generate brain images using BrainNet Viewer (a software application used to view structures in 3D).

## Create a file with a list of the significant t-values and atlas index numbers  

1. Use the script `/data/jux/BBL/projects/pncT1AcrossDisorder/scripts/KaczkurkinPark_BifactorStructure/GamAnalyses_T1Bifactors_JLFct.R` or to:  
   a. Load the subject data and JLF atlas labels  
   b. Run GAM models with the JLF ROIs derived from cortical thickness data  
   c. Pull the FDR-corrected significant ROI names and t-values into a data frame  
   d. Merge with the JLF atlas file to add index numbers that correspond to the significant ROIs  
   e. Save just the t-values and index numbers as a .csv file  

## Create an image with t-values assigned to each significant region
1. Use the function: `AssignTValueToAtlas.m` to assign the significant t-values to the JLF atlas for input into BrainNet Viewer.   

First, make sure your atlas is in .nii format (not .nii.gz).    
```
   fslchfiletype NIFTI *.nii.gz  
```  
Run the function `AssignTValueToAtlas` but check that the paths are correctly specified in `Run_AssignTValueToAtlas_ctFear.m` before running.  
```
   matlab -nodesktop
```  
```
   Run_AssignTValueToAtlas_ctFear  
```  
This will output an image file in the folder you specified.  

2. Copy the image file to your local computer (only if using BrainNet Viewer on your local computer).  
```
   sftp username@chead.uphs.upenn.edu
```  
```
   cd /data/jux/BBL/projects/pncT1AcrossDisorder/images/JLF_ct
```  
```
   get JLFct_signifROIs_fear.nii
```  
3. Download BrainNet Viewer from `https://www.nitrc.org/frs/?group_id=504` or use the copy on server located here: `/data/jux/BBL/projects/pncT1AcrossDisorder/BrainNetViewer_20171031`  

4. To open BrainNet Viewer on the server:  
```
   cd /data/jux/BBL/projects/pncT1AcrossDisorder/BrainNetViewer_20171031
```  
```
   matlab -nodesktop
```  
```
   BrainNet
```  
5. The BrainNet Viewer GUI will open.  
   a. File -> Load File  
   b. Surface: Select `/data/jux/BBL/projects/pncT1AcrossDisorder/BrainNetViewer_20171031/Data/SurfTemplate/BrainMesh_ICBM152.nv`  
   c. Mapping: Select `/data/jux/BBL/projects/pncT1AcrossDisorder/images/JLF_ct/JLFct_signifROIs_fear.nii`  
   d. Ok  

6. The BrainNet_Option box will open.  
   a. Layout: Choose Full View  
   b. Volume: ROI drawing  
   c. Ok  

7. The default is each ROI in a different color. To create a custom color palette:  
   a. Use the function 

   