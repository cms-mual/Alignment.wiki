| Command       | Operation     | Example |
| ------------- |:-------------:| ------------- |
| cmsenv      | Initialize CMSSW environment | |
| voms-proxy-init -voms cms     | Get GRID cert     | |
| source /cvmfs/cms.cern.ch/crab3/crab.sh | Source CRAB binaries | |
| crab submit -c <crab_config.py> | Submit CRAB job | |
| crab status -d <crab_project_folder> | Check the status of a CRAB job | |
| crab kill -d <crab_project_folder> | Kill a CRAB job | |
| git cms-addpkg | Download a local fork of a CMSSW file or folder |  |
| cmsglimpse | CMSSW code search | cmsglimpse “performT0Corr” \| grep ".py" |
| scram b -j<#cores> | Compile code in CMS environment | scram b -j8 (8 cores)|
| bjobs | List running / pending jobs and their status | |
| bkill -u <username> 0 | Kill all CAF jobs | |
| edmDumpEventContent | Show the structure of an EDM format ROOT file | |
| conddb --db sqlitefile.db listTags | List the names of tags and records in an sqlite file | conddb --db inertGlobalPositionRcd.StdTags.1000p3.db listTags |
| conddb --db sqlitefile.db list <TagName> | List specific tag information | |
| brilcalc lumi -b "STABLE BEAMS" -i <JSON_file> -u /fb | Check luminosity information | |
|export PATH=$HOME/.local/bin:/afs/cern.ch/cms/lumi/brilconda-X.Y.Z/bin:$PATH| source brilcalc| |
| eos quota \| grep "alca_muonalign" -A 5 | Check eos quota for alca muonalignment space | |
|conddb copy  inputtag.db [nameyou want/not same as tag] --destdb <arb_name>.db --from 304911 --to 304912 | copy db from conddb | conddb copy tag CSCAlignmentErrorExtended_2017B --destdb CSCAlignmentErrorExtended_2017B_validation_21July2017.db |















