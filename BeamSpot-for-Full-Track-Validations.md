# Instruction to produce a new BeamSpot payload 

These instructions explain how to fit a new BeamSpot in a given run, alignment and release, and how to create a new payload from the fit results to be included in Global Tag, with focus especially on Full Track Validations (FTV). An example is reported at the end.

**Table of Contents:**
- [Workspace setup](https://github.com/MilanoBicocca-pix/cmssw/wiki/BeamSpot-for-Full-Track-Validations/_edit#workspace-setup)
- [BeamSpot fit](https://github.com/MilanoBicocca-pix/cmssw/wiki/BeamSpot-for-Full-Track-Validations/_edit#beamspot-fit)
- [BeamSpot plot](https://github.com/MilanoBicocca-pix/cmssw/wiki/BeamSpot-for-Full-Track-Validations/_edit#beamspot-plot)
- [Payload Creation](https://github.com/MilanoBicocca-pix/cmssw/wiki/BeamSpot-for-Full-Track-Validations/_edit#payload-creation)
- [Payload Upload](https://github.com/MilanoBicocca-pix/cmssw/wiki/BeamSpot-for-Full-Track-Validations/_edit#payload-upload)
- [Example](https://github.com/MilanoBicocca-pix/cmssw/wiki/BeamSpot-for-Full-Track-Validations/_edit#example)

## Workspace setup
Download your favourite CMSSW release, e.g. *13_2_0*
```bash
cmsrel CMSSW_13_2_0
cd CMSSW_13_2_0/src
cmsenv
```

Fetch the BeamSpot tools and compile
```bash
git cms-addpkg RecoVertex/BeamSpotProducer
git cms-addpkg CondTools/BeamSpot
cd RecoVertex/BeamSpotProducer/python
git clone https://github.com/MilanoBicocca-pix/BeamspotTools.git
cd $CMSSW_BASE/src
scram b -r -j8
```
The *uncertainty* python module is used in some scripts. It should be included in recent CMSSW releases, if not:
```bash
pip install --user uncertainties
```
**! IMPORTANT NOTE !** <br>
If you are using a release < CMSSW_13_3_0 you'll need to cherry pick two commits using the following recipe:
```bash
git remote add francescobrivio-CMSSW git@github.com:francescobrivio/cmssw.git
git fetch francescobrivio-CMSSW alca-fix_BS_tools_FTV
git cherry-pick f9d5bf207de2030838643e7cc8712e04eff69469
git cherry-pick a453b6e8d20e8666b707c2df0e586f9290065e4c
cd $CMSSW_BASE/src
scram b -r -j8
```
These commits (from [PR#42909](https://github.com/cms-sw/cmssw/pull/42909)) have been included in the official release starting from CMSSW_13_3_0.

## BeamSpot fit
The BeamSpot fit is configured by the [BeamFit_custom_workflow.py](https://github.com/MilanoBicocca-pix/BeamspotTools/blob/master/test/BeamFit_custom_workflow.py) file, which is an extension  of the standard *BeamFit_\*_Workflow.py* configuration files. To run the fit:

```bash
cmsRun BeamFit_custom_workflow.py                    \
  jobName="name"                                     \
  globalTag="Global Tag name"                        \
  refit=bool                                         \
  runs="run:ls-run:ls"                               \
  dataset="/dataset/period/tier"                     \
  storage="root://service"                           \
  highPurity=bool                                    \
  tracks="collection_name"                           \
  updateGT="record1:tag1:label1,record2:tag2:label2" \
  localPL="sqlite_file:/path/to/local/file"          \
  updateGTfromCondDB="record1:tag1:label1,record2:tag2:label2" \
  updateGTfromLocalDB="file1.db:record1:tag1:label1,file2.db:record2:tag2:label2" \
  saveRootFiles=bool
```

where:
- **jobName** is the string used to create the output file names (default: beamspotFit).
- **globalTag**<sup>(\*)</sup> is the Global Tag (default: '').
- **refit** decides whether to re-run the track refit and consequently the vertex finding (default: false). Remember to set true when changing the tracker alignment and whatnot.
- **runs** is the run range in the form "run:ls-run:ls,run:ls[...]" (default: 0:min-999999:max - all runs).
- **dataset**<sup>(\*\*)</sup> is the input dataset. The code will fetch the input files from DAS. If the *inputFiles* argument is passed, it will be used instead (default: ''). The */StreamExpress/Run\*/ALCARECO* and */ZeroBias/Run*\*/RAW* datasets can be used.
- **storePrepend** in case files should be fetched from a specific store (default: '' - auto)
- **highPurity** decides whether to use a high purity track selection (default: false)
- **tracks** is the input track collection, which depends on the type of input dataset (default: generalTracks)
- **updateGTfromCondDB** is used to update records, tags and labels in the Global Tag _when the conditions are read from CondDB_. Defined in the form "record1:tag1:label1,record2:tag2:label2,[...]".
- **updateGTfromLocalDB** is used to update records, tags and labels in the Global Tag _when the conditions are read from a local DB file_. Defined in the form "file1:record1:tag1:label1,file2:record2:tag2:label2,[...]".
- **localPL** is used to specify a local payload for updating the GT. **NOTE** works only when *--updateGT* is set.
- **saveRootFile** decides whether to save the fit results to a *.root* file. Usually needed only for debugging.

*<sup>(\*)</sup>&nbsp;&nbsp;&nbsp;the argument is mandatory*  
*<sup>(\*\*)</sup>&nbsp;the argument or --inputFiles is mandatory*

The result of the fit will be a *.txt* file containing the list of runs and the fit results in some format **not** compatible with the CMS database (see below how to convert this file to a *.db* file).  
If the *saveRootFile* argument is set to *true*, a *.root* file will be created containing the fit results. Both the *.txt* and *.root* file name are set by the *jobName* argument.   
A file with the "_filelist.txt" prefix is also created. It contains the list of files used in the fit (**NOTE**: if specific lumisections are analyzed by setting the *runs* argument, the fitter might consume more files than needed as there is no way to fetch single lumisections from DAS. These files will also appear in this list but their content will be skipped).  
(NOT YET) A file with the "_cfg.py" prefix will be written and will contain the full configuration of the job.

### Inputs files
Input files can be specified with three different options:
1. Pass a txt file containing the list of files to be processed, e.g. `inputFilesTxt="path/to/my_file_list.txt"`
2. Pass a specify run/LS range, e.g. `runs="403775:1701-403775:1850"`
3. Pass directly a list of input root files to be processed, e.g. `inputFiles="file1.root,file2.root"`

If multiple options are used the precedence used is the one listed above.


### Tips from the experts
* Remember that the BeamSpot is _defined_ only in collisions (no BS during cosmics...)
  * We suggest to use one of the following datasets:
    * ZeroBias (RAW) or StreamExpress (FEVT or TkAlMinBias ALCARECO)
    * StreamExpressAlignment (FEVT or TkAlMinBias ALCARECO)
    * Eventually also JetMET can be used (although it was never tested in Run 3, while the _JetHT_ was used sometimes in Run 2)
* The track collection for *ALCARECO* is *ALCARECOTkAlMinBias*, for *RAW* (and *FEVT*) the label is *generalTracks*.  
* Other parameters of the fitter are present in the configuration file and usually there is no need to modify them.  
* By default, the fit is run on *five lumisections* (similar to the online BeamSpot workflow). This can be changed by editing the parameters (note: set them equal).  
* If a track refit is done and the alignment is not changed, the BeamSpot result will still be different. This is because, in such case, the configuration introduces additional cuts on the PVs.
* The fitter appends the results of the fit to the *.txt* file live, thread safety is **NOT** guaranteed.

## BeamSpot plot
* The plotting script is a work in progress. At the moment it can plot a single file in a format good for check-ups (bs parameter vs. time).
* This script does not work with any CMSSW release. Python 3 is required. All the modules used should be available in the default python3 distribution, except [ROOT](https://root.cern/).  
* [auth-get-sso-cookie](https://gitlab.cern.ch/authzsvc/tools/auth-get-sso-cookie) is required. This is available by default on lxplus or can be installed user-side following the instructions of the repo.  
* A valid _kerberos_ ticket is required to download data from OMS.

To plot the results, run [plotFromTxt.py](https://github.com/MilanoBicocca-pix/BeamspotTools/blob/master/plot/plotFromTxt.py):

```bash
python3 plotFromTxt.py --input input_file_list --output output_dir --streams 5 [--canfail]
```

where 
- **--input** is the list of input *.txt* files produced by the BeamSpotProducer (*NOTE* currently works with a single file)
- **--output** is the output directory
- **--streams** is the number of parallel requests made to OMS (default: 1)
- **--canfail** is a boolean which allows to select failed BS fits (type!=2 in the *.txt* file) (default: false)

The script will communicate with OMS to fetch date information for each lumisection and other paramters of the fill. This may take some time, depending on the number of lumisections selected.  
The script will create the output directory and plot the BeamSpot parameters as a function of time (run / lumisection) in epoch format.

## Payload Creation
For an FTV, two different BeamSpot objects are required (which are mapped to three BeamSpot Records, with *no label* in the GT):

|Object Type          |Record Name                    |Label in GT |
|---------------------|-------------------------------|------------|
|BeamSpotObject       |BeamSpotObjectRcd              | -          |
|BeamSpotOnlineObject |BeamSpotOnlineHLTObjectsRcd    | -          |
|BeamSpotOnlineObject |BeamSpotOnlineLegacyObjectsRcd | -          |

Hence you'll need to create *only two payloads* (for BS and BSOnline) and then _queue_ the same BSOnline object two times, one for each record.

To create the payloads (*.db* files):

#### OFFLINE BS (BeamSpotObject):
To convert the *.txt* file to a *.db* file use [createPayload.py](https://github.com/cms-sw/cmssw/blob/master/RecoVertex/BeamSpotProducer/scripts/createPayload.py) with:
```bash
cd $CMSSW_BASE/src/RecoVertex/BeamSpotProducer/scripts/
python3 createPayload.py -I lumibase -t TAG_NAME -d YOUR_DIR_WITH_INPUT_FILES/YOUR_TXT_FILE -O YOUR_OUTPUT_DIR --merged
```
where:
- **TAG_NAME** is the name of the tag you will produce
- **YOUR_DIR_WITH_INPUT_FILES/YOUR_TXT_FILE** is the full path and name of the txt file with the BeamSpot fits
- **YOUR_OUTPUT_DIR** is the target directory where the db file will be created
- **--merged** allows to create multiple BeamSpot payloads from a single txt file

The .db file will be created in the folder `YOUR_OUTPUT_DIR/lastPayloads`.<br>
By default the `createPayload.py` script will create a db file with a name such as:
```
[TAG_NAME]@0ec61b7c-5e04-11ee-8c8f-fa163e00a47b.db
```
It's a good practice to avoid '@' in the .db filename before uploading it to the DB, so you can simply rename it with:
```bash
mv [TAG_NAME]@0ec61b7c-5e04-11ee-8c8f-fa163e00a47b.db [TAG_NAME].db
```

Now you can check its content with standard `conddb` tools, e.g.:
```bash
conddb --db [YOUR_DB_FILE] list [TAG_NAME]
```
Or looking at the plots on the [PayloadInspector on the Browser](https://cms-conddb.cern.ch/cmsDbBrowser/payload_inspector/Prod) (after uploading the tag to the DB) or plotting it with the command-line tool with:
```bash
getPayloadData.py \
  --plugin pluginBeamSpot_PayloadInspector \
  --plot [PLOT NAME] \
  --tag [TAG_NAME] \
  --time_type Lumi \
  --iovs '{"start_iov": "[FIRST rawSince]", "end_iov": "[LAST rawSince]"}' \
  --db sqlite:[YOUR_DB_FILE] \
  --test
```
where:
- **PLOT NAME** is one of the plots listed [here](https://github.com/cms-sw/cmssw/blob/8efd9066d4ee46f7a38c081290a6e4895edcf0f5/CondCore/BeamSpotPlugins/plugins/BeamSpot_PayloadInspector.cc#L118-L125)
- **rawSince** is the since of the first and last payloads in your tag. You can get them from the `conddb list` command above.

#### ONLINE BS (BeamSpotOnlineObject):
To create the BeamSpotOnlineObject you can simply start from the BeamSpotObject created in the step above and convert it to the BeamSpotOnlineObject using the following script:
 - [BeamSpotOnlineFromOfflineConverter_cfg.py](https://github.com/cms-sw/cmssw/blob/master/CondTools/BeamSpot/test/BeamSpotOnlineFromOfflineConverter_cfg.py): configure properly the (self-explanatory) command-line options with input and output tag name, start run and lumi...

## Payload Upload
Once the payloads/tags content have been inspected you can proceed with the DB upload (and subsequently the queueing) following the instruction given in this [AlCaDB tutorial talk](https://indico.cern.ch/event/1026459/#3-upload-of-new-payloads-and-i).<br>

Remember that the BeamSpotOnline tag created should be queued twice to each (HLT/Express/Prompt) Queue: once selecting `BeamSpotOnlineHLTObjectsRcd` and a second time selecting `BeamSpotOnlineLegacyObjectsRcd`!

## Example
We want to fit the beamspot on ALCARECO files for run 370772 of 2023D, updating the tracker alignemtn tag to *TrackerAlignment_collisions23_forHLT_v5*. We will use a single local file from the */StreamExpress/Run2023D-TkAlMinBias-Express-v2/ALCARECO* dataset (to run on the full run, use *--dataset=dataset_name* instead of *--inputFiles*)

```bash
xrdcp root://cms-xrd-global.cern.ch//store/express/Run2023D/StreamExpress/ALCARECO/TkAlMinBias-Express-v2/000/370/772/00001/63cbf285-ce54-4ad2-bc9b-833799330067.root AlcaFile_2023D.root
cmsRun BeamFit_custom_workflow.py         \
  jobName="localTest_refit_alignmentUpdate" \
  inputFiles="file:AlcaFile_2023D.root"     \
  runs="370772:min-370772:max"              \
  globalTag="130X_dataRun3_Express_v3"      \
  tracks=ALCARECOTkAlMinBias                \
  refit=True                                \
  updateGTfromCondDB="TrackerAlignmentRcd:TrackerAlignment_collisions23_forHLT_v5:"
```
The result can be compared to running without the *--updateGT* argument to see the effect of the new alignment.  
  
To plot and check the result:

```bash
python3 plotFromTxt.py --input localTest_refit_alignmentUpdate.txt --output Run2023_370772 --streams 10
```
