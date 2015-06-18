Updated cfg file 
RecoVertex/BeamSpotProducer/test/BeamFit_LumiBased_NewAlignWorkflow.py can be found in the branch CMSSW_7_4_X_june10_alignement or CMSSW_7_5_X_Minuit2_sara

It has been modified wrt to what is now in the release.

***

The updated config file has been committed with 
https://github.com/MilanoBicocca-pix/cmssw/blob/c8188465500338585afa84310e06766fa35e8479/RecoVertex/BeamSpotProducer/test/BeamFit_LumiBased_NewAlignWorkflow.py

What changed (apart from some re-ordering and the input file):  

_**General changes:**_
  * removed the lines concerning hltLevel1GTSeed: it is not needed for this workflow
  * modified the part about GT in order to correctly connect to conDBv2
  * modified loading of the magnet conditions in order to read it directly from the DB 
  * modified loading of the geometry conditions

_**Track refit:**_
  * added  
`process.TrackRefitter.NavigationSchool = ''`  

_**PV refit:**_ 
  * added    
  `process.load("TrackingTools.TransientTrack.TransientTrackBuilder_cfi")`  
  to fix this error  
  ```
  ----- Begin Fatal Exception 10-Jun-2015 10:38:47 CEST-----------------------
  An exception of category 'NoRecord' occurred while
     [0] Processing run: 246959 lumi: 28 event: 26497182
     [1] Running path 'p'
     [2] Calling event method for module PrimaryVertexProducer/'offlinePrimaryVerticesFromRefittedTrks'
  Exception Message:
  No "TransientTrackRecord" record found in the EventSetup.
   Please add an ESSource or ESProducer that delivers such a record.
  ----- End Fatal Exception ------
  ``` 

  * in the new reconstruction sequence, the old `offlinePrimaryVertices` producer has been renamed and a new sequence (called in the same way offlinePrimaryVertices) is introduced. This is done [here](https://github.com/MilanoBicocca-pix/cmssw/blob/CMSSW_7_5_X_Minuit2/RecoVertex/Configuration/python/RecoVertex_cff.py).  
To be safe, the loading of offlinePrimaryVertices has been replaced with  
 
`from RecoVertex.PrimaryVertexProducer.OfflinePrimaryVertices_cfi import offlinePrimaryVertices
process.offlinePrimaryVerticesFromRefittedTrks  = offlinePrimaryVertices.clone()`
blablabla

  * changed the values    
```
process.offlinePrimaryVerticesFromRefittedTrks.TkFilterParameters.maxD0Significance             = 5.0 
process.offlinePrimaryVerticesFromRefittedTrks.TkFilterParameters.minPixelLayersWithHits        = 2    
process.offlinePrimaryVerticesFromRefittedTrks.vertexCollections.maxDistanceToBeam              = 1
```  
to be consistent with what is done in the standard reco ([config is here](https://github.com/MilanoBicocca-pix/cmssw/blob/CMSSW_7_5_X_Minuit2/RecoVertex/PrimaryVertexProducer/python/OfflinePrimaryVertices_cfi.py))

_**beamspot fit**_
  * added this line 
`process.d0_phi_analyzer.PVFitter.VertexCollection            = 'offlinePrimaryVerticesFromRefittedTrks' `  
to use the new fitted vertices in the 3D fit. This line was not here before (was it using the non-refitted vtx??? )

_**overall sequence**_:   
modify the cms.Path accordingly to previous changes