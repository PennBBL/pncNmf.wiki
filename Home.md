Author: Antonia Kaczkurkin    |    Date: 05/04/2018     |     Replicator: Anup Sharma 

# T1 NMF Analysis Steps

## Goal
To implement non-negative matrix factorization (NMF), an advanced multivariate analysis technique for identifying brain regions that co-vary across individuals in a consistent way (Sotiras et al. 2015, 2017).

## Published examples
Nassar,† R., Kaczkurkin,† A. N., Xia, C., Sotiras, A., Pehlivanova, M., Moore, T. M., Garcia de La Garza, A., Roalf, D. R., Rosen, A., Lorch, S., Ruparel, K., Shinohara, R. T., Davatzikos, C., Gur, R. C., Gur, R. E., & Satterthwaite, T. D. (in press). Gestational age is dimensionally associated with structural brain network abnormalities across development. Cerebral Cortex.  
†Denotes shared first authorship and equal contribution

Pehlivanova, M., Wolf, D. H., Sotiras, A., Kaczkurkin, A. N., Moore, T. M., Ciric, R., Cook, P. A., Garcia de La Garza, A., Rosen, A., Ruparel, K., Sharma, A., Shinohara, R. T., Roalf, D. R., Gur, R. C., Davatzikos, C., Gur, R. E., Kable,^ J. W., & Satterthwaite,^ T. D. (in press). Diminished cortical thickness is associated with impulsive choice in adolescence. Journal of Neuroscience.  
^ Denotes shared last authorship

## Prep Data

1. Use the script `/data/jux/BBL/projects/pncNmf/scripts/pncNmf/DataPrep.R` to preprocess the data. This script will:  
  a. Load the relevant data files  
  b. Transform age from months to years  
  c. Recode male as 0, female as 1 and make sex a factor  
  d. Define a binary variable for race (white=1; non-white=2) and make the variable a factor  
  e. Merge the data files  
  f. Exclude based on healthExcludev2 and t1Exclude (and calculate how many are missing at each step)  
  g. Save the .rds subject level data file (n=1396)    
  h. Save the list of bblids and scanids for the final sample

## Create Modality Specific Masks

1. Use the scripts `/data/jux/BBL/projects/pncNmf/scripts/pncNmf/MakeCtMask.sh` or `/data/jux/BBL/projects/pncNmf/scripts/pncNmf/MakeRavensMask.sh` to create modality-specific masks.  
  NOTE: For the Ravens mask, we decided not to include cerebellum. Also, there may be problems applying NMF to GMD due to the very restrictive mask required to remove white matter, so we do not include GMD in these instructions.

2. The CT script will:  
  a. Input the images that passed QA  
  b. Based on Phil Cook's note that values less than .1 (especially 0s) can be problematic for CT data in particular, create a coverage mask for each subject that removes <.1 values.  
  c. Average all individual subject masks together.  
  d. Binarize and threshold the averaged mask.  
     NOTE: After systematic testing of different thresholds, we decided to use a threshold of .9 for the CT mask.  

3. The Ravens script will:  
  a. Combine the cortical and subcortical priors (areas of coverage).  
     See TemplateCreation wiki (https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation) for documentation of how the priors were made.  
  b. Threshold at .01 and binarize to create a liberal mask with continuous coverage and few holes.  
     NOTE: Systematic tests revealed that the NMF components were more well-defined and interpretable with this liberal mask than with a mask that was created with the method used for CT.  

4. Final masks are here:  
 ```
/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/t1struct/n1396_ctMask_thr9_2mm.nii.gz
```  
```
/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/t1struct/n1396_ravensMask_thr01_2mm.nii.gz
```  

## NMF Analyses

1. Look for missing data using the scripts, `/data/jux/BBL/projects/pncNmf/scripts/pncNmf/FindMissingCt.sh` and `/data/jux/BBL/projects/pncNmf/scripts/pncNmf/FindMissingRavens.sh`  
  a. This script will output a file in subjectData only if missing data is found.  

2. Smooth the data and save the filenames into a text file for zipping the data using the scripts, `/data/jux/BBL/projects/pncNmf/scripts/pncNmf/Smooth_Ct.sh` or `/data/jux/BBL/projects/pncNmf/scripts/pncNmf/Smooth_Ravens.sh`     
  a. To check that the correct number of smoothed files are in the directory:  
  `ls -1 | wc -l`    
  NOTE: After systematic testing, we settled on 4mm FWHM smoothing for CT and 8mm FWHM smoothing for Ravens.  

3. Zip the files using the script `/data/jux/BBL/projects/pncNmf/scripts/pncNmf/ZipFiles.sh`  

4. Then copy them to CBICA       
```
ssh username@cbica-cluster.uphs.upenn.edu
```  
```
sudo -u pncnmf sudosh
```  
```
scp -r username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/images/n1396_CtData_smoothed4mm.tar.gz /cbica/projects/pncNmf/n1396_t1NMF/images/CT_smoothed4mm
```  
```
scp -r username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/images/n1396_RavensData_smoothed8mm.tar.gz /cbica/projects/pncNmf/n1396_t1NMF/images/Ravens_smoothed8mm
```  

5. Extract the files (can also delete the tar file)  
```
tar -xvf n1396_CtData_smoothed4mm.tar.gz
```  
```
tar -xvf n1396_RavensData_smoothed8mm.tar.gz
```  
```
rm n1396_CtData_smoothed4mm.tar.gz
```  
```
rm n1396_RavensData_smoothed8mm.tar.gz
```  
```
ls -1 | wc -l
```  

6. Permissions: If you need to allow others permission to access the directory, use:      
```
chmod -R g+rwX CT_smoothed4mm/
```  
```
chmod -R g+rwX Ravens_smoothed8mm/
```  

7. Copy the list of bblids and scanids from chead to cbica.            
```
scp -r username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/subjectData/n1396_T1_bblids_scanids.csv /cbica/projects/pncNmf/n1396_t1NMF/subjectData
```  

8. Create a text file with the image paths on CBICA. See script `/data/jux/BBL/projects/pncNmf/scripts/pncNmf/GetFilePaths.sh` on cbica.  

9. Copy the mask from chead to cbica  
```
scp -r username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/masks/ctMask/n1396_ctMask_thr9_2mm.nii.gz /cbica/projects/pncNmf/n1396_t1NMF/masks
```   
```
scp -r username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/masks/ravensMask/n1396_ravensMask_thr01_2mm.nii.gz /cbica/projects/pncNmf/n1396_t1NMF/masks
```  
10. Run NMF  
    a. First, check that the output directory for the error files is correctly specified in `/cbica/projects/pncNmf/n1396_t1NMF/scripts/submit_script_extractBasesMT.sh`  
    b. Also make sure your email address is correctly specified in `submit_script_extractBasesMT.sh`  
    c. Then, run the script `/cbica/projects/pncNmf/n1396_t1NMF/scripts/Run_NMF_CT.sh` or `/cbica/projects/pncNmf/n1396_t1NMF/scripts/Run_NMF_Ravens.sh`  
      This will call `submit_script_extractBasesMT.sh` to run NMF for multiple component solutions (2-30, evens).  
    d. The system will email you when each job is started and finished.  
    e. The amount of time this will take depends on how busy the cluster is, how quickly each job can be started, how many subjects you have, and how many components NMF is producing. The simplest case (2 components) may take less than one hour, while more computationally demanding cases (30 components) can take more than 12 hours to run.  

## Calculate the reconstruction error
  
1. After running a range of components (2-30, evens), you need to calculate the reconstruction error to help you to determine the ideal number of components to use.  
```
ssh username@cbica-cluster.uphs.upenn.edu
```  
```
sudo -u pncnmf sudosh  
```
```
cd /cbica/projects/pncNmf/n1396_t1NMF/scripts  
```  
```
matlab -nodesktop
```  
```
addpath('/sbia/sbiasfw/external/matlab/extras/nifti/20130306/')
```  
```
calcRecError_CT
```  
OR
```
calcRecError_Ravens
```  
2. The script will run for a few minutes and then the reconstruction error figures will be saved as .png files in the folder: `/cbica/projects/pncNmf/n1396_t1NMF/figures`  
3. Move the gradient figures to chead:  
```
scp reconstructionError_CT.png username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/tablesFigures
```  
```
scp reconstructionErrorGradient_CT.png username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/tablesFigures
```  
```
scp reconstructionError_Ravens.png username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/tablesFigures
```  
```
scp reconstructionErrorGradient_Ravens.png username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/tablesFigures
```  
4. Use firefox to view on chead and sftp to copy them to local computer (if desired).  
5. We calculate the reconstruction error as the Frobenius between the data and the estimated non-negative approximation. At the end, two figures are produced. The first gives the reconstruction error as a function of the estimated number of components, while the second one gives its gradient. Look at the gradient plot (the one increasing): the aim is to find the "elbow" of the plot, i.e., when the change seems to saturate. This is your ideal number of components.  
  NOTE: We chose the following final components for each modality:  
  CT: 18 (Aris preferred the 18-component solution based on the reconstruction error figures. It is also consistent with his PNAS paper).  
  Ravens: 26 (Aris preferred the 26-component solution based on the reconstruction error figures. It is also consistent with the pncPreterm paper).  

## Format the output
1. Once you've decided on the ideal component number, use the scripts `/cbica/projects/pncNmf/n1396_t1NMF/scripts/formatNmfData_CT.m` and `/cbica/projects/pncNmf/n1396_t1NMF/scripts/formatNmfData_Ravens.m` to convert the .mat output to .csv where each component equals one column (the output will be in `/cbica/projects/pncNmf/n1396_t1NMF/results/CT/NumBases18/OPNMF` or `/cbica/projects/pncNmf/n1396_t1NMF/results/Ravens/NumBases26/OPNMF`).  
```
cd /cbica/projects/pncNmf/n1396_t1NMF/scripts
```  
```
matlab -nodesktop
```  
```
formatNmfData_CT
```  
OR
```
formatNmfData_Ravens
```  
```
exit
```  

2. Add bblid names to the .csv file  
  a. The subjects in the output file are in the exact same order as the bblid list used to run NMF.  
  b. Use cbind to combine the bblids and components using the script `/cbica/projects/pncNmf/n1396_t1NMF/scripts/Add_bblids.R`  

3. Copy to chead  
```
scp n1396_Nmf18Bases_CT_bblids.csv username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/subjectData
```  
```
scp n1396_Nmf26Bases_Ravens_bblids.csv username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/subjectData
```  
4. Merge the NMF components and subject-level data of interest for your individual project.

