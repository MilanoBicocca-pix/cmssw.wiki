1. **Refit the BS using the new conditions**  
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
    * Pay special attention to the tracks and vertices collection you want to use. If REFIT OF VERTICES IS NOT REQUIRED ALCARECO data-tier can be used (ALCARECOTkAlMinBias tracks and offlinePrimaryVertices PVs). If REFIT OF VERTICES IS REQUIRED you should check with tracking experts. For the 2021 beam test we were informed that at the injection energy (900 GeV) the ALCARECO selection are quite inefficient so we used a data-tier containing generalTracks (FEVT, AOD). 
   * Useful information from Marco on TrackRefitter: 1) ClusterPositionEstimation (CPE) is re-run for each cluster associated to the track 2) track status and covariance matrix are recomputed for each layer (this is where new alignments come into play)


1) hit per hit (gia' associate alla traccia) ri-gira la cluster position estimation e se gli hai dato condizioni migliori hai una stima migliore della posizione del rechit
2) ricomputa layer per layer lo stato della traiettoria e la matrice di covarianza di modo che alla fine hai i parametri dell'elica aggiornati

  * Prepare the crab cfg file (example [here](https://gist.github.com/dzuolo/db312bb00e5d7342cebd95528f70a9d4)) and submit  

2. **Merge the LS results and create IoVs**  
  * get the Beamspot tools package, as described on the github repo https://github.com/MilanoBicocca-pix/BeamspotTools   
   ```
   cd $CMSSW_BASE/src/RecoVertex/BeamSpotProducer/python  
   git clone git@github.com:MilanoBicocca-pix/BeamspotTools.git  
   cd $CMSSW_BASE/src  
   scram b -r -j8  
   ```  
  * using BeamspotTools/test/test_workflow_Run2016B.py merge the LS results 
    * remember to configure if using or not the slopes for IoV splitting ([here](https://github.com/MilanoBicocca-pix/BeamspotTools/blob/master/test/test_workflow_Run2016B.py#L42)) 
    * in view of the sqlite file production, it's better to produce an output .txt file for each IoV  
 
  * check the results against the Prompt Reco
    * run the BS fitter (w/o refitting) on the same dataset as before and prepare the .txt files by LS
    * use the script test/compareBS_prompt_reco.py to compare the results (input BS values to the script should be **by LS**)  

3. **Produce the sqlite file containing all the payloads**  
  * once you have the BS per IoV, produce the sqlite file with the command
  ```
  cd $CMSSW_BASE/src/RecoVertex/BeamSpotProducer/scripts/
  python createPayload.py -I lumibase -t TAG_NAME -d YOUR_DIR_WITH_INPUT_FILES -O YOUR_OUTPUT_DIR   
  ```
  * the .db file will be created in the folder YOUR_OUTPUT_DIR/lastPayloads
  * you can check if its content is the right one by doing
  ```
  sqlite3 FILENAME.db
  select * from IOV;
  ```
    * this will printout something like  
  ```
  BeamSpotObjects_2015_LumiBased_v1_offline|1177856126222638|dbf0b086851e0f61627a2fd88626e5c55243df97|2016-06-28 10:33:37.145655
  BeamSpotObjects_2015_LumiBased_v1_offline|1177856126222698|e1112ab4b2d069c1b501aa9680815867c8d11ccc|2016-06-28 10:33:45.993201
  BeamSpotObjects_2015_LumiBased_v1_offline|1177856126222758|d757f147cf5d2b9cadb09fca0bca414b296154b9|2016-06-28 10:33:53.612859
  BeamSpotObjects_2015_LumiBased_v1_offline|1177856126222818|cae819ef14952361f926b89e14c5556dd600d7ab|2016-06-28 10:34:00.845266
  BeamSpotObjects_2015_LumiBased_v1_offline|1177856126222878|58f8facd618b7a7c528db5a12ff0ddd071c6ea25|2016-06-28 10:34:08.343873
  ```  
    * to convert to a readable run/lumi range, in python you can do 
    ```
    >>> def unpackLumiId(since):
          kLowMask = 0XFFFFFFFF
          run  = since >> 32
          lumi = since & kLowMask
          return run, lumi

    >>> unpackLumiId(1177856126222878)
    (274241, 542)
    ```

4. **Check the content of the sqlite file**  
  * to be plotted against what is produced from the .txt files  
    * to obtain the BS values from a .db file, use the CMSSW package CondTools/BeamSpot  
    * in the test folder, modify BeamSpotRcdRead_cfg.py to read your .db file ([important info](https://github.com/MilanoBicocca-pix/cmssw/wiki/Notes-on-CondTools-BeamSpotRcdRead-package)) 
    * go back to RecoVertex/BeamSpotProducer and use the script BeamspotTools/test/compareBS_fromTxt_fromDB.py to plot the results [for now it is in the tools2CompareDB branch]
  
5. **Upload the sqlite file to the database**   
   **## ONLY ONCE YOU ARE SUPER-SURE EVERYTHING IS CORRECT ##**  
  * usually it's better to interact with AlCA people before uploading the new .dbs
  * .db files should be appended to previously created tags (ask AlCa for the Tag name), and must be uploaded following the chronological order
  * to upload the file you've created, just follow the instructions on [this twiki](https://twiki.cern.ch/twiki/bin/view/CMS/DropBox) or just do 
  ```
  uploadConditions.py FILENAME.db
  ```
  and follow the procedure
    * it's probably better to avoid '@' in the .db filename


6. **Update the twiki:**
  https://github.com/MilanoBicocca-pix/cmssw/wiki/payloads-log-2016   