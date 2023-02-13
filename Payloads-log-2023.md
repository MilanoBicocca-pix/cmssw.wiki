## Run 3 EOY 2022 MC re-production (13.6 TeV)

### Vertex smearing
- **BeamSpotObjects_Realistic25ns_13p6TeVCollisions_EOY2022_v0_mc** ([CondDB link](https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/BeamSpotObjects_Realistic25ns_13p6TeVCollisions_EOY2022_v0_mc) - [PayloadInspector](https://cern.ch/go/BBk6)) <br>
Beamspot for EOY 2022 MC at 13.6 TeV, in sync with the _Realistic25ns13p6TeVEOY2022Collision_ VtxSmearing scenario (introduced in [PR#40662](https://github.com/cms-sw/cmssw/pull/40662))


### Reco BS
```diff
-[To be Updated] with new reco BS obtained from https://its.cern.ch/jira/browse/PDMVRELVALS-186 
```
- **BeamSpotObjects_Realistic25ns_13p6TeVCollisions_Early2022_v3_mc** ([CondDB link](https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/BeamSpotObjects_Realistic25ns_13p6TeVCollisions_Early2022_v3_mc) - [PayloadInspector](https://cern.ch/go/m9hB)) <br>
BeamSpot as measured on CMSSW_12_4_5 relval (`/RelValMinBias_14TeV/CMSSW_12_4_5-TkAlMinBias-124X_mcRun3_2022_realistic_withNewBSFromEarly2022Data_v2_PDMVRELVALS156-v1/ALCARECO`) produced in (https://its.cern.ch/jira/browse/PDMVRELVALS-156), no tracks/vertices refit, errorscale = 1
  - The corresponding BeamSpotOnline tag is: _BeamSpotOnlineObjects_Realistic25ns_13p6TeVCollisions_Early2022_v2_mc_

```
X0           = 0.100659 +/- 9.73655e-06 [cm]
Y0           = -0.0150098 +/- 9.5722e-06 [cm]
Z0           = 1.18492 +/- 0.0448965 [cm]
Sigma Z0     = 3.73181 +/- 0.0317466 [cm]
dxdz         = 6.18063e-06 +/- 2.44744e-06 [radians]
dydz         = -4.12784e-06 +/- 2.40024e-06 [radians]
Beam width X = 0.00097595 +/- 1.49362e-05 [cm]
Beam width Y = 0.00099758 +/- 1.49362e-05 [cm]
```
