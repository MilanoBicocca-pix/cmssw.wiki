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
   ```
   cd $CMSSW_BASE/src/RecoVertex/BeamSpotProducer/python  
   git clone git@github.com:MilanoBicocca-pix/BeamspotTools.git  
   cd $CMSSW_BASE/src  
   scram b -r -j8  
   ```  
  * using BeamspotTools/test/test_workflow_Run2016B.py merge the LS results 
    * remember to configure if using or not the slopes for IoV splitting  
    * in view of the sqlite file production, it's better to produce an output .txt file for each IoV

3. Produce the sqlite file containing all the payloads  
  * once you have the BS per IoV, produce the sqlite file with the command
  ```
  cd $CMSSW_BASE/src/RecoVertex/BeamSpotProducer/scripts/
  python createPayload.py -I lumibase -t TAG_NAME -d YOUR_DIR_WITH_INPUT_FILES -O YOUR_OUTPUT_DIR   

  ```

4. Upload the sqlite file to the database  
5. Update the twiki   