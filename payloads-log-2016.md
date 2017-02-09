***

* **_BeamSpotObjects_Realistic25ns_13TeV2016Collisions_v0_mc_**:  
_Beamspot as measured in data, averaging over fills 4895 - 4935, correcting for pixel barycenter_  
file: `/afs/cern.ch/work/f/fiorendi/private/BeamSpot/2016/CMSSW_8_0_7/src/RecoVertex/BeamSpotProducer/test/BSParameters_average4895_4935/BeamSpotParameters_Realistic25ns_13TeV2016Collisions_v0_mc.txt`  
no track/vertices refit

```
  X0           = 0.09163     +/- 4.95751e-07  [cm]
  Y0           = 0.16955     +/- 4.92332e-07  [cm]
  Z0           = 0.9315      +/- 0.000411022  [cm]
  Sigma Z0     = 3.65        +/- 0.000290636  [cm]
  dxdz         = 0.00014579  +/- 1.34678e-07  [radians]
  dydz         = 1.16113e-05 +/- 1.33873e-07  [radians]
  Beam Width X = 0.00123934  +/- 5.06138e-07  [cm]
  Beam Width Y = 0.00104985  +/- 5.06138e-07  [cm]
```

***

* **_BeamSpotObjects_Realistic25ns_13TeV2016Collisions_v1_mc_**:  
_beamspot as measured on 8_0_10_patch1 relval (CMSSW_8_0_10_patch1-TkAlMinBias-80X_mcRun2_asymptotic_RealisticBS_25ns_13TeV2016_v0_mc_realisticBS2016-v1)_  
file:   `/afs/cern.ch/work/f/fiorendi/private/BeamSpot/2016/CMSSW_8_0_10/src/RecoVertex/BeamSpotProducer/test/BSParameters_RelVal8_0_10_patch1-TkAlMinBias-80X_mcRun2_asymptotic_RealisticBS/result_BeamFit_Run1.txt`    
no track/vertices refit  

```
  X0           = 0.0916459    +/- 2.13459e-05 [cm]    
  Y0           = 0.169537     +/- 2.13226e-05 [cm]      
  Z0           = 0.881893     +/- 0.0425112   [cm]    
  Sigma Z0     = 3.62393      +/- 0.0300599   [cm]  
  dxdz         = -5.96967e-06 +/- 5.64408e-06 [radians]  
  dydz         = 4.71756e-06  +/- 5.65248e-06 [radians]  
  Beam Width X = 0.00108337   +/- 2.90419e-05 [cm]  
  Beam Width Y = 0.00103879   +/- 2.90419e-05 [cm]  
```

***

* **_BeamSpot_Realistic100ns13TeVCollisionBetaStar90m_v0_mc_**:  
_average beamspot value measured on data taken with beta star = 90m and 700 bunches (Fills 4499-4511), correcting for pixel barycenter_  
file:   `/afs/cern.ch/work/f/fiorendi/private/BeamSpot/CMSSW_7_4_15_patch1/src/RecoVertex/BeamSpotProducer/python/workflow/test/evalBSForFSQ/payload_700bunches/bs_weighted_results_from2592362to259431_forPayload.txt`      

```
  X0                  = 0.11000 +/- 8.7830E-06 [cm]
  Y0                  = 0.30844 +/- 8.7161E-06 [cm]
  Z0                  = 0.69690 +/- 4.2540E-03 [cm]
  BeamWidthX          = 0.013387 +/- 9.3532E-06 [cm]
  BeamWidthY          = 0.012804 +/- 9.3532E-06 [cm]
  sigmaZ              = 4.929908 +/- 3.0080E-03 [cm]
  dxdz                = 1.712437E-04 +/- 1.7482E-06 [rad]
  dydz                = 4.964111E-05 +/- 1.7360E-06 [rad]
```

paired to PR from Marco, https://github.com/cms-sw/cmssw/pull/15450  

***

* **_BeamSpot_Realistic100ns13TeVCollisionBetaStar90mLowBunches_v0_mc_**:  
_average beamspot value measured on data taken with beta star = 90m and 700 bunches (Fills 4499-4511), correcting for pixel barycenter_  
file:   `/afs/cern.ch/work/f/fiorendi/private/BeamSpot/CMSSW_7_4_15_patch1/src/RecoVertex/BeamSpotProducer/python/workflow/test/evalBSForFSQ/payload_Lowbunches/bs_weighted_results_from259152to259208_forPayload.txt`      

```
  X0                 = 0.10658   +/- 2.0144E-05 [cm]
  Y0                 = 0.31204   +/- 1.9961E-05 [cm] 
  Z0                 = 0.735506  +/- 1.2808E-02 [cm]
  BeamWidthX         = 0.009990  +/- 2.1277E-05 [cm]
  BeamWidthY         = 0.008480  +/- 2.1277E-05 [cm]
  sigmaZ0            = 5.241305  +/- 9.0563E-03 [cm]
  dxdz               = 1.733863E-04 +/- 3.7843E-06 [rad]
  dydz               = 3.618937E-05 +/- 3.7468E-06 [rad]
```

paired to PR from Marco, https://github.com/cms-sw/cmssw/pull/15450  



***

* **_BeamSpotObjects_Realistic50ns_13TeVCollisions_Asymptotic_v1_mc_**:  
_beamspot as measured on RelValTTbar 80X_mcRun2_asymptotic_2016_TrancheIV_v0 in CMSSW_8_0_16 refitting tracks with pixel centroid as in TrackerAlignment_Asymptotic_Run2016_v1_mc_TPBCentred_  
TrackerAlignment_Asymptotic_Run2016_v1_mc_TPBCentred from Marco sqlite /afs/cern.ch/user/m/musich/public/forBSteam/TrackerAlignment_Asymptotic_Run2016_v1_mc_TPBCentred.db  
MC sample: /RelValTTbar_13/CMSSW_8_0_16-PU25ns_80X_mcRun2_asymptotic_2016_TrancheIV_v0_gs7120p2_Tranch4GT-v1/GEN-SIM-RECO  
file:   `/afs/cern.ch/work/f/fiorendi/private/BeamSpot/2016/CMSSW_8_0_14/src/RecoVertex/BeamSpotProducer/test/payloadMC_on80X_mcRun2_asymptotic_2016_TrancheIV_byRic/TrackerAlignment_Asymptotic_Run2016_v1_mc_TPBCentred_forPayload.txt`        

```
  X0            = 0.104794     +/- 7.90517e-06 [cm]
  Y0            = 0.168646     +/- 7.8926e-06  [cm]
  Z0            = -1.00377     +/- 0.0681283   [cm]
  Sigma Z0      = 5.21037      +/- 0.0481739   [cm]
  dxdz          = -2.37757e-06 +/- 1.479e-06   [radians]
  dydz          = -5.82426e-06 +/- 1.47109e-06 [radians]
  Beam width X  = 0.00150333   +/- 1.70814e-05 [cm]
  Beam width Y  = 0.00151842   +/- 1.70814e-05 [cm]
```
***

* **_BeamSpotObjects_Realistic25ns_13TeV2016Collisions_3p5cmSigmaZ_mc_v0_**:  
_beamspot as measured on RelVal  
/RelValMinBias_13/CMSSW_8_0_25-80X_mcRun2_asymptotic_v20_forHgg_BSMeasurement_ExpertOnly-v1/GEN-SIM-RECO in CMSSW_8_0_25_   [done on 20/Jan/2017]
file:   `/afs/cern.ch/work/f/fiorendi/private/BeamSpot/2016/CMSSW_8_0_25/src/RecoVertex/BeamSpotProducer/test/BS_on80X_mcRun2_asymptotic_v20_forHgg_BSMeasurement/`        

```
  X0           = 0.0916301   +/- 8.91726e-06 [cm]
  Y0           = 0.169535    +/- 8.88845e-06 [cm]
  Z0           = 0.88694     +/- 0.0507879   [cm]
  Sigma Z0     = 3.5934      +/- 0.0359124   [cm]
  dxdz         = -6.3822e-07 +/- 2.37073e-06 [radians]
  dydz         = -9.4663e-07 +/- 2.3694e-06  [radians]
  Beam width X = 0.00110251  +/- 2.48468e-05 [cm]
  Beam width Y = 0.00106308  +/- 2.48468e-05 [cm]
```
***
***
* **28/06/2016:** append the reco beamspot as measured on _Run2016B_ using the latest alignment conditions 80X_dataRun2_Prompt_v8_CustomTracker2016B_v1 to **BeamSpotObjects_2015_LumiBased_v1_offline**   
/afs/cern.ch/work/f/fiorendi/public/beamspot_ReRecoJune2016/payload_PromptRecov1_v2    


* **05/08/2016:** append the reco beamspot as measured on _Run2016C_ and _Run2016D_ using the latest alignment conditions 80X_dataRun2_Prompt_ICHEP16_Candidate_2016_07_25_07_52_51 to **BeamSpotObjects_2015_LumiBased_v1_offline**   
/afs/cern.ch/work/f/fiorendi/public/beamspot_ReRecoJuly2016_CD/payload_2016C/  
/afs/cern.ch/work/f/fiorendi/public/beamspot_ReRecoJuly2016_CD/payload_2016D/  


* **15/09/2016:** append the reco beamspot as measured on _Run2016Bv2_ and _Run2016CDEFG_ up to run 280364:821 using the latest alignment conditions 80X_dataRun2_Prompt_v11_customFor2016ReReco to **BeamSpotObjects_2016_LumiBased_v0_offline**   
/afs/cern.ch/work/m/manzoni/public/september2016rereco  
**updated on 20/09**: replacing IoVs from run 280364 (they were incomplete) and adding last three runs of 2016G (280383/4/5). Upload done by Giacomo G.

* **9/2/2017:** new Tag made by Giovanni F. including the BS measurement for Legacy reprocessing **BeamSpotObjects_2016legacy_LumiBased_v1_offline** on top of 80X_dataRun2_2016LegacyRepro_Candidate_v1.  
The tag also contains (in addition to previous reprocessing) 2015 and 2016 VdM scans, reprocessed for LUM POG.
All 2016 txt files are in /afs/cern.ch/work/f/fbrivio/public/BeamSpot/LegacyRepro2016/.
Those for 2015 VdM are in /afs/cern.ch/work/f/fiorendi/public/BeamSpot_2015_VdM