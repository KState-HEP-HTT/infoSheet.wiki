# Directions for running the entire Tau-Tau/Mu-Tau analysis chain
## FSA Ntuples to Skimmed Ntuples
The [SMHTT_skimmersANDanalyzers](https://github.com/KState-HEP-HTT/SMHTT_skimmersANDanalyzers/tree/master/2016SMHTT) repository holds the code for creating skimmed ntuples. Almost all of the selection is done at this level and the recoil corrections are applied here. To compile the skimmer, cd to the `SMHTT_skimmersANDanalyzers/2016SMHTT/tt(or mt)/skim/` directory and do
```
./Make.sh skim_tt.cc
./Make.sh skim_mt.cc
```
Once compiled, copy the output exe file(skim_tt.exe, skim_mt.exe) to your /hdfs area. The actual run is going to be done by condor jobs. The [Condor_standalone](https://github.com/KState-HEP-HTT/Condor_standalone) repository help us submit whole jobs by execution one line. This repository must be cloned in the /nfs_scratch area. Make sure this line points out exe files copied to /hdfs area. https://github.com/KState-HEP-HTT/Condor_standalone/blob/master/prepareScripts.py#L27

This scripts need to be modified for each user. For example, user name, your /hdfs area and your own proxy file name should be used instead of doyeong's. More detail instruction is in [README](https://github.com/KState-HEP-HTT/Condor_standalone/blob/master/README.md). All 2016 FSA Ntuples location is stored in the script. All you need to do is 
```
source quickSubmit.sh <1 for tt, 2 for mt> <output location in hdfs area>
```

## Skimmed Ntuples to SVFitted Ntuples
Once all samples have been skimmed, they can be SVFitted using code in the [SubmitSVFit](https://github.com/KState-HEP-HTT/SubmitSVFit) repository. Compile the SVFit code from the root of the repository with
```
scram b -j 8
```
Then, navigate to the `test` directory where single jobs can be submitted with `svFitSubmitter.py`. It is recommended to use `metaSubmitter.py` in order to submit all files in a given directory for SVFittting. To run SVFit on all skimmed ntuples from the previous step
```
python metaSubmitter.py -d /hdfs/store/user/<you>/skimOuputDirectory/ -es=<0 or 1> -iswj=<0 or 1> -mt=-1 --jobName <svFitJobName>
```
[Condor_standalone](https://github.com/KState-HEP-HTT/Condor_standalone) automatically categorize skims depending on systematics option. There are three categories, ES0_W0, ES1_W0, and ES1_W1. These numbers should match to `-es=<0 or 1> -iswj=<0 or 1>`. When condor finishes with the SVFitting, the output will be store in `/hdfs/store/user/<you>/svFitJobName`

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
