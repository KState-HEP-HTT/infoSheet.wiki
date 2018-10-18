# Directions for running the entire E-Tau analysis chain
## FSA Ntuples to Skimmed Ntuples
The [ETau_Skimmer](https://github.com/KState-HEP-HTT/ETau_Skimmer) repository holds the code for creating skimmed ntuples. Almost all of the selection is done at this level and the recoil corrections are applied here. To compile the skimmer, cd to the `ROOT` directory and do
```
scram b -j 8
```
Once compiled, go to the `scripts` directory to submit jobs for condor to process. `Skimminate.py` can be used to skim a single sample, but it is recommended to use `metaSubmitter.py` to submit jobs in batches based on the job type. Jobs are split into 4 categories: `sig, bkg, data, embed`. To skim all signal samples and store in the directory `/hdfs/store/user/<you>/skimOuputDirectory`
```
python metaSubmitter.py -p skimOutputDirectory -j sig
```
This will submit the jobs to condor and store the output when finished. Output logs are available in the /nfs_scratch area.

## Skimmed Ntuples to SVFitted Ntuples
Once all samples have been skimmed, they can be SVFitted using code in the [SubmitSVFit](https://github.com/KState-HEP-HTT/SubmitSVFit) repository. Compile the SVFit code from the root of the repository with
```
scram b -j 8
```
Then, navigate to the `test` directory where single jobs can be submitted with `svFitSubmitter.py`. It is recommended to use `metaSubmitter.py` in order to submit all files in a given directory for SVFittting. To run SVFit on all skimmed ntuples from the previous step
```
python metaSubmitter.py -d /hdfs/store/user/<you>/skimOuputDirectory/ -p svFitOutputDirectory
```
When condor finishes with the SVFitting, the output will be store in `/hdfs/store/user/<you>/svFitOutputDirectory`

## SVFitted Nutples to MELA'd Ntuples
The MELA code is stored in the repository: [SubmitMELA](https://github.com/KState-HEP-HTT/SubmitMELA). To compile, go to the root directory and use
```
scram b -j 8
```
Navigate to the `test` directory where jobs can be submitted to condor. I recommend hadd'ing all files prior to running MELA to make the output easier to track. Then, submit jobs for MELA
```
python melaSubmitter.py -sd /hdfs/store/user/<you>/svFitOutputDirectory -jn melaOutputDirector
```
Once MELA is run on all input files, they are saved in `/hdfs/store/user/<you>/melaOutputDirector`.

## MELA-d Ntuples to Slim Trees
Once MELA has been run on all ntuples, they can be analyzed. The repository [SMHTT_Analyzers](https://github.com/KState-HEP-HTT/SMHTT_Analyzers) contains an analyzer for all 3 channels. Only the etau channel is currently up-to-date, though. To compile the etau analyzer, go to the root directory and compile
```
./build plugins/et_analyzer.cc Analyze_et
```
This produces an executable `Analyze_et`. The executable can be used to run on a single file, but it is recommended to use the python scripts `automate_analysis.py` to run on all samples at once. To do this, use
```
python automate_analysis.py -e Analyze_et -s .root -p /hdfs/store/user/<you>/melaOutputDirector -P ETau_13_-svFitOutputDirectory
```
`-P` removes the prefix added by svfit and mela. The analyzer will run on all files in the directory pointed to by `-p` and store the slim trees in `Output/trees`. These trees have only important variables stored along with the weight of each event and branches like `cat_vbf` telling whether the event passed VBF selection. Then, use the `hadder` script to hadd all the files correctly.
```
bash hadder
```
These trees are ready to be fed to the neural network for training or classifying.

## Training a model
The neural network code is all stored in the [NNClassifiers](https://github.com/KState-HEP-HTT/NNClassifiers/tree/totalRefactor) repository in the `totalRefactor` branch. To train the neural network, copy all of the slimmed trees to the `input_files` directory. Then a model can be trained with the following command
```
python train_network.py --var Q2V1 Q2V2 Phi Phi1 costheta1 costheta2 costhetastar -m test --verbose --nhid 7 --signal input_files/VBF125.root --background input_files/ZTT.root
```
The details of this command can be found in the NNClassifiers repository, but this will save a model trained to separate VBF from ZTT. The model can then be used on all slimmed trees to make a classification and store it in the tree.

## Running a model
Within the same directory, there is a script `run_network.py`. This script is used to run a trained network on a given input file. To run on all files in a directory, use the bash script `automate.sh`. Usage is shown below
```
bash automate.sh -i input_files/ -v -m model_params/test.json
```
Again, the details can be found in the source repository. This will store output files in the `output_files` directory. Those files contain the slimmed tree with a new branch `NN_disc`.

## NN'd Ntuples to Templates
The code for creating templates is stored back in the repository [SMHTT_Analyzers](https://github.com/KState-HEP-HTT/SMHTT_Analyzers). To make templates from trees with the `NN_disc` branch, copy the trees to the `Output/trees` directory.  

The variables used for the template, the binning, and the category definitions can be changed `finalTemplate.cc`, but the maker must be recompiled.
The template maker can be compiled using the build script from earlier. In the root directory of SMHTT_analyzer, call the build script as shown below 
```
./build plugins/finalTemplate.cc finalMaker
```
Then use the maker to create a template for limit setting. This template will have 2D distributions in all three categories to be unrolled. Create the template as follows
```
./finalMaker -d Output/trees/NNed_files
```
Now you will have a template stored in `Output/templates`

## Templates to Limits
In order to do the unrolling and run limits, templates must be copied to the `HTTSM2017/shapes/USCMS` directory within the [Combine Harvester](https://github.com/KState-HEP-HTT/CombineHarvester).

Once the files are copied, the unrolling and limit setting can be done with the `ComparisonRecipe.sh` bash script. In the [etau branch](https://github.com/KState-HEP-HTT/CombineHarvester/tree/etauAutoBranch), this script will run the limits using all 3 categories, no systematics, and only ggH+VBF as signal. To run the limits on the template `inputs/hjj_NN.root`, use the following command
```
bash ComparisonRecipe.sh -c et -n hjj_NN_Higgs -y 2016 -i inputs/hjj_NN.root
```
The limits will be run and plots stored in `../../bin/output/hjj_NN_Higgs`

