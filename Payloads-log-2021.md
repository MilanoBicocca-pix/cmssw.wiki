# Payloads for 2021 beamline studies
Uploaded two BS payloads for studying the beamline position in 2021 beam test. <br>
More info in [this JIRA ticket](https://docs.google.com/document/d/1w5R39kzRFK_a-OIbNYIsiNlGllaGzFOSZvSFzo4IOsI/edit#).

### pp-like BeamSpot
**BeamSpotObjects_Realistic25ns_900GeV_2021beamline_pplike_v0_mc** ([link to CondDB](https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/BeamSpotObjects_Realistic25ns_900GeV_2021beamline_pplike_v0_mc)) <br>

Parameters for LumiCalc:
 - Normailised transverse emittance = 2.2845e-7 m
 - beta* = 0.28 m
 - crossing angle = 300 urad
 - Beam energy = 450 GeV

that lead to: 
 - Transverse emittance 	ε 	        = 4.762e-10 m
 - Transverse beam spot 	σxytrans 	= 8.165 μm 
 - Longitudinal beam spot 	σzlong 	        = 3.891 cm

File txt used for payload creation:
```
Type 2
X0 0.0107682                                 --> from Mia
Y0 -0.03                                     --> from Mia
Z0 0.035748                                  --> from Mia
sigmaZ0 3.891                                --> from LumiCalc
dxdz -8.4186e-06                             --> from BeamSpotObjects_Realistic25ns_13TeVCollisions_Early2018_v1_mc
dydz 3.91226e-06                             --> from BeamSpotObjects_Realistic25ns_13TeVCollisions_Early2018_v1_mc
BeamWidthX 0.0008165                         --> from LumiCalc
BeamWidthY 0.0008165                         --> from LumiCalc
Cov(0,j) 1.46095e-06 1.19111e-06 0 0 0 0 0   --> from EarlyCollision.txt
Cov(1,j) 1.19111e-06 2.68315e-06 0 0 0 0 0   -->  "
Cov(2,j) 0 0 0.0956254 0 0 0 0               -->  "
Cov(3,j) 0 0 0 0.0632628 0 0 0               -->  "
Cov(4,j) 0 0 0 0 9.46556e-08 7.70979e-08 0   -->  "
Cov(5,j) 0 0 0 0 7.70979e-08 1.66793e-07 0   -->  "
Cov(6,j) 0 0 0 0 0 0 1e-4                    -->  "
EmittanceX 0
EmittanceY 0
BetaStar 0
```

### VdM-like BeamSpot
**BeamSpotObjects_Realistic25ns_900GeV_2021beamline_VdMlike_v0_mc** ([link to CondDB](https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/BeamSpotObjects_Realistic25ns_900GeV_2021beamline_VdMlike_v0_mc)) <br>

Parameters for LumiCalc:
 - Normailised transverse emittance = 1.439e-7 m
 - beta* = 19.0 m
 - crossing angle = 300 urad
 - Beam energy = 450 GeV

that lead to: 
 - Transverse emittance 	ε 	        = 3.000e-10 m 
 - Transverse beam spot 	σxytrans 	= 53.38 μm 
 - Longitudinal beam spot 	σzlong 	        = 5.498 cm

File txt used for payload creation:
```
Type 2
X0 0.0107682                                 --> from Mia
Y0 -0.03                                     --> from Mia
Z0 0.035748                                  --> from Mia
sigmaZ0 5.498                                --> from LumiCalc
dxdz -8.4186e-06                             --> from BeamSpotObjects_Realistic25ns_13TeVCollisions_Early2018_v1_mc
dydz 3.91226e-06                             --> from BeamSpotObjects_Realistic25ns_13TeVCollisions_Early2018_v1_mc
BeamWidthX 0.005338                          --> from LumiCalc
BeamWidthY 0.005338                          --> from LumiCalc
Cov(0,j) 1.46095e-06 1.19111e-06 0 0 0 0 0   --> from EarlyCollision.txt
Cov(1,j) 1.19111e-06 2.68315e-06 0 0 0 0 0   -->  "
Cov(2,j) 0 0 0.0956254 0 0 0 0               -->  "
Cov(3,j) 0 0 0 0.0632628 0 0 0               -->  "
Cov(4,j) 0 0 0 0 9.46556e-08 7.70979e-08 0   -->  "
Cov(5,j) 0 0 0 0 7.70979e-08 1.66793e-07 0   -->  "
Cov(6,j) 0 0 0 0 0 0 1e-4                    -->  "
EmittanceX 0
EmittanceY 0
BetaStar 0
```