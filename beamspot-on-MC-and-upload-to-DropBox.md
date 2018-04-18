### Table of Contents
1. [Instructions to rerun the beamspot fit on a MC sample:](#par1)
2. [Upload to the database](#par2)


## Instructions to rerun the beamspot fit on a MC sample:<a name="par1"></a>

```
cmsrel CMSSW_X_X_X
cd CMSSW_X_X_X/src
cmsenv
git cms-addpkg RecoVertex/BeamSpotProducer
git remote add mib git@github.com:MilanoBicocca-pix/cmssw.git
git fetch mib
git checkout -b CMSSW_8_0_X_master_dev
git merge mib/CMSSW_8_0_X_master_dev
cd RecoVertex/BeamSpotProducer/
sc
cd test
cmsRun analyze_d0_phi_2016_cfg.py
```

Before running cmsRun, make sure you properly modified the input files and parameters (saveNtuples, ...).  
In order to fit the BS parameters using the whole statistics, set
```
process.d0_phi_analyzer.BSAnalyzerParameters.fitEveryNLumi   = -1  
process.d0_phi_analyzer.BSAnalyzerParameters.resetEveryNLumi = 1
```

  
The location of input data can be found on [https://cmsweb.cern.ch/das/](https://cmsweb.cern.ch/das/).  
(Input data format is something like  
/RelValMinBias_13/CMSSW_7_4_6_patch5-**TkAlMinBias**-74X_mcRun2_startup_realisticBS_Queue-v1/**ALCARECO**
)

NB. The .txt output file is not re-created every time you run the cfg, but the results are appended at the end of the file.
If you run twice the same cfg, make sure not to have duplicate entries in the payload.txt.

(partially old:  
If you have run the BS fit per each LS, and you want to to produce the average beamspot parameters over the entire run, you can use the script RecoVertex/BeamSpotProducer/python/workflow/test/test_workflow.py.  
You should change
* the run number ([here](https://github.com/MilanoBicocca-pix/cmssw/blob/CMSSW_7_4_X_master_dev/RecoVertex/BeamSpotProducer/python/workflow/test/test_workflow.py#L11)): it is 1 in MC
* the input .txt file ([here](https://github.com/MilanoBicocca-pix/cmssw/blob/CMSSW_7_4_X_master_dev/RecoVertex/BeamSpotProducer/python/workflow/test/test_workflow.py#L14))
* comment from line 39 to 57, since this is needed only for data  

)

***

## Upload to the database <a name="par2"></a>

You are now with file named BeamFit_*.txt.
In order to create a .db file to be uploaded to DropBox, open this file and remove the first four lines (i.e. remove:
```
Runnumber 1
BeginTimeOfFit 1970.01.01 00:00:00 GMT 0
EndTimeOfFit 1970.01.01 00:00:00 GMT 0
LumiRange 1 - 90
```

Open the python file write2DB.py and modify the name of the output file ([modify here](https://github.com/MilanoBicocca-pix/cmssw/blob/CMSSW_8_0_X/RecoVertex/BeamSpotProducer/test/write2DB.py#L13)), the name of the input txt file ([modify here](https://github.com/MilanoBicocca-pix/cmssw/blob/CMSSW_8_0_X/RecoVertex/BeamSpotProducer/test/write2DB.py#L41)) and the creation tag ([modify here](https://github.com/MilanoBicocca-pix/cmssw/blob/CMSSW_8_0_X/RecoVertex/BeamSpotProducer/test/write2DB.py#L29))

Now run 
```
cmsRun write2DB.py
```

You will have a .db file in your directory.
To check if the stored values do agree with your previous txt file, you can run the script readDB.py modifying the input file and the tag accordingly.

In order to upload the .db file to dropbox, follow the instructions on 
https://twiki.cern.ch/twiki/bin/view/CMS/ConditionUploader#Usage

The final .txt file should be something like
```
{
    "destinationDatabase": "oracle://cms_orcon_prod/CMS_COND_31X_BEAMSPOT",
    "destinationTags": {
        "BeamSpotObjects_0TdNdEtaCollision2015_v0_mc": {
            "dependencies": {},
            "synchronizeTo": "offline"
        }
    },
    "inputTag": "BeamSpotObjects_0TdNdEtaCollision2015_v0_mc",
    "since": null,
    "userText": "Beamspot as measured in data, run 247324, LS88-311, special dNdEta run, 0 Tesla"
}
```  

Finally, queue your tag to the chosen queue as explained [here](https://twiki.cern.ch/twiki/bin/view/CMS/UserTagsInTheGTProcedure#Current_procedure_during_Run_II)