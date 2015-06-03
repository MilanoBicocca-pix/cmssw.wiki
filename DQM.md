The web page is 

https://cmsweb.cern.ch/dqm/online/

You have to look into:

Service: Offline  
Workspace: Everything  
Folder: AlcaBeamMonitor/Validation and AlcaBeamMonitor/Debug  
Run: choose your favorite one

You should see something like [this](https://fiorendi.web.cern.ch/fiorendi/images_bs/Schermata%202015-06-03%20alle%2016.49.04.pdf)


***

_BeamSpotFit or BeamSpot_: our fit (present only under AlcaBeamMonitor/Debug)

_Primary Vertex_: gaussian fit to the projections of the PV distribution (no correlations)  

_Scalers_: online BS with pixel tracks (if scalers does not converge, it uses the DataBase value)

_DataBase_:  
in the [StreamExpress](https://fiorendi.web.cern.ch/fiorendi/images_bs/Schermata%202015-06-03%20alle%2017.35.59.png) it should be the beamspot fit average on the previous run 
in the [PromptReco](https://fiorendi.web.cern.ch/fiorendi/images_bs/Schermata%202015-06-03%20alle%2017.36.46.png) (/MinimumBias/**PromptReco) it is the beamspot fit IOV of this run 

To check if the processing of the run is finished, you can check the corresponding run in the online service and compare the # of LS with what you have in the offline run. Alternatively, you can use the [RunSummary](https://cmswbm.web.cern.ch/cmswbm/cmsdb/servlet/RunSummary) and enter the run number.

