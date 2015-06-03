The web page is 

https://cmsweb.cern.ch/dqm/online/

You have to look into:

Service: Offline  
Workspace: Everything  
Folder: AlcaBeamMonitor/Validation and AlcaBeamMonitor/Debug  
Run: choose your favorite one

You should see something like:
https://fiorendi.web.cern.ch/fiorendi/Schermata%202015-06-03%20alle%2016.49.04.pdf



***

_BeamSpotFit or BeamSpot_: our fit  
_Primary Vertex_: gaussian fit to the PV distribution  
_Scalers_: online BS with pixel tracks  

_DataBase_:  
in the Express Line it should be the beamspot fit average on the previous run  
in the PromptReco (MinimumBias/**PromptReco) it is the beamspot fit IOV of this run 






