## How to reproduce the AlCa Beamspot workflow
(following https://twiki.cern.ch/twiki/bin/viewauth/CMS/AlCaDBPCL#How_to_run_the_workflows_myself)

using CMSSW Release CMSSW_7_4_0  

_useful test to:  
1. have access to lumi_by_lumi fit results  
2. check if our configuration (track selection, ...) is compliant with what is run centrally  
3. check if the python code we have to create the IOV performs in the same way as the c++ one that is   used in the PCL_   

### How to reproduce lumi-by-lumi fit results

* `git cms-addpkg Configuration/DataProcessing` and go into `Configuration/DataProcessing/test` directory

* don't need to run again step 1, you can use files from  
/store/express/Tier0_PCLTest_SUPERBUNNIES_vocms047/StreamExpress/ALCARECO/TkAlMinBias-Express-v3/000/207/231/00000/ (you can skim interesting lumi-sections with [skim_cfg.py](https://gist.github.com/sarafiorendi/c83c9229c91196bf2cca#file-skim_cfg-py))

* in order to check the lumi_by_lumi results you only need to run step 2 (_AlcaSkimming_):
  1. obtain cfg file by doing  
    ```
   python RunAlcaSkimming.py --scenario pp --lfn file:youtInputFile.root --global-tag GR_E_V37 --skims PromptCalibProd 
    ```  
    then replace in RunAlcaSkimmingCfg.py  
`process.GlobalTag ... `  
  with
  
    ```
    process.load('Configuration.StandardSequences.FrontierConditions_GlobalTag_condDBv2_cff')
    from Configuration.AlCa.GlobalTag_condDBv2 import GlobalTag
    process.GlobalTag = GlobalTag(process.GlobalTag, 'auto:com10', '')
    ```
  and change the process name by modifying `process = cms.Process("ALCA")` to  `process = cms.Process("ALCAREDO")`
  2. in order to save the .txt file and the ntuples you need to change the corresponding input parameters in `process.alcaBeamSpotProducer`
    1. `WriteAscii = true` will save the txt file
    2. `SaveFitResults = true` will save a TTree containing the BS parameters as extracted from the d0_phi fit
    3. `SaveNtuple = true` will save a TTree containing the parameters of all the tracks considered to perform the d0_phi fit (before any selection is applied) 
    4. `SavePVVertices = true` will save a TTree containing the parameters of all the PV considered to perform the PV fit 
  3. output of this step: PromptCalibProd.root (input file for the next step), and, only if requested, BeamFit.txt (contains the BS result by lumi) and analyze_d0_phi.root (ntuple containing the input track parameters, input PV parameters and d0_phi fit result by lumi (nb. there is no TTree with the BS results from PVFitter))

* a very simple code to produce comparisons between two ntuples (for example the one produced following these instructions and the one produced following [the "local" workflow](https://github.com/MilanoBicocca-pix/cmssw/wiki/how-to-test-bs-results-%28AlCa-and-local%29#how-to-test-the-bs-results-locally-without-running-the-alca-workflow)) can be found [here](https://github.com/MilanoBicocca-pix/cmssw/blob/CMSSW_7_5_X_Minuit2_sara/RecoVertex/BeamSpotProducer/test/plotTree.py)
  1. usage is `python -i plotTree.py`
  2. you should modify the input file names to match your own ones and the TTree name into "fitResults" 


### How to reproduce the IOV definition

* in the AlCa workflow, this is performed by AlcaBeamSpotManager  
(https://github.com/cms-sw/cmssw/blob/CMSSW_7_5_X/Calibration/TkAlCaRecoProducers/src/AlcaBeamSpotManager.cc)
* it can be run in a standalone way in order to have access to interesting information
* `git cms-addpkg Calibration/TkAlCaRecoProducers`
* modify the `Alca_BeamSpot_Harvester.py` file in the `test` folder in order to:
  1. run on the output file of AlcaStep 2 (PromptCalibProd.root) 
  2. use the same GT definition
  3. configure the MessageLogger in order to have the relevant information said in the log file. My messageLogger cfg is  

    ```process.load("FWCore.MessageLogger.MessageLogger_cfi")
       process.MessageLogger = cms.Service("MessageLogger",
       destinations   = cms.untracked.vstring('detailedInfo'),
       detailedInfo   = cms.untracked.PSet(
                        threshold = cms.untracked.string('INFO') 
       ),
       suppressInfo       = cms.untracked.vstring(
                                   'source', 
                                   'CondDBCommon',
                                   'GlobalTag', 
                                   'PoolDBOutputService', 
                                   'edmtome_step', 
                                   'validationpreprodHarvesting',
								   'validationprodHarvesting',   
								   'dqmHarvesting',              
								   'validationHarvesting',       
								   'validationHarvestingFS',     
								   'dqmHarvestingPOG',           
								   'dqmsave_step',               
                                    ),
)
```
  
  4. In `process.PoolDBOutputService`, modify `record = cms.string('BeamSpotObjectsRcd')` to `record = cms.string('BeamSpotObjectsRcdByLumi')` 
  5. Then run Alca_BeamSpot_Harvester.py, this will produce a log file named detailedInfo.log containing the result of the BS fit for each lumisection and the IOV definitions, together with the reason for the "eventual" split between LS. Please note that  
`Weighted BeamSpot will span lumi 500 to 587`  
means that the IOV is [500,586]

* **NB** In the current AlCaManager code there is an inconsistency (bug) when creating a new IOV because of max_lumi limit reached ([link](https://github.com/cms-sw/cmssw/blob/CMSSW_7_5_X/Calibration/TkAlCaRecoProducers/src/AlcaBeamSpotManager.cc#L141)). The lumi_counter is not properly reset to zero after a new IOV has been opened but it is set to 1 ([here](https://github.com/cms-sw/cmssw/blob/CMSSW_7_5_X/Calibration/TkAlCaRecoProducers/src/AlcaBeamSpotManager.cc#L308)), therefore the max_lumi limit is actually 59 (it is "really" 60 only the first time we get into this clause).
In order to fix this, you can just change this line (308) to `if (!docreate) ++countlumi;` 







## How to test the BS results (locally, without running the AlCa workflow)

* Initialize your working area

```
   cmsrel CMSSW_7_4_0
   cd CMSSW_7_4_0/src/
   cmsenv
   git init
   git remote add mib git@github.com:MilanoBicocca-pix/cmssw.git
   git fetch mib
   git config core.sparsecheckout true
   echo RecoVertex/BeamSpotProducer >> .git/info/sparse-checkout
   git checkout -b YOUR_BRANCH_NAME
   git merge mib/CMSSW_7_5_X_Minuit2_sara 
   scramv1 b
```

* modify (if different) the analyze_d0_phi_cfg.py file as in [example](https://gist.github.com/sarafiorendi/ebc37283cd45adaa5604)

  1. I added a TTree in BeamFitter.cc ([link](https://github.com/MilanoBicocca-pix/cmssw/blob/CMSSW_7_5_X_Minuit2_sara/RecoVertex/BeamSpotProducer/src/BeamFitter.cc#L132)) in order to save the combined beamspot results from both fits for each LS

* `cmsRun analyze_d0_phi_cfg.py`
 1. this will produce a root output file (containing the TTree) and a Beamspot.txt file containing the printed results for each LS fit

* in order to test the IOV creation:
  1. `source /cvmfs/cms.cern.ch/crab/crab.csh`
  1. copy in your working area the DCS json file from  
`/afs/cern.ch/cms/CAF/CMSCOMM/COMM_DQM/certification/Collisions12/8TeV/DCSOnly/json_DCSONLY.txt`
  1. modify accordingly this [file](https://gist.github.com/sarafiorendi/7040a491cbb294c65d7d) and run it with `python File.py`
  1. this script will print out the LS-intervals corresponding to the IOV splitting



# Results of the performed checks

See [here](https://github.com/MilanoBicocca-pix/cmssw/wiki/results-of-the-comparison-between-AlCaBeamSpotProducer-and-BeamSpotProducer) for the comparison of the results from the AlCa workflow and the "local" BeamSpotProducer   

See [here](https://github.com/MilanoBicocca-pix/cmssw/wiki/results-of-the-comparison-between-StreamExpress-and-Replay) for the comparison of the StreamExpress and Replay results 