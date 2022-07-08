# PilotBeams 2021 MC production
## Vertex smearing
- ~**BeamSpotObjects_Realistic25ns_900GeV_2021PilotBeams_v0_mc** ([CondDB link](https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/BeamSpotObjects_Realistic25ns_900GeV_2021PilotBeams_v0_mc) - [PayloadInspector](https://cern.ch/go/9LhK))~ --> discarded because wrong BS (x,y,z) positions
- **BeamSpotObjects_Realistic25ns_900GeV_2021PilotBeams_v1_mc** ([CondDB link](https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/BeamSpotObjects_Realistic25ns_900GeV_2021PilotBeams_v1_mc) - [PayloadInspector](https://cern.ch/go/Gl7G)) 
beamspot for 2021 PilotBeams Run3 MC at 900 GeV, in sync with _Realistic25ns900GeV2021CollisionVtxSmearingParameters_

## Reco BS
- **BeamSpotObjects_Realistic25ns_900GeV_2021PilotBeams_v2_mc** ([CondDB link](https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/BeamSpotObjects_Realistic25ns_900GeV_2021PilotBeams_v2_mc) - [PayloadInspector](https://cern.ch/go/9XPT)) 
BeamSpot as measured on CMSSW_12_2_1 relval (/RelValMinBias_900GeV/CMSSW_12_2_1-TkAlMinBias-122X_mcRun3_2021_realistic_forpp900GeV_v1-v1/ALCARECO) produced with these parameters (https://github.com/cms-sw/cmssw/blob/master/IOMC/EventVertexGenerators/python/VtxSmearedParameters_cfi.py#L647), no tracks/vertices refit, errorscale = 1
```
X0     = 0.113412 +/- 0.000106873 [cm]
Y0     = -0.0403484 +/- 0.000105751 [cm]
Z0     = 0.478886 +/- 0.0673166 [cm]
Sigma Z0     = 6.34421 +/- 0.0475999 [cm]
dxdz         = -4.36579e-05 +/- 1.58942e-05 [radians]
dydz         = 1.45574e-05 +/- 1.57875e-05 [radians]
Beam Width X = 0.014199 +/- 0.000111261 [cm]
Beam Width Y = 0.0144744 +/- 0.000111261 [cm]
```

***

# Run 3 MC production 2022 at 13.6 TeV
## Vertex smearing
- **BeamSpotObjects_Realistic25ns_13p6TeVCollisions_Early2022_v0_mc** ([CondDB link](https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/BeamSpotObjects_Realistic25ns_13p6TeVCollisions_Early2022_v0_mc) - [PayloadInspector](https://cern.ch/go/XlF8))
  - beamspot for 2022 Run3 MC at 13.6 TeV, in sync with _Realistic25ns13p6TeVEarly2022Collision_ (introduced in [PR#38616](https://github.com/cms-sw/cmssw/pull/38616))

