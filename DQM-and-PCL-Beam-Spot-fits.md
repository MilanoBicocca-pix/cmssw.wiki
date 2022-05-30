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
- use this script to extract payloads from tag: https://github.com/cms-sw/cmssw/blob/master/CondTools/BeamSpot/test/BeamSpotOnlineRecordsReader_cfg.py

PCL fits:

```
ssh lxplus@[USERNAME].cern.ch
ls /eos/cms/store/unmerged/tier0_harvest/2022/HPBSFit_Run*.txt
```

- use this script to extract payloads from tag: https://github.com/cms-sw/cmssw/blob/master/CondTools/BeamSpot/test/BeamSpotRcdRead_cfg.py