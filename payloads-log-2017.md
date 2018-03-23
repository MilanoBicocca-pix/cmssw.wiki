* **BeamSpotObjects_Realistic50ns_13TeVCollisions_Asymptotic2017_v0_mc:**  
BeamSpot as measured on CMSSW_9_0_0_pre6 relval (RelValQCD_Pt_80_120_13/GEN-SIM-RECO/90X_upgrade2017_realistic_v15-v1) produced with these parameters (<https://github.com/cms-sw/cmssw/blob/09c3fce6626f70fd04223e7dacebf0b485f73f54/IOMC/EventVertexGenerators/python/VtxSmearedParameters_cfi.py#L464>)  
no track/vertices refit  

```
    X0     = 0.104818 +/- 1.00084e-05 [cm]  
    Y0     = 0.168704 +/- 9.8185e-06 [cm]  
    Z0     = -1.06192 +/- 0.0566799 [cm]  
    Sigma Z0     = 5.22655 +/- 0.0400787 [cm]  
    dxdz         = 4.13046e-06 +/- 1.88189e-06 [radians]  
    dydz         = 8.58207e-06 +/- 1.84378e-06 [radians]  
    Beam Width X = 0.00136315 +/- 1.27415e-05 [cm]  
    Beam Width Y = 0.00135998 +/- 1.27415e-05 [cm]  
```  
changes in pre6:
1. the update of the pixel alignment due to the reduction of the silicon thickness in the forward region (both Ideal and Realistic scenarios)
2. change in the strip alignment (moving the realistic scenario to the z-expansion free á la Moriond'17)


***

* **BeamSpotObjects_Realistic25ns_13TeVCollisions_Early2017_v0_mc:**  
08/06/2017  
BeamSpot as measured on last lumis of Run 295977, after LHC cogging.  
See https://fiorendi.web.cern.ch/fiorendi/BeamSpot/2017/fill5737/BS_plot_full_by_fill_run2017A_Z.png  
In sync with https://github.com/cms-sw/cmssw/pull/19137/files.

```
    X0           = -0.024755   +/- 0.000122262 [cm]
    Y0           = 0.069233    +/- 0.000124916 [cm]
    Z0           = 0.82054     +/- 0.0910258   [cm]
    sigma Z0     = 3.5         +/- 0.0643641   [cm]
    dxdz         = 0.000228763 +/- 3.19878e-05 [radians]
    dydz         = 1.16803e-05 +/- 3.31167e-05 [radians]
    Beam Width X = 0.0008147   +/- 0.000142893 [cm]
    Beam Width Y = 0.0008147   +/- 0.000142893 [cm]
```

* **BeamSpotObjects_Realistic25ns_13TeVCollisions_Early2017_v1_mc:**  
13/06/2017  
BeamSpot as measured on /RelValMinBias_13/CMSSW_9_2_2-TkAlMinBias-92X_upgrade2017_realistic_v1_withNewBSFromEarly2017Data_earlyBS2017-v1/ALCARECO

```
    X0           = -0.0247936   +/- 5.52947e-06 [cm]
    Y0           = 0.0692861    +/- 5.56032e-06 [cm]
    Z0           = 0.789895     +/- 0.00651763  [cm]
    Sigma Z0     = 3.4978       +/- 0.00460867  [cm]
    dxdz         = -1.28034e-06 +/- 1.54418e-06 [radians]
    dydz         = 5.90377e-08  +/- 1.56975e-06 [radians]
    Beam Width X = 0.000813024  +/- 5.50085e-06 [cm]
    Beam Width Y = 0.000813346  +/- 5.50085e-06 [cm]
```



***
LS by LS beam spot for Length scale calibration: not uploaded to DB but passed to Lumi POG.
  `/afs/cern.ch/user/f/fiorendi/public/beamSpot/BeamSpotObjects_Run297661_LumiBased_v0_offline.db`
***
LS by LS beam spot for VdM Scan in Fill 6016  
Slides available at https://fiorendi.web.cern.ch/fiorendi/BeamSpot/2017/VdM_Fill6013/beamspot_VdM_July2017.pdf. 

*** 
LS by LS beam spot for November ReReco campaign (Run2017B to F, GT = 94X_dataRun2_Rereco17_forBSandGPR_v* *=1,2) uploaded by Arun as **BeamSpotObjects_LumiBased_v3_offline**  
Slides at  
https://fiorendi.web.cern.ch/fiorendi/BeamSpot/2017/ReRecoNov/slides_beamspot_NovReReco.pdf  
https://fiorendi.web.cern.ch/fiorendi/BeamSpot/2017/ReRecoNov/slides_beamspot_NovReReco_2017F.pdf  
On Feb 2 2018, append also for 2017H
****
IOV based beamspot for run 307073 (Run2017H, after ReReco), to be used for relvals.  
**BeamSpotObjects_LumiBased_Run307073_forRelVal_v0**.  
A new tag containing all Run2017H will follow once all the dataset is available.  
****
22/03/2018, **BeamSpotObjects_2017HOnly_LumiBased_v0_offline**  
IOV based beamspot for Run2017H after better alignment conditions were provided.   
See slides [here](https://fiorendi.web.cern.ch/fiorendi/BeamSpot/2017/ReRecoNov/slides_beamspot_NovReReco_2017H_newGT.pdf)