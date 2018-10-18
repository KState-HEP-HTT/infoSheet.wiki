## NN-ed Ntuples to Templates
Once you have run the trained neural network on all of the slim trees, the trees need to be put into a place where the template maker in [SMHTT_Analyzers](https://github.com/KState-HEP-HTT/SMHTT_Analyzers/blob/master/plugins/finalTemplate.cc) can find them. 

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

