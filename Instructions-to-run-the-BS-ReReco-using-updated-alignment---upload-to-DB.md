1. Refit the BS using the new conditions  
  * Get the latest release and the package producing the Beamspot
    ```
    cmsrel CMSSW_X_Y_Z
    cd CMSSW_X_Y_Z/src
    cmsenv
    git cms-addpkg RecoVertex/BeamSpotProducer
    sc
    cd RecoVertex/BeamSpotProducer/test
    ```    

  * Modify the cfg file [BeamFit_LumiBased_NewAlignWorkflow.py](https://github.com/cms-sw/cmssw/blob/CMSSW_8_1_X/RecoVertex/BeamSpotProducer/test/BeamFit_LumiBased_NewAlignWorkflow.py)
    * use the correct GT
    * consider to comment/uncomment [this line](https://github.com/cms-sw/cmssw/blob/CMSSW_8_1_X/RecoVertex/BeamSpotProducer/test/BeamFit_LumiBased_NewAlignWorkflow.py#L37) if running on RECO or ALCARECO

  * Prepare the crab cfg file (example [here](http://cern.ch/go/Zc9P)) and submit  

2. Merge the LS results and create IoVs  
  * get the Beamspot tools package, as described on the github repo https://github.com/MilanoBicocca-pix/BeamspotTools 
  


3. Produce the sqlite file containing all the payloads  
4. Upload the sqlite file to the database  
5. Update the twiki   