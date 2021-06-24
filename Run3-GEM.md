# DB Maker Recipe
```
scram p CMSSW CMSSW_11_3_0
cmsenv
git cms-merge-topic hyunyong:GEMAlDBMaker_11_3_0
cd Alignment/MuonAlignment/test/
cmsRun test-misalign_cfg.py
```

