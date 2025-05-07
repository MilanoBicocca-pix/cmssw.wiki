DQM clients fits:

```
ssh lxplus@[USERNAME].cern.ch
ssh -X cmsusr
cd /nfshome0/dqmpro/BeamMonitorDQM
ls -latr
```
- one file per run is produced 
- BeamFitResults for the HLT client, BeamFitResultsOld for the Legacy client
- the files without run number are a copy of the last analysed run files:

```
BeamFitResults.txt
BeamFitResultsOld.txt
BeamFitResultsOld_TkStatus.txt
BeamFitResultsForDIP.txt
```
- use this script to extract payloads from tag: https://github.com/cms-sw/cmssw/blob/master/CondTools/BeamSpot/test/BeamSpotOnlineRecordsReader_cfg.py.  
```
- cmsRun BeamSpotOnlineRecordsReader_cfg.py inputTag=BeamSpotOnlineLegacy inputRecord=BeamSpotOnlineLegacyObjectsRcd startRun=352322 startLumi=1.  
- cmsRun BeamSpotOnlineRecordsReader_cfg.py inputTag=BeamSpotOnlineHLT inputRecord=BeamSpotOnlineHLTObjectsRcd startRun=352322 startLumi=1.  
```

PCL fits:

```
ssh lxplus@[USERNAME].cern.ch
ls /eos/cms/tier0/store/unmerged/tier0_harvest/{year}/HPBSFit_Run*.txt
```

- use this script to extract payloads from tag: https://github.com/cms-sw/cmssw/blob/master/CondTools/BeamSpot/test/BeamSpotRcdRead_cfg.py
- record: BeamSpotObjectsRcd
- tags: BeamSpotObjects_PCL_byLumi_v0_prompt (HP_byLumi) and BeamSpotObjects_LegacyPCL_byLumi_v0_prompt (Legacy_byLumi)