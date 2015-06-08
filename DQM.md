The web page is 

https://cmsweb.cern.ch/dqm/offline

You have to make sure you are looking at the proper stream and dataset.
It should be something like:
/StreamExpress/Run2015A-Express-v1/DQMIO

IF it is not like that you have to click on the name of the dataset and perform a search looking for:

/StreamExpress/Run2015A-Express

(it may take a while to display the list of dataset ...)

and then select the dataset of interest.

then you can go to:

Workspace: Everything  
Folder: AlcaBeamMonitor/Validation and AlcaBeamMonitor/Debug  
Run: choose your favorite one

You should see something like [this](https://fiorendi.web.cern.ch/fiorendi/images_bs/Schermata%202015-06-03%20alle%2016.49.04.pdf)


***

**_BeamFit or BeamSpotFit_**:  
our fit (present only under AlcaBeamMonitor/Debug)

**_Primary Vertex_**:  
it is the result of our 3D fit to the PV distribution (from PVFitter.cc). 

**_Scalers_**:  
(since 2015) it is the result of our 3D fit to the PV distribution. These PVs are built using tracks given by full track reconstruction with the first iteration seeding.

(FIXME! is this seeded by ideal BS (0,0,0) / DataBase BS / pixel?!)

**_DataBase_**:  
in the [StreamExpress](https://fiorendi.web.cern.ch/fiorendi/images_bs/Schermata%202015-06-03%20alle%2017.35.59.png) it is the average beamspot position (and widths) of the last IoV of the previous Run.  
In the [PromptReco](https://fiorendi.web.cern.ch/fiorendi/images_bs/Schermata%202015-06-03%20alle%2017.36.46.png) (/MinimumBias/**PromptReco) it is the average beamspot position (and widths) for  each IoV of this Run as computed during the Prompt Calibration Loop of the corresponding StreamExpress Run. 

To check if the processing of the run is finished, you can check the corresponding run in the online service and compare the # of LS with what you have in the offline run. Alternatively, you can use the [RunSummary](https://cmswbm.web.cern.ch/cmswbm/cmsdb/servlet/RunSummary) and enter the run number.