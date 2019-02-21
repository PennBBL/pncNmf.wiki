Author: Antonia Kaczkurkin    |    Date: 05/16/2018     |     Replicator: Anup Sharma 

## Goal
To implement non-negative matrix factorization (NMF), an advanced multivariate analysis technique for identifying brain regions that co-vary across individuals in a consistent way ([Sotiras et. al 2015](https://www.sciencedirect.com/science/article/pii/S1053811914009756?via%3Dihub), [Sotiras et. al 2017](http://www.pnas.org/content/114/13/3527)).

## Published Examples
Nassar,† R., Kaczkurkin,† A. N., Xia, C., Sotiras, A., Pehlivanova, M., Moore, T. M., Garcia de La Garza, A., Roalf, D. R., Rosen, A., Lorch, S., Ruparel, K., Shinohara, R. T., Davatzikos, C., Gur, R. C., Gur, R. E., & Satterthwaite, T. D. (2018). [Gestational age is dimensionally associated with structural brain network abnormalities across development.](https://academic.oup.com/cercor/advance-article-abstract/doi/10.1093/cercor/bhy091/4980862?redirectedFrom=fulltext) Cerebral Cortex.  
†Denotes shared first authorship and equal contribution

Pehlivanova, M., Wolf, D. H., Sotiras, A., Kaczkurkin, A. N., Moore, T. M., Ciric, R., Cook, P. A., Garcia de La Garza, A., Rosen, A., Ruparel, K., Sharma, A., Shinohara, R. T., Roalf, D. R., Gur, R. C., Davatzikos, C., Gur, R. E., Kable,^ J. W., & Satterthwaite,^ T. D. (2018). [Diminished cortical thickness is associated with impulsive choice in adolescence.](http://www.jneurosci.org/content/early/2018/02/12/JNEUROSCI.2200-17.2018) Journal of Neuroscience.  
^ Denotes shared last authorship

## Data Freeze  

The final NMF components are in the data freeze folder.  
  
1. There are 18 CT NMF components and 26 Ravens NMF components. There are located here:  
```
/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/nmf/
```  
2. Merge the NMF components from `n1396_Nmf18Bases_CT_bblids.csv` or `n1396_Nmf26Bases_Ravens_bblids.csv` with your subject-level data of interest for your individual project.  
3. The component maps for visualization are in the same folder. They have names like `CtNMF1.nii`. There are also maps that have been transformed to MNI space for loading into Caret (e.g., `CtNMF1_mni2mm.nii`).

Below are the steps for how the final NMF components in the data freeze were derived.  

## Prep Data

1. Use the script [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/DataPrep.R`](https://github.com/PennBBL/pncNMF/blob/master/DataPrep.R) to preprocess the data. This script will:  
  a. Load the relevant data files  
  b. Transform age from months to years  
  c. Recode male as 0, female as 1 and make sex a factor  
  d. Define a binary variable for race (white=1; non-white=0) and make the variable a factor  
  e. Merge the data files  
  f. Exclude based on healthExcludev2 and t1Exclude (and calculate how many are missing at each step)  
  g. Save the .rds subject level data file (n=1396)    
  h. Save the list of bblids and scanids for the final sample

## Create Modality Specific Masks

1. Use the scripts [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/MakeCtMask.sh`](https://github.com/PennBBL/pncNMF/blob/master/MakeCtMask.sh) or [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/MakeRavensMask.sh`](https://github.com/PennBBL/pncNMF/blob/master/MakeRavensMask.sh) to create modality-specific masks.  
  NOTE: For the Ravens mask, we decided not to include cerebellum. Also, there may be problems applying NMF to GMD due to the very restrictive mask required to remove white matter, so we do not include GMD in these instructions.

2. The CT script will:  
  a. Input the images that passed QA.  
  b. Based on Phil Cook's note that values less than .1 (especially 0s) can be problematic for CT data in particular, this script will create a coverage mask for each subject that removes <.1 values.  
  c. Average all individual subject masks together.  
  d. Binarize and threshold the averaged mask.  
     NOTE: After systematic testing of different thresholds, we decided to use a threshold of .9 for the CT mask.  

3. The Ravens script will:  
  a. Combine the cortical and subcortical priors (areas of coverage).  
     See [TemplateCreation wiki](https://github.com/PennBBL/pncReproc2015Scripts/wiki/TemplateCreation) for documentation of how the priors were made.  
  b. Threshold at .01 and binarize to create a liberal mask with continuous coverage and few holes.  
     NOTE: Systematic tests revealed that the Ravens NMF components were more well-defined and interpretable with this liberal mask than with a mask that was created with the method used for CT.  

4. Final masks are here:  
 ```
/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/t1struct/n1396_ctMask_thr9_2mm.nii.gz
```  
```
/data/joy/BBL/studies/pnc/n1601_dataFreeze/neuroimaging/t1struct/n1396_ravensMask_thr01_2mm.nii.gz
```  

## Run NMF Decomposition

1. Look for missing data using the scripts, [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/FindMissingCt.sh`](https://github.com/PennBBL/pncNMF/blob/master/FindMissingCt.sh) and [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/FindMissingRavens.sh`](https://github.com/PennBBL/pncNMF/blob/master/FindMissingRavens.sh)  
  a. This script will output a file in subjectData only if missing data is found.  

2. Smooth the data and save the filenames into a text file for zipping the data using the scripts, [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/Smooth_Ct.sh`](https://github.com/PennBBL/pncNMF/blob/master/Smooth_Ct.sh) or [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/Smooth_Ravens.sh`](https://github.com/PennBBL/pncNMF/blob/master/Smooth_Ravens.sh)     
  a. To check that the correct number of smoothed files are in the directory:  
  `ls -1 | wc -l`    
  NOTE: After systematic testing, we settled on 4mm FWHM smoothing for CT and 8mm FWHM smoothing for Ravens.  

3. Zip the files using the script [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/ZipFiles.sh`](https://github.com/PennBBL/pncNMF/blob/master/ZipFiles.sh)  

4. Then copy them to the CBICA cluster       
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

5. Extract the files, delete the tar file, and check that the correct number of files was copied over.  
```
tar -xvf n1396_CtData_smoothed4mm.tar.gz
```  
```
rm n1396_CtData_smoothed4mm.tar.gz
```  
```
ls -1 | wc -l
```  
```
tar -xvf n1396_RavensData_smoothed8mm.tar.gz
```  
```
rm n1396_RavensData_smoothed8mm.tar.gz
```  
```
ls -1 | wc -l
```  

6. Permissions: If you need to allow others permission to access the directory, use:      
```
chmod -R 770 CT_smoothed4mm/
```  
```
chmod -R 770 Ravens_smoothed8mm/
```  

7. Copy the list of bblids and scanids from the chead to cbica cluster.            
```
scp -r username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/subjectData/n1396_T1_bblids_scanids.csv /cbica/projects/pncNmf/n1396_t1NMF/subjectData
```  

8. Create a text file with the image paths on CBICA using the script [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/GetFilePaths.sh`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/GetFilePaths.sh)  

9. Copy the masks from chead to cbica  
```
scp -r username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/masks/ctMask/n1396_ctMask_thr9_2mm.nii.gz /cbica/projects/pncNmf/n1396_t1NMF/masks
```   
```
scp -r username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/masks/ravensMask/n1396_ravensMask_thr01_2mm.nii.gz /cbica/projects/pncNmf/n1396_t1NMF/masks
```  
10. Run NMF  
    a. First, check that the output directory for the error log files (lines 26 and 28) is correctly specified in [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/submit_script_extractBasesMT.sh`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/submit_script_extractBasesMT.sh)  
    b. Second, make sure your email address is correctly specified in `submit_script_extractBasesMT.sh`. On line 31, add the email address where you want to receive alerts about the script starting and finishing.  
    c. Third, make sure the scripts `extractBasesMT` and `run_extractBasesMT.sh` are saved in your scripts folder. `run_extractBasesMT.sh` sets up the Matlab environment and `extractBasesMT` is a link to `/sbia/home/sotirasa/Code/Internal/BLSA-HCMA-Test/extractBasesMT` which is the code for NMF. We do not alter these scripts.  
    d. The scripts [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/Run_NMF_CT.sh`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/Run_NMF_CT.sh) or [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/Run_NMF_Ravens.sh`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/Run_NMF_Ravens.sh) will run NMF. This will call `submit_script_extractBasesMT.sh` to run NMF for multiple component solutions (2-30, evens). To run the script type:  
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
  a. First, make sure that the paths to your mask, list of subject data paths, results directory, and figures directory are correctly specified in [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/calcRecError_CT.m`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/calcRecError_CT.m) or [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/calcRecError_Ravens.m`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/calcRecError_Ravens.m) To run:  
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
The files in `/sbia/sbiasfw/external/matlab/extras/nifti/20130306/` are located in GitHub here: [matlabFiles](https://github.com/PennBBL/pncNMF/tree/master/matlabFiles)
```
calcRecError_CT
```  
OR
```
calcRecError_Ravens
```  
2. The script will run for a few minutes and then the reconstruction error figures will be saved as .png files in the folder: `/cbica/projects/pncNmf/n1396_t1NMF/figures`  
3. Move the figures to chead:  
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
    1. CT: 18 (After consulting with Aris, we chose the 18-component solution based on the reconstruction error figures and on a split-half reproducibility analysis. It is also consistent with [Sotiras et. al 2017](http://www.pnas.org/content/114/13/3527)).  
    2. Ravens: 26 (After consulting with Aris, we chose the 26-component solution based on the reconstruction error figures and on a split-half reproducibility analysis. It is also consistent with [Nassar, Kaczkurkin, et al., 2018](https://academic.oup.com/cercor/advance-article-abstract/doi/10.1093/cercor/bhy091/4980862?redirectedFrom=fulltext)).  

## Format the Output
1. Once you've decided on the ideal component number, use the scripts [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/formatNmfData_CT.m`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/formatNmfData_CT.m) and [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/formatNmfData_Ravens.m`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/formatNmfData_Ravens.m) to convert the .mat output to a .csv file where each column equals one component and each row equals a subject.  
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
  b. Use cbind to combine the bblids and components using the script [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/Add_bblids.R`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/Add_bblids.R)  

3. Copy the .csv files to chead:  
```
scp n1396_Nmf18Bases_CT_bblids.csv username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/subjectData
```  
```
scp n1396_Nmf26Bases_Ravens_bblids.csv username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/subjectData
```  

## Split Half Reproducibility  

1. Split the data set into two equal halves for testing reproducibility.  
   a. Use the script [`/data/jux/BBL/projects/pncNmf/scripts/SplitHalfSample.rmd`](https://github.com/PennBBL/pncNMF/blob/master/SplitHalfSample.rmd) to split the file into train and test subsets that are matched on Overall Psychopathology.  
      NOTE: You will need to run this script in RStudio because it is a .rmd file that will output several histograms.  
      1. Mount the chead drive on your local computer.  
      2. Navigate to `/data/jux/BBL/projects/pncNmf/scripts` in the Mac Finder window.  
      3. Right click (Mac: control+click) on `SplitHalfSample.rmd` and choose Open with RStudio.  
      4. At the top of the script screen, choose Knit -> Knit to Word.  
      5. This will run the script and create a word doc with the code and histograms that can be saved for future reference.  
      6. This script will also create four .csv files:  
         a. 2 lists of bblids for the train and test samples (for input into NMF)  
         b. 2 files with bblids plus demographics for the train and test samples (for checking whether the groups differ in terms of age, sex, etc.)  
         NOTE: This split half command will create slightly different train and test samples every time, so save your results.  
2. Run NMF as usual on the train and test sets separately for the ideal component number only (e.g., 18 for CT or 26 for Ravens). Use the scripts [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/GetFilePaths_train.sh`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/GetFilePaths_train.sh) and [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/GetFilePaths_test.sh`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/GetFilePaths_test.sh) to pull the paths for the train or test datasets. The scripts for running NMF on the CT data are: [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/Run_NMF_CT_train.sh`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/Run_NMF_CT_train.sh) and [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/Run_NMF_CT_test.sh`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/Run_NMF_CT_test.sh) or for Ravens data: [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/Run_NMF_Ravens_train.sh`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/Run_NMF_Ravens_train.sh) and [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/Run_NMF_Ravens_test.sh`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/Run_NMF_Ravens_test.sh)
3. Calculate the reproducibility between the train and test sets.  
   a. First, check that the figure paths and names are specified correctly in [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/evaluateReproducibility_ct.m`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/evaluateReproducibility_ct.m) or [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/evaluateReproducibility_ravens.m`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/evaluateReproducibility_ravens.m)  
   b. Second, the `evaluateReproducibility` script requires the following function scripts be saved in the same folder (you don't need to change anything in these functions): [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/clustering_adjustedRand_fast.m`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/clustering_adjustedRand_fast.m) and [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/Hungarian.m`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/Hungarian.m)  
4. To run:  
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
The files in `/sbia/sbiasfw/external/matlab/extras/nifti/20130306/` are located in GitHub here: [matlabFiles](https://github.com/PennBBL/pncNMF/tree/master/matlabFiles)
```
[meanInner,medianInner,ARI,sortedBasisNum] = evaluateReproducibility_ct('/cbica/projects/pncNmf/n1396_t1NMF/results/CT_train','/cbica/projects/pncNmf/n1396_t1NMF/results/CT_test')
```  
OR
```
[meanInner,medianInner,ARI,sortedBasisNum] = evaluateReproducibility_ravens('/cbica/projects/pncNmf/n1396_t1NMF/results/Ravens_train','/cbica/projects/pncNmf/n1396_t1NMF/results/Ravens_test')
```  
5. This will produce three split-sample reproducibility figures here: `/cbica/projects/pncNmf/n1396_t1NMF/figures`  
   a. Adjusted Rand Index (`AdjustedRandIndex_CT.png` or `AdjustedRandIndex_Ravens.png`)  
   b. Mean Inner Product (`MeanInnerProduct_CT.png` or `MeanInnerProduct_Ravens.png`)  
   c. Median Inner Product (`MedianInnerProduct_CT.png` or `MedianInnerProduct_Ravens.png`)  
6. The main figure to look at is the Adjusted Rand Index (ARI).  
   a. You want to see a high ARI for your chosen cluster solution. The actual ARI numbers for each solution (2-30, evens) are printed out on the command line after the `evaluateReproducibility` script is done running. Take a screen shot of these ARIs for reference later.  
   NOTE: Previously, Aris was using only the average value between matched components to evaluate reproducibility. This has the disadvantage that the values usually decrease as the number of components increases. Thus, his script also now calculates the Adjusted Rand Index between clustering results obtained from the NMF components (he derives a hard clustering solution by using a winner takes all strategy). This index is adjusted for the chance grouping of elements, thus being insensitive to the number of components used.  

## Apply CT NMF Weights to the Jacobian or Ravens Images  
For slightly modified steps for the new Jacobian images, see the next [section](https://github.com/PennBBL/pncT1NMF_n1601/wiki/pncT1NMF_n1601#apply-ct-nmf-weights-to-the-new-jacobian-images).  
1. On chead, use the script [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/ResliceDownsampleSmooth_Jacobian.sh`](https://github.com/PennBBL/pncNMF/blob/master/ResliceDownsampleSmooth_Jacobian.sh) which will:  
   a. Reslice the Jacobian images to 2mm isotropic with antsapplytransforms (this also downsamples the images to 2mm)  
   b. Smooth the images (2mm FWHM) using fslmaths  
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
5. Get a list of the file paths using the script [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/GetFilePaths_jacobian.sh`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/GetFilePaths_jacobian.sh) on CBICA.  
   a. Make sure the bblids are in the same order as the CT NMF results.  
6. Apply the NMF weights to the images using the function [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/calculateComponentWeightedAverageNIFTI.m`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/calculateComponentWeightedAverageNIFTI.m) This function requires:  
   a. `dataList` = a list of paths to the images you want to weight (e.g., Jacobian or Ravens),  
   b. `resultsDir` = the directory for the CT NMF results, and  
   c. `numBases` = the CT NMF component solution number of interest (e.g., 18)  
Call the function in this format: `calculateComponentWeightedAverageNIFTI(dataList,resultsDir,numBases)`  
NOTE: This function uses a generic output name (`cmpWeightedAverageNumBases_18.csv`). If running more than once with different input images (Jacobian and Ravens), be sure to change the output file name before running again so the prior output does not get overwritten.  
```
cd /cbica/projects/pncNmf/n1396_t1NMF/scripts
```  
```
matlab -nodesktop
```  
```
addpath('/sbia/sbiasfw/external/matlab/extras/nifti/20130306/')
```  
The files in `/sbia/sbiasfw/external/matlab/extras/nifti/20130306/` are located in GitHub here: [matlabFiles](https://github.com/PennBBL/pncNMF/tree/master/matlabFiles)  
This example will apply the CT weights to the Jacobian images:  
```
calculateComponentWeightedAverageNIFTI('/cbica/projects/pncNmf/n1396_t1NMF/subjectData/n1396_JacobianPaths.csv','/cbica/projects/pncNmf/n1396_t1NMF/results/CT/',18)
```  
This example will apply the CT weights to the Raven images:  
```
calculateComponentWeightedAverageNIFTI('/cbica/projects/pncNmf/n1396_t1NMF/subjectData/n1396_RavensPaths.csv','/cbica/projects/pncNmf/n1396_t1NMF/results/CT/',18)
```  
7. The output will be saved here: `/cbica/projects/pncNmf/n1396_t1NMF/results/CT/NumBases18/cmpWeightedAverageNumBases_18.csv`  
8. Copy the output back to chead  
```
scp -r cmpWeightedAverageNumBases_18_ravens.csv username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/subjectData/
```  
9. Merge the datafile with the subject-level data of interest (see script [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/ExampleDataPrep.R`](https://github.com/PennBBL/pncNMF/blob/master/ExampleDataPrep.R) for example code).    
   a. Load the output `cmpWeightedAverageNumBases_18_ravens.csv` in R.  
   b. Shorten the first variable (full path) to scanid only.  
   c. Rename the variables.  
   d. Make the new variables numeric.  
   e. Merge with the subject level data and save.  

## Apply CT NMF Weights to the New Jacobian Images  
1. On chead, use the script [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/NewJacobianFilenames.sh`]() which will save a text file of the file names of the new Jacobian images.  
2. Zip the files  
```
cd /data/joy/BBL/studies/pnc/processedData/structural/scaledJacobians  
```  
```
tar -cvf n1396_NewJacobians.tar.gz -T /data/jux/BBL/projects/pncNmf/subjectData/n1396_NewJacobianFilenames.csv  
```  
3. Copy the files to CBICA
```
scp -r username@chead.uphs.upenn.edu:/data/joy/BBL/studies/pnc/processedData/structural/scaledJacobians/n1396_NewJacobians.tar.gz /cbica/projects/pncNmf/n1396_t1NMF/images/NewJacobians  
```  
4. Unzip the files, delete the tar.gz file, and check that all 1396 files were copied over
```
tar -xvf n1396_NewJacobians.tar.gz  
```  
```
rm n1396_NewJacobians.tar.gz  
```  
```
ls -1 | wc -l
```  
5. Get a list of the file paths using the script [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/GetFilePaths_newJacobians.sh`]() on CBICA.  
   a. Make sure the bblids are in the same order as the CT NMF results.  
6. Apply the NMF weights to the images using the function [`/cbica/projects/pncNmf/n1396_t1NMF/scripts/calculateComponentWeightedAverageNIFTI.m`](https://github.com/PennBBL/pncNMF/blob/master/cbicaFiles/calculateComponentWeightedAverageNIFTI.m) This function requires:  
   a. `dataList` = a list of paths to the images you want to weight (e.g., new Jacobian),  
   b. `resultsDir` = the directory for the CT NMF results, and  
   c. `numBases` = the CT NMF component solution number of interest (e.g., 18)  
Call the function in this format: `calculateComponentWeightedAverageNIFTI(dataList,resultsDir,numBases)`  
NOTE: This function uses a generic output name (`cmpWeightedAverageNumBases_18.csv`). If running more than once with different input images (Jacobian and Ravens), be sure to change the output file name before running again so the prior output does not get overwritten.  
```
cd /cbica/projects/pncNmf/n1396_t1NMF/scripts
```  
```
matlab -nodesktop
```  
```
addpath('/sbia/sbiasfw/external/matlab/extras/nifti/20130306/')
```  
The files in `/sbia/sbiasfw/external/matlab/extras/nifti/20130306/` are located in GitHub here: [matlabFiles](https://github.com/PennBBL/pncNMF/tree/master/matlabFiles)  
This example will apply the CT weights to the new Jacobian images:  
```
calculateComponentWeightedAverageNIFTI('/cbica/projects/pncNmf/n1396_t1NMF/subjectData/n1396_NewJacobianPaths.csv','/cbica/projects/pncNmf/n1396_t1NMF/results/CT/',18)
```  
7. The output will be saved here: `/cbica/projects/pncNmf/n1396_t1NMF/results/CT/NumBases18/cmpWeightedAverageNumBases_18.csv`  
8. Append "_newJacobian" to the filename and copy the output back to chead  
```
scp -r cmpWeightedAverageNumBases_18_newJacobian.csv username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/subjectData/
```  
9. Merge the datafile with the subject-level data of interest (see script [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/ExampleDataPrep.R`](https://github.com/PennBBL/pncNMF/blob/master/ExampleDataPrep.R) for example code).    
   a. Load the output `cmpWeightedAverageNumBases_18_newJacobian.csv` in R.  
   b. Shorten the first variable (full path) to scanid only.  
   c. Rename the variables.  
   d. Make the new variables numeric.  
   e. Merge with the subject level data and save.  

## Make Publication Quality Images in Caret  
To generate brain images using Caret (a free, open-source, software package for structural and functional visualization of the cerebral and cerebellar cortex).  
1. Zip the NMF component files  
```
ssh username@cbica-cluster.uphs.upenn.edu
```  
```
sudo -u pncnmf sudosh
```  
```
cd /cbica/projects/pncNmf/n1396_t1NMF/results/CT/NumBases18/OPNMF/niiImg
```  
```
tar -cvf NMF18components_CT.tar.gz Basis_*
```  
```
cd /cbica/projects/pncNmf/n1396_t1NMF/results/Ravens/NumBases26/OPNMF/niiImg
```  
```
tar -cvf NMF26components_Ravens.tar.gz Basis_*  
```  
2. Copy the files to chead  
```
scp -r NMF18components_CT.tar.gz username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/results/CT
```  
```
scp -r NMF26components_Ravens.tar.gz username@chead.uphs.upenn.edu:/data/jux/BBL/projects/pncNmf/results/Ravens
```  
3. Go to the folder on chead, unzip the files, and remove the tar file  
```
cd /data/joy/BBL/projects/pncNmf/results/CT
```  
```
tar -xvf NMF18components_CT.tar.gz
```  
```
rm NMF18components_CT.tar.gz
```  
```
cd /data/joy/BBL/projects/pncNmf/results/Ravens
```  
```
tar -xvf NMF26components_Ravens.tar.gz
```  
```
rm NMF26components_Ravens.tar.gz
```  
4. Look at the results
```
cd /data/jux/BBL/projects/pncNmf/results/CT
```  
```
fslview /data/jux/BBL/studies/pnc/template/pnc_template_brain_2mm.nii.gz $(for i in {1..18}; do echo `ls Basis_${i}.nii ` -b 0.004,0.04 -l Hot ; done) &
```  
```
cd /data/jux/BBL/projects/pncNmf/results/Ravens
```  
```
fslview /data/jux/BBL/studies/pnc/template/pnc_template_brain_2mm.nii.gz $(for i in {1..26}; do echo `ls Basis_${i}.nii ` -b 0.004,0.04 -l Hot ; done) &
```  
5. Warp your NMF component .nii files into MNI space for caret:  
   a. Use the scripts [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/WarpEachToMNI_CT.sh`](https://github.com/PennBBL/pncNMF/blob/master/WarpEachToMNI_CT.sh) and [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/WarpEachToMNI_Ravens.sh`](https://github.com/PennBBL/pncNMF/blob/master/WarpEachToMNI_Ravens.sh)  
6. Use sftp to download the MNI space files to the local computer (the files will be in Machintosh HD/Users/username or look for them in "All My Files").  
```
sftp username@chead.uphs.upenn.edu
```  
```
get /data/jux/BBL/projects/pncNmf/results/CT/EachComponentWarpedToMNI/CT_NMF*
```  
```
get /data/jux/BBL/projects/pncNmf/results/Ravens/EachComponentWarpedToMNI/Ravens_NMF*
```  
7. Load the files in Caret as described in the [Caret Images tutorial](https://github.com/PennBBL/tutorials/wiki/Caret-Images)  

## Make a Single Figure with Multiple NMF Components  

1. Threshold and binarize each image using the scripts [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/ThresholdBinarizeCtNMF.sh`](https://github.com/PennBBL/pncNMF/blob/master/ThresholdBinarizeCtNMF.sh) and [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/ThresholdBinarizeRavensNMF.sh`](https://github.com/PennBBL/pncNMF/blob/master/ThresholdBinarizeRavensNMF.sh) These scripts will:  
   a. Threshold each `Basis_*.nii` image output from the NMF analyses at .004 (this threshold value was recommended by Aris).  
   b. Binarize these thresholded images and save separately.  
   c. Thresholding and binarizing have to be done separately because we need both thresholded only images and thresholded/binarized images.  
```
mkdir /data/jux/BBL/projects/pncNmf/results/CT/Threshold004
```  
```
mkdir /data/jux/BBL/projects/pncNmf/results/CT/Threshold004Bin
```  
```
./ThresholdBinarizeCtNMF.sh  
```  
OR  
```
mkdir /data/jux/BBL/projects/pncNmf/results/Ravens/Threshold004
```  
```
mkdir /data/jux/BBL/projects/pncNmf/results/Ravens/Threshold004Bin
```  
```
./ThresholdBinarizeRavensNMF.sh
```  
2. Use the matlab function: [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/returnNumberOfNeighboorhoods.m`](https://github.com/PennBBL/pncNMF/blob/master/returnNumberOfNeighboorhoods.m) to remove small clusters.  
   a. The input needs to be the thresholded (.004) and binarized images from `/Threshold004Bin`.  
   b. You may have to try several different thresholds to make sure it is not cutting out the main clusters (200, 300, and 400 are reasonable to try).  
     NOTE: 400 was used for [Pehlivanova et al., 2018](http://www.jneurosci.org/content/early/2018/02/12/JNEUROSCI.2200-17.2018) and [Nassar, Kaczkurkin et al., 2018](https://academic.oup.com/cercor/advance-article-abstract/doi/10.1093/cercor/bhy091/4980862?redirectedFrom=fulltext).  
   c. This produces a binary mask with the remaining clusters.  
   d. First, copy the function `returnNumberOfNeighboorhoods.m` from `scripts/` to your results folder `/Threshold004Bin`  
```
cp /data/jux/BBL/projects/pncNmf/scripts/pncNmf/returnNumberOfNeighboorhoods.m /data/jux/BBL/projects/pncNmf/results/CT/Threshold004Bin
```  
To run:  
```
cd /data/jux/BBL/projects/pncNmf/results/CT/Threshold004Bin
```  
```
matlab -nodisplay -nojvm -r "returnNumberOfNeighboorhoods('Basis_1_thr004Bin.nii.gz', 400); exit;"
```  
Repeat for all 18 components (Basis_1, Basis_2, etc.). Then make a new directory and move the images into it.  
```
mkdir /data/jux/BBL/projects/pncNmf/results/CT/NeighborThresh400
```  
```
mv *_thr004Bin_NeighborThr400.nii.gz /data/jux/BBL/projects/pncNmf/results/CT/NeighborThresh400
```  
3. Mask the thresholded (.004) images by the masks you just created using the scripts [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/MaskByNeighborThr400_ct.sh`](https://github.com/PennBBL/pncNMF/blob/master/MaskByNeighborThr400_ct.sh) and [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/MaskByNeighborThr400_ravens.sh`](https://github.com/PennBBL/pncNMF/blob/master/MaskByNeighborThr400_ravens.sh)  
```
mkdir /data/jux/BBL/projects/pncNmf/results/CT/MaskedByNeighborThresh400
```  
```
./MaskByNeighborThr400_ct.sh
```  
```
mkdir /data/jux/BBL/projects/pncNmf/results/Ravens/MaskedByNeighborThresh400
```  
```
./MaskByNeighborThr400_ravens.sh
```  
4. Warp the masked image into 2mm MNI space for loading in caret using the scripts [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/WarpThr400ToMNI_ct.sh`](https://github.com/PennBBL/pncNMF/blob/master/WarpThr400ToMNI_ct.sh) and [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/WarpThr400ToMNI_ravens.sh`](https://github.com/PennBBL/pncNMF/blob/master/WarpThr400ToMNI_ravens.sh)  
```
mkdir /data/jux/BBL/projects/pncNmf/results/CT/MaskedByNeighborThresh400_WarpedToMNI
```  
```
./WarpThr400ToMNI_ct.sh
```  
```
mkdir /data/jux/BBL/projects/pncNmf/results/Ravens/MaskedByNeighborThresh400_WarpedToMNI
```  
```
./WarpThr400ToMNI_ravens.sh
```  
5. Merge all NMF component images into a single 4D image  
   NOTE: If you do not have the -1v flag for ls, the images will be merged in the order they are found in the results folder (10, 11, 12, ..., 19, 1, 20, 21, etc.) which is out of order.  
```
fslmerge -t /data/jux/BBL/projects/pncNmf/results/CT/n1396_18CtNmfComponentsMerged.nii.gz $(ls -1v /data/jux/BBL/projects/pncNmf/results/CT/MaskedByNeighborThresh400_WarpedToMNI/Basis_*_thr004_maskedByNeighborThr400_2mmMNI.nii.gz)
```  
```
fslmerge -t /data/jux/BBL/projects/pncNmf/results/Ravens/n1396_26RavensNmfComponentsMerged.nii.gz $(ls -1v /data/jux/BBL/projects/pncNmf/results/Ravens/MaskedByNeighborThresh400_WarpedToMNI/Basis_*_thr004_maskedByNeighborThr400_2mmMNI.nii.gz)
```  
6. Confirm that components are in the 4D image (Note: If you overlay on a template brain, then you will only see the first component)  
   a. Click on the "Movie Mode" button to cycle through all components  
      NOTE: Each volume = 1 component (they are listed as 0-25, not 1-26 in fslview but this does not affect the `CompositeNmfBrainImage.R` script).  
```
fslview /data/jux/BBL/projects/pncNmf/results/CT/n1396_18CtNmfComponentsMerged.nii.gz
```  
```
fslview /data/jux/BBL/projects/pncNmf/results/Ravens/n1396_26RavensNmfComponentsMerged.nii.gz
```  
7. Warp and binarize the mask using the script [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/WarpBinMask.sh`](https://github.com/PennBBL/pncNMF/blob/master/WarpBinMask.sh)  
```
./WarpBinMask.sh
```  
8. Use the script [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/CompositeCtNmfBrainImage.R`](https://github.com/PennBBL/pncNMF/blob/master/CompositeCtNmfBrainImage.R) or [`/data/jux/BBL/projects/pncNmf/scripts/pncNmf/CompositeRavensNmfBrainImage.R`](https://github.com/PennBBL/pncNMF/blob/master/CompositeRavensNmfBrainImage.R) to assign a p-value or t-value to each component for loading into caret.  
   NOTE: You will need to run a lm or gam model to see which NMF components you want to plot.    
9. Look at the output  
```
cd /data/jux/BBL/projects/pncNmf/tablesFigures/CT
```  
OR  
```
cd /data/jux/BBL/projects/pncNmf/tablesFigures/Ravens
```  
All components:  
```
fslview /share/apps/fsl/5.0.8/data/standard/MNI152_T1_2mm_brain.nii.gz CtNmf18Components.nii.gz -l Random-Rainbow &
```  
```
fslview /share/apps/fsl/5.0.8/data/standard/MNI152_T1_2mm_brain.nii.gz RavensNmf26Components.nii.gz -l Random-Rainbow &
```  
Only the components that survive FDR correction:  
```
fslview /share/apps/fsl/5.0.8/data/standard/MNI152_T1_2mm_brain.nii.gz CtNmfSignificantComponents.nii.gz -b 2,4.5 -l Red-Yellow &
```  
```
fslview /share/apps/fsl/5.0.8/data/standard/MNI152_T1_2mm_brain.nii.gz RavensNmfSignificantComponents.nii.gz -b 2,4.5 -l Red-Yellow &
```  
10. Use sftp to download the composite image to the local computer (the files will be in `Machintosh HD/Users/{username}` or look for it in "All My Files").  
```
sftp username@chead.uphs.upenn.edu
```  
```
get /data/jux/BBL/projects/pncNmf/tablesFigures/CtNmfSignificantComponents.nii.gz
```  
```
get /data/jux/BBL/projects/pncNmf/tablesFigures/RavensNmfSignificantComponents.nii.gz
```  
11. Load the file `CtNmfSignificantComponents.nii.gz` or `RavensNmfSignificantComponents.nii.gz` in Caret as described in the [Caret Images tutorial](https://github.com/PennBBL/tutorials/wiki/Caret-Images) Use the same settings in Caret, except:  
    a. Make Pos Min/Max = 2 and 4.0 (or whatever your t-value range is)  
    b. Display mode = Positive  
