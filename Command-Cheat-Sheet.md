| Command       | Operation     |
| ------------- |:-------------:|
| cmsenv      | Initialize CMSSW environment |
| voms-proxy-init -voms cms     | Get GRID cert     |
| git cms-addpkg | Download a local fork of a CMSSW file or folder | 
| cmsglimpse | Rudimentary code search |
| scram b -j8 | Compile code in CMS environment |
| bjobs | List running / pending jobs and their status |
| bkill -u username 0 | Kill all CAF jobs |
| edmDumpEventContent | Show the structure of an EDM format ROOT file |
| conddb --db <sqlitefile> --listTags | List the names of tags and records in an sqlite file |
| conddb --db <sqlitefile> --list <TagName> | List specific tag information |
| crab submit -c <crab_config.py> | Submit CRAB job |



e.g. cmsglimpse “performT0Corr”



Kill all lxplus jobs on CAF







crab status -d <crab_project_folder>




brilcalc lumi -b "STABLE BEAMS" -i Cert_305044-306462_13TeV_PromptReco_Collisions17_JSON_MuonPhys.txt  -u /fb


