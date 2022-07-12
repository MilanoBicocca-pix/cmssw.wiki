# PilotBeams 2021 MC production (900 GeV)
## Vertex smearing
- ~**BeamSpotObjects_Realistic25ns_900GeV_2021PilotBeams_v0_mc** ([CondDB link](https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/BeamSpotObjects_Realistic25ns_900GeV_2021PilotBeams_v0_mc) - [PayloadInspector](https://cern.ch/go/9LhK))~ --> discarded because wrong BS (x,y,z) positions
- **BeamSpotObjects_Realistic25ns_900GeV_2021PilotBeams_v1_mc** ([CondDB link](https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/BeamSpotObjects_Realistic25ns_900GeV_2021PilotBeams_v1_mc) - [PayloadInspector](https://cern.ch/go/Gl7G)) 
beamspot for 2021 PilotBeams Run3 MC at 900 GeV, in sync with _Realistic25ns900GeV2021CollisionVtxSmearingParameters_

## Reco BS
- **BeamSpotObjects_Realistic25ns_900GeV_2021PilotBeams_v2_mc** ([CondDB link](https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/BeamSpotObjects_Realistic25ns_900GeV_2021PilotBeams_v2_mc) - [PayloadInspector](https://cern.ch/go/9XPT)) 
BeamSpot as measured on CMSSW_12_2_1 relval (`/RelValMinBias_900GeV/CMSSW_12_2_1-TkAlMinBias-122X_mcRun3_2021_realistic_forpp900GeV_v1-v1/ALCARECO`) produced with these parameters (https://github.com/cms-sw/cmssw/blob/master/IOMC/EventVertexGenerators/python/VtxSmearedParameters_cfi.py#L647), no tracks/vertices refit, errorscale = 1
```
X0           = 0.113412 +/- 0.000106873 [cm]
Y0           = -0.0403484 +/- 0.000105751 [cm]
Z0           = 0.478886 +/- 0.0673166 [cm]
Sigma Z0     = 6.34421 +/- 0.0475999 [cm]
dxdz         = -4.36579e-05 +/- 1.58942e-05 [radians]
dydz         = 1.45574e-05 +/- 1.57875e-05 [radians]
Beam Width X = 0.014199 +/- 0.000111261 [cm]
Beam Width Y = 0.0144744 +/- 0.000111261 [cm]
```

***

# Run 3 MC production 2022 (13.6 TeV)
## Vertex smearing
- **BeamSpotObjects_Realistic25ns_13p6TeVCollisions_Early2022_v0_mc** ([CondDB link](https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/BeamSpotObjects_Realistic25ns_13p6TeVCollisions_Early2022_v0_mc) - [PayloadInspector](https://cern.ch/go/XlF8))
  - beamspot for 2022 Run3 MC at 13.6 TeV, in sync with _Realistic25ns13p6TeVEarly2022Collision_ (introduced in [PR#38616](https://github.com/cms-sw/cmssw/pull/38616))

## Reco BS
- **BeamSpotOnlineObjects_Realistic25ns_13p6TeVCollisions_Early2022_v1_mc** ([CondDB link](https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/BeamSpotOnlineObjects_Realistic25ns_13p6TeVCollisions_Early2022_v1_mc) - [PayloadInspector](https://cern.ch/go/Pg9K)) 
BeamSpot as measured on CMSSW_12_4_2 relval (`/RelValMinBias_14TeV/CMSSW_12_4_2-TkAlMinBias-124X_mcRun3_2022_realistic_withNewBSFromEarly2022Data_v1_PDMVRELVALS156-v1/ALCARECO`) produced in (https://its.cern.ch/jira/browse/PDMVRELVALS-156), no tracks/vertices refit, errorscale = 1
```
X0           = 0.191984 +/- 9.68797e-06 [cm]
Y0           = -0.0226749 +/- 9.53041e-06 [cm]
Z0           = 1.18201 +/- 0.0456129 [cm]
Sigma Z0     = 3.76078 +/- 0.0322531 [cm]
dxdz         = 1.63234e-06 +/- 2.43239e-06 [radians]
dydz         = 1.9894e-06 +/- 2.38347e-06 [radians]
Beam Width X = 0.000988853 +/- 1.50165e-05 [cm]
Beam Width Y = 0.000998537 +/- 1.50165e-05 [cm]
```