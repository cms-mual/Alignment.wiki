json file location:  
`/afs/cern.ch/cms/CAF/CMSCOMM/COMM_DQM/certification/Collisions18/13TeV/PromptReco/Cert_314472-316271_13TeV_PromptReco_Collisions18_JSON.txt`

DB location:  
`/afs/cern.ch/cms/CAF/CMSALCA/ALCA_MUONALIGN/www/muonGeometries/`

Validation Browser Directory:  
`/afs/cern.ch/cms/CAF/CMSALCA/ALCA_MUONALIGN/www/browser_plots/validation`

Validation Browser URL:  [cms-mual](http://cms-mual.web.cern.ch/cms-mual/browser/#)


brilcalc:
```
 brilcalc lumi -i  Cert_314472-316271_13TeV_PromptReco_Collisions18_JSON_v2.txt -u /fb
```

Install brilcalc on lxplus:
```
export PATH=$HOME/.local/bin:/afs/cern.ch/cms/lumi/brilconda-X.Y.Z/bin:$PATH
pip uninstall -y brilws
pip install --install-option="--prefix=$HOME/.local" brilws
pip show brilws
```


dasgoclient:

be sure to voms-proxy-init -voms cms !!!

Calculate file percentage at T2_CH_CERN:

```bash
#number 1:
 dasgoclient -query="file site=T2_CH_CERN dataset=/SingleMuon/Run2018A-MuAlCalIsolatedMu-PromptReco-v1/ALCARECO" | wc  

#number 2:
2. dasgoclient -query="file dataset=/SingleMuon/Run2018A-MuAlCalIsolatedMu-PromptReco-v1/ALCARECO" | wc 
```
divide 1 by 2