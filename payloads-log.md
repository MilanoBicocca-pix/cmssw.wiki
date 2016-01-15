all .txt. files are in  
`/afs/cern.ch/work/f/fiorendi/public/beamspot_payload_dropbox`


***

* **_BeamSpotObjects_0TdNdEtaCollision2015_v0_mc_**:  
_Beamspot as measured in data, run 247324, LS88-311, special dNdEta run, 0 Tesla_  
file: `bs_weighted_results_247324_onePerRun_onFitEvery10LS_forDB.txt`  
no track/vertices refit


***

* **_BeamSpotObjects_Realistic50ns_13TeVCollisions_v0_mc_**:       
_Beamspot as measured in data, fill 3857-3858, 0 Tesla_  
file: `bs_weighted_average_only_last_two_fills_forDB.txt`  
with track/vertices refit:  
TrackerAlignmentErrorRcd: TrackerAlignment_v12_offline  
TrackerSurfaceDeformationRcd: TrackerSurfaceDeformations_v5_offline  
SiPixelTemplateDBObjectRcd: SiPixelTemplateDBObject_0T_2015_v1_hltvalidation  
```
   X0         = 0.060060     +/- 3.6699E-07 [cm]
   Y0         = 0.100070     +/- 3.5689E-07 [cm]
   Z0         = -1.708000    +/- 7.6212E-04 [cm]
   BeamWidthX = 0.004577     +/- 7.4181E-07 [cm]
   BeamWidthY = 0.004495     +/- 7.4181E-07 [cm]
   sigmaZ0    = 4.216622     +/- 5.3890E-04 [cm]
   dxdz       = 1.131091E-04 +/- 7.7572E-08 [rad]
   dydz       = 1.167880E-04 +/- 7.5458E-08 [rad]
```

* **_BeamSpotObjects_Realistic50ns_13TeVCollisions_v1_mc_**:         
_Beamspot as measured on RelValMinBias samples with input Realistic50ns13TeVCollision conditions_  
file: `BeamFit_RelValMinBias_13_realisticBS_Run1_byRun_Run1_forDB.txt`  
no track/vertices refit  
→ wrong vtx smearing in input to the relval sample  
```
   X0         = 0.060364      +/- 1.0213E-05 [cm]
   Y0         = 0.100395      +/- 1.0185E-05 [cm]
   Z0         = -1.651150     +/- 5.3810E-02 [cm]
   BeamWidthX = 0.001389      +/- 2.0698E-05 [cm]
   BeamWidthY = 0.001367      +/- 2.0698E-05 [cm]
   sigmaZ0    = 5.058110      +/- 3.8049E-02 [cm]
   dxdz       = 4.302440E-07  +/- 1.8579E-06 [rad]
   dydz       = -2.619280E-06 +/- 1.8581E-06 [rad]
```

* **_BeamSpotObjects_Realistic50ns_13TeVCollisions_v2_mc_**:  
_Beamspot as measured on RelValMinBias samples with input Realistic50ns13TeVCollision and 74X_mcRun2_startup_realisticBS_v1 conditions_  
file: `BeamFit_RelValMinBias_13_realisticBS_Run1_byRun_refitTracks_forDB.txt`  
with track/vertices refit using 74X_mcRun2_startup_realisticBS_v1  
→ wrong vtx smearing in input to the relval sample  
```
    X0         = 0.060103      +/- 1.0262E-05 [cm]
    Y0         = 0.099611      +/- 1.0234E-05 [cm]
    Z0         = -1.678770     +/- 6.4071E-02 [cm]
    BeamWidthX = 0.001451      +/- 2.6388E-05 [cm]
    BeamWidthY = 0.001447      +/- 2.6388E-05 [cm]
    sigmaZ0    = 5.051440      +/- 4.5305E-02 [cm]
    dxdz       = -4.401290E-06 +/- 1.8668E-06 [rad]
    dydz       = -5.125260E-06 +/- 1.8667E-06 [rad]
```


* **_BeamSpotObjects_Realistic50ns_13TeVCollisions_v3_mc_**:  
made by Marco  
→ use `bs_weighted_average_only_last_two_fills_forDB.txt` and change vtx coordinate to what measured in data + correct pixel coordinate shift  (sigmaZ remains 4.2 )  
```
    X0         = 0.085345     +/- 3.6699E-07 [cm]
    Y0         = 0.169726     +/- 3.5689E-07 [cm]
    Z0         = -1.223323    +/- 7.6212E-04 [cm]
    BeamWidthX = 0.004577     +/- 7.4181E-07 [cm]
    BeamWidthY = 0.004495     +/- 7.4181E-07 [cm]
    sigmaZ0    = 4.216622     +/- 5.3890E-04 [cm]
    dxdz       = 1.131091E-04 +/- 7.7572E-08 [rad]
    dydz       = 1.167880E-04 +/- 7.5458E-08 [rad]
```

* **_BeamSpotObjects_Realistic50ns_13TeVCollisions_v4_mc_**:         
_Beamspot as measured on RelValMinBias samples with fixed input Realistic50ns13TeVCollision conditions_  
file: `BeamFit_RelValMinBias_13_realisticBS_Run1_byRun_refitTracks_BSCorrectmyinputBS_sigmaZ5p3_forDB_modifySigmaZByHand.txt`  
with track/vertices refit using 74X_mcRun2_startup_realisticBS_v1 + beamspot from 
/afs/cern.ch/work/f/fiorendi/private/BeamSpot/CMSSW_7_4_6_patch5/src/RecoVertex/BeamSpotProducer/test/rerun_RelValMinBias_realisticBS_BSCorrect/BeamSpotObjects_Realistic50ns_13TeVCollisions_v3plussigmaZ.db (same as BeamSpotObjects_Realistic50ns_13TeVCollisions_v3_mc but with sigmaZ = 5.3 by hand)

```
    X0         = 0.0853471    +/- 1.00551e-05 [cm]
    Y0         = 0.169289     +/- 1.00342e-05 [cm]
    Z0         = -1.16916     +/- 0.0637425 [cm]
    BeamWidthX = 0.00147057   +/- 2.6746e-05 [cm]
    BeamWidthY = 0.00146177   +/- 2.6746e-05 [cm]
    SigmaZ0    = 5.05144      +/- 0.0453047 [cm]
    dxdz       = -7.07512e-06 +/- 1.88282e-06 [radians]
    dydz       = -5.07565e-06 +/- 1.88007e-06 [radians]
```

* **_BeamSpotObjects_Realistic50ns_13TeVCollisions_v5_mc_**:        
_reco bs as measured on relval with startup scenario and realistic bs position_  
file: `BeamFit_RelValMinBias_13_realisticBS_Run1_byRun_refitTracksWithMCRUN2_74_V8_BSCorrectmyinputBS_sigmaZ5p3_forDB_modifySigmaZByHand.txt`  
with track/vertices refit using MCRUN2_74_V8 + beamspot from 
/afs/cern.ch/work/f/fiorendi/private/BeamSpot/CMSSW_7_4_6_patch5/src/RecoVertex/BeamSpotProducer/test/rerun_RelValMinBias_realisticBS_BSCorrect/BeamSpotObjects_Realistic50ns_13TeVCollisions_v3plussigmaZ.db 
```
   X0         = 0.0856086    +/- 1.00314e-05 [cm]
   Y0         = 0.17007      +/- 1.00097e-05 [cm]
   Z0         = -1.16224     +/- 0.0636152 [cm]
   BeamWidthX = 0.00143753   +/- 2.66793e-05 [cm]
   BeamWidthY = 0.00140719   +/- 2.66793e-05 [cm]
   SigmaZ0    = 5.05144      +/- 0.0453047 [cm]
   dxdz       = -3.25565e-06 +/- 1.87833e-06 [radians]
   dydz       = -1.87337e-06 +/- 1.87561e-06 [radians]
```

***

* **_BeamSpotObjects_Realistic50ns_13TeVCollisions_Asymptotic_v0_mc_**  
_reco bs as measured on relval with asymptotic scenario and realistic bs position_  
file: `BeamFit_RelValProdMinBias_13_NewBSAsym_asymptotic_realisticBS_Run1_forDB.txt`  
no track/vertices refit  
obtained running on the sample  
`/RelValProdMinBias_13_NewBSAsym/CMSSW_7_4_8-74X_mcRun2_asymptotic_realisticBS_forRelVal_v1-v1/GEN-SIM-RECO`


```
   X0         = 0.104823 +/- 9.0745E-06 [cm]
   Y0         = 0.168665 +/- 9.0537E-06 [cm]
   Z0         = -1.073390 +/- 5.2810E-02 [cm]
   BeamWidthX = 0.001456 +/- 1.9967E-05 [cm]
   BeamWidthY = 0.001412 +/- 1.9967E-05 [cm]
   sigmaZ0    = 5.079360 +/- 3.7342E-02 [cm]
   dxdz       = -4.208680E-06 +/- 1.6919E-06 [rad]
   dydz       = -7.242290E-07 +/- 1.6895E-06 [rad]
```


***

* **_BeamSpotObjects_Realistic50ns_13TeVCollisions_Startup_v0_mc_**  
_reco bs as measured on relval with startup scenario and realistic bs position_  
file: 
`BeamFit_RelValProdMinBias_13_NewBSStart_startup_realisticBS_Run1_forDB.txt`  
no track/vertices refit    
obtained running on the sample  
`/RelValProdMinBias_13_NewBSStart/CMSSW_7_4_8-74X_mcRun2_startup_realisticBS_forRelVal_v1_fix1-v1/GEN-SIM-RECO`

```
   X0         = 0.104831     +/- 9.23071e-06 [cm]
   Y0         = 0.168232     +/- 9.22225e-06 [cm]
   Z0         = -0.905314    +/- 0.0697397 [cm]
   BeamWidthX = 0.00138898   +/- 2.56696e-05 [cm]
   BeamWidthY = 0.00141364   +/- 2.56696e-05 [cm]
   SigmaZ0    = 4.98529      +/- 0.0493133 [cm]
   dxdz       = -5.88323e-06 +/- 1.72657e-06 [radians]
   dydz       = -5.56925e-06 +/- 1.72903e-06 [radians]
```





***

***

***

* append the reco beamspot as measured on Run2015ABCD using the latest alignment conditions as of October 6 to 
**BeamSpotObjects_2009_LumiBased_SigmaZ_v28_offline**  
all the infos and txt files are collected in  
/afs/cern.ch/work/f/fiorendi/public/beamspot_payload_dropbox/Run2015ABCD


* append the reco beamspot as measured on Run2015BCD using the latest alignment conditions as of December 2015 to 
**BeamSpotObjects_2015_LumiBased_v0_offline**  
tracker alignment as in 74X_dataRun2_Candidate_2015_11_18_10_38_33  
all the infos and txt files are collected in    
XXXX

* new tag for reco beamspot as measured on Run2015ABCD using the latest alignment conditions as of December 2015 for 3.8T and new conditions for 0T runs (74X_dataRun2_EOY_Candidate_v0 with tracker alignment record overridden by  TrackerAlignment_v14_0T_offline)     
**BeamSpotObjects_2015_LumiBased_v1_offline**  
all the payloads are collected in    
/afs/cern.ch/work/f/fiorendi/public/beamspot_EOY/2015ABCD_3p8T74X_dataRun2_Candidate_2015_11_18_10_38_33_0TTrackerAlignment_v14_0T_offline
