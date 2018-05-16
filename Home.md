Author: Antonia Kaczkurkin    |    Date: 05/08/2018     |     Replicator: Anup Sharma 

# T1 NMF Analysis Steps

## Goal
To implement non-negative matrix factorization (NMF), an advanced multivariate analysis technique for identifying brain regions that co-vary across individuals in a consistent way (Sotiras et al. 2015, 2017).

## Published examples
Nassar,† R., Kaczkurkin,† A. N., Xia, C., Sotiras, A., Pehlivanova, M., Moore, T. M., Garcia de La Garza, A., Roalf, D. R., Rosen, A., Lorch, S., Ruparel, K., Shinohara, R. T., Davatzikos, C., Gur, R. C., Gur, R. E., & Satterthwaite, T. D. (in press). Gestational age is dimensionally associated with structural brain network abnormalities across development. Cerebral Cortex.  
†Denotes shared first authorship and equal contribution

Pehlivanova, M., Wolf, D. H., Sotiras, A., Kaczkurkin, A. N., Moore, T. M., Ciric, R., Cook, P. A., Garcia de La Garza, A., Rosen, A., Ruparel, K., Sharma, A., Shinohara, R. T., Roalf, D. R., Gur, R. C., Davatzikos, C., Gur, R. E., Kable,^ J. W., & Satterthwaite,^ T. D. (in press). Diminished cortical thickness is associated with impulsive choice in adolescence. Journal of Neuroscience.  
^ Denotes shared last authorship

## Data Freeze  

1. The final NMF components are in the data freeze folder:  
  a. The 18 CT NMF components are here:  
```
/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/t1struct/n1396_Nmf18Bases_CT_bblids.csv
```  
  b. The 26 Ravens NMF components are here:  
```
/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/t1struct/n1396_Nmf26Bases_Ravens_bblids.csv
```  
  c. Merge the NMF components with your subject-level data of interest for your individual project.  

Below are the steps for how the final NMF components in the data freeze were derived.  

## Prep Data

1. Use the script `/data/jux/BBL/projects/pncNmf/scripts/pncNmf/DataPrep.R` to preprocess the data. This script will:  
  a. Load the relevant data files  
  b. Transform age from months to years  
  c. Recode male as 0, female as 1 and make sex a factor  
  d. Define a binary variable for race (white=1; non-white=0) and make the variable a factor  
  e. Merge the data files  
  f. Exclude based on healthExcludev2 and t1Exclude (and calculate how many are missing at each step)  
  g. Save the .rds subject level data file (n=1396)    
  h. Save the list of bblids and scanids for the final sample

## Create Modality Specific Masks

1. Use the scripts `/data/jux/BBL/projects/pncNmf/scripts/pncNmf/MakeCtMask.sh` or `/data/jux/BBL/projects/pncNmf/scripts/pncNmf/MakeRavensMask.sh` to create modality-specific masks.  
  NOTE: For the Ravens mask, we decided not to include cerebellum. Also, there may be problems applying NMF to GMD due to the very restrictive mask required to remove white matter, so we do not include GMD in these instructions.

2. The CT script will:  
  a. Input the images that passed QA.  
  b. Based on Phil Cook's note that values less than .1 (especially 0s) can be problematic for CT data in particular, this script will create a coverage mask for each subject that removes <.1 values.  
  c. Average all individual subject masks together.  
  d. Binarize and threshold the averaged mask.  
     NOTE: After systematic testing of different thresholds, we decided to use a threshold of .9 for the CT mask.  

3. The Ravens script will:  
  a. Combine the cortical and subcortical priors (areas of coverage).  
     See TemplateCreation wiki (https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation) for documentation of how the priors were made.  
  b. Threshold at .01 and binarize to create a liberal mask with continuous coverage and few holes.  
     NOTE: Systematic tests revealed that the Ravens NMF components were more well-defined and interpretable with this liberal mask than with a mask that was created with the method used for CT.  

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

8. Create a text file with the image paths on CBICA using the script `/cbica/projects/pncNmf/n1396_t1NMF/scripts/GetFilePaths.sh`  

9. Copy the mask from chead to cbica  
```
scp -r username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/masks/ctMask/n1396_ctMask_thr9_2mm.nii.gz /cbica/projects/pncNmf/n1396_t1NMF/masks
```   
```
scp -r username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/masks/ravensMask/n1396_ravensMask_thr01_2mm.nii.gz /cbica/projects/pncNmf/n1396_t1NMF/masks
```  
10. Run NMF  
    a. First, check that the output directory for the error log files (lines 26 and 28) is correctly specified in `/cbica/projects/pncNmf/n1396_t1NMF/scripts/submit_script_extractBasesMT.sh`  
    b. Second, make sure your email address is correctly specified in `submit_script_extractBasesMT.sh`. On line 31, add the email address where you want to receive alerts about the script starting and finishing.  
    c.  The scripts `/cbica/projects/pncNmf/n1396_t1NMF/scripts/Run_NMF_CT.sh` or `/cbica/projects/pncNmf/n1396_t1NMF/scripts/Run_NMF_Ravens.sh` will run NMF. This will call `submit_script_extractBasesMT.sh` to run NMF for multiple component solutions (2-30, evens). To run the script type:  
```
./Run_NMF_CT.sh
```  
OR  
```
./Run_NMF_Ravens.sh
```  
11. The system will email you when each job is started and finished. You can also use `qstat` to see the status of your jobs (`qw`=queued and waiting, `r`=running).  
NOTE: The amount of time this will take depends on how busy the cluster is, how quickly each job can be started, how many subjects you have, and how many components NMF is producing. The simplest case (2 components) may take less than one hour, while more computationally demanding cases (30 components) can take more than 12 hours to run.  

## Calculate the Reconstruction Error
  
1. After running a range of components (2-30, evens), you need to calculate the reconstruction error to help you to determine the ideal number of components to use.  
  a. First, make sure that the paths to your mask, list of subject data paths, results directory, and figures directory are correctly specified in `calcRecError_CT.m` or `calcRecError_Ravens.m` To run:  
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
scp percentageImprovementRecError_CT.png username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/tablesFigures
```  
```
scp reconstructionError_Ravens.png username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/tablesFigures
```  
```
scp reconstructionErrorGradient_Ravens.png username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/tablesFigures
```  
```
scp percentageImprovementRecError_Ravens.png username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/tablesFigures
```  
4. Use firefox to view on chead and sftp to copy the figures to the local computer (if desired).  
5. We calculate the reconstruction error for each solution as the Frobenius norm between the CT or RAVENS data matrix and the NMF approximation. We then plot the reconstruction error for all solutions. Three figures are produced.  
  a. The first figure (`reconstructionError_CT.png` or `reconstructionError_Ravens.png`) gives the reconstruction error as a function of the estimated number of components, while the second figure gives its gradient (`reconstructionErrorGradient_CT.png` or `reconstructionErrorGradient_Ravens.png`). The third figure (`percentageImprovementRecError_CT.png` or `percentageImprovementRecError_Ravens.png`) plots the percentage improvement in the reconstruction error.  
  b. Look at the gradient plot (`reconstructionErrorGradient_CT.png` or `reconstructionErrorGradient_Ravens.png`). The aim is to find the "elbow" of the plot, i.e., when the change seems to saturate. This is your ideal number of components.  
  c. NOTE: We chose the following final component solutions for each modality:  
    1. CT: 18 (After consulting with Aris, we chose the 18-component solution based on the reconstruction error figures and on a split-half reproducibility analysis. It is also consistent with Aris' PNAS paper).  
    2. Ravens: 26 (After consulting with Aris, we chose the 26-component solution based on the reconstruction error figures and on a split-half reproducibility analysis. It is also consistent with the pncPreterm paper).  

## Format the Output
1. Once you've decided on the ideal component number, use the scripts `/cbica/projects/pncNmf/n1396_t1NMF/scripts/formatNmfData_CT.m` and `/cbica/projects/pncNmf/n1396_t1NMF/scripts/formatNmfData_Ravens.m` to convert the .mat output to a .csv file where each column equals one component and each row equals a subject.  
  a. The output will be in `/cbica/projects/pncNmf/n1396_t1NMF/results/CT/NumBases18/OPNMF` or `/cbica/projects/pncNmf/n1396_t1NMF/results/Ravens/NumBases26/OPNMF`  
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

2. Add bblids (subject identifiers) to the .csv file  
  a. The subjects in the output file are in the exact same order as the bblid list used to run NMF.  
  b. Use cbind to combine the bblids and components using the script `/cbica/projects/pncNmf/n1396_t1NMF/scripts/Add_bblids.R`  

3. Copy the .csv files to chead:  
```
scp n1396_Nmf18Bases_CT_bblids.csv username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/subjectData
```  
```
scp n1396_Nmf26Bases_Ravens_bblids.csv username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/subjectData
```  

## Split Half Reproducibility  

1. Split the data set into two equal halves for testing reproducibility.  
   a. Use the script /data/jux/BBL/projects/pncNmf/scripts/SplitHalfSample.rmd to split the file into train and test subsets that are matched on Overall Psychopathology.  
      1. NOTE: You will need to run this script in RStudio because it is a .rmd file that will output several histograms.  
      2. Mount the chead drive.  
      3. Navigate to /data/jux/BBL/projects/pncNmf/scripts in the Mac Finder window.  
      4. Right click (Mac: control+click) on SplitHalfSample.rmd and choose Open with RStudio.  
      5. At the top of the script screen, choose Knit -> Knit to Word.  
      6. This will run the script and create a word doc with the code and histograms that can be saved for future reference.  
      7. This script will also create four .csv files:  
         a. bblids only for train and test (for NMF analyses)  
         b. bblids plus demographics for train and test (for checking whether the groups differ in terms of age, sex, etc.)  
         NOTE: This split half command will create slightly different results every time, so save your results.  
2. Run NMF as usual on the train and test sets separately for the ideal component number only (e.g., 18 for CT or 26 for Ravens).  
3. Calculate the reproducibility between the train and test sets  
```
ssh kaczkura@cbica-cluster.uphs.upenn.edu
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
evaluateReproducibility('/cbica/projects/pncNmf/n1396_t1NMF/results/CT_train','/cbica/projects/pncNmf/n1396_t1NMF/results/CT_test')
```  
4. This will produce three split-sample reproducibility figures here: `/cbica/projects/pncNmf/n1396_t1NMF/figures`  
   a. Adjusted Rand Index
   b. Mean Inner Product
   c. Median Inner Product
5. The main figure to look at is the Adjusted Rand Index (ARI).  
   NOTE: Previously, Aris was using only the average value between matched components to evaluate reproducibility. This has the disadvantage that the values usually decrease as the number of components increases. Thus, his script also now calculates the Adjusted Rand Index between clustering results obtained from the NMF components (he derives a hard clustering solution by using a winner takes all strategy). This index is adjusted for the chance grouping of elements, thus being insensitive to the number of components used.  
6. You want to see a high ARI for your chosen cluster solution.  

## Apply NMF Weights To Jacobian Images  
1. On chead, use the script `/data/jux/BBL/projects/pncNmf/scripts/pncNmf/ResliceDownsampleSmooth_Jacobian.sh` which will:  
   a. Reslice the Jacobian images to 2mm isotropic with antsapplytransforms (this also downsamples the images to 2mm)  
   b. And smooth the images (2mm FWHM) using fslmaths  
2. Zip the files  
```
cd /data/jux/BBL/projects/pncNmf/images/Jacobian/Jacobian_ReslicedDownsampledSmoothed2mm
```  
```
tar -cvf n1396_Jacobian_ReslicedDownsampledSmoothed2mm.tar.gz *
```  
3. Copy the downsampled/smoothed files to CBICA
```
scp -r username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/images/Jacobian/Jacobian_ReslicedDownsampledSmoothed2mm/n1396_Jacobian_ReslicedDownsampledSmoothed2mm.tar.gz /cbica/projects/pncNmf/n1396_t1NMF/images/Jacobian_ReslicedDownsampledSmoothed2mm
```  
4. Unzip the files, delete the tar.gz file, and check that all 1396 files were copied over
```
tar -xvf n1396_Jacobian_ReslicedDownsampledSmoothed2mm.tar.gz
```  
```
rm n1396_Jacobian_ReslicedDownsampledSmoothed2mm.tar.gz
```  
```
ls -1 | wc -l
```  
5. Get a list of the file paths using the script `/cbica/projects/pncNmf/n1396_t1NMF/scripts/GetFilePaths_jacobian.sh` on CBICA.  
   a. Make sure the bblids are in the same order as the CT NMF results.  
6. Apply the NMF weights to the images (calculateComponentWeightedAverageNIFTI(dataList,resultsDir,numBases))  
   a. Make sure to save any prior outputs of "cmpWeightedAverageNumBases_18.csv" with a new name, otherwise running this function again will overwrite prior output.  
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
calculateComponentWeightedAverageNIFTI('/cbica/projects/pncNmf/n1396_t1NMF/subjectData/n1396_JacobianPaths.csv','/cbica/projects/pncNmf/n1396_t1NMF/results/CT/',18)
```  
```
calculateComponentWeightedAverageNIFTI('/cbica/projects/pncNmf/n1396_t1NMF/subjectData/n1396_RavensPaths.csv','/cbica/projects/pncNmf/n1396_t1NMF/results/CT/',18)
```  
7. Copy the output back to chead  
```
scp -r cmpWeightedAverageNumBases_18_ravens.csv 
```  
```
username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/subjectData/
```  
8. Merge the datafile with the subject-level data of interest.  
   a. Load the output in R.  
   b. Shorten the first variable to be scanid only.  
   c. Rename the variables.  
   d. Make the new variables numeric.  
   e. Merge with the subject level data and save.  
