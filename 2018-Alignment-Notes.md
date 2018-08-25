# 2018 Alignment for ReReco (CMSSW 10.2.1)
### Last Updated 2018-08-21

## Inputs

* Reference Geometry (DT): /afs/cern.ch/cms/CAF/CMSALCA/ALCA_MUONALIGN/www/muonGeometries/2018-06_data_ALCARECO_AlignmentWithRun2018A/data_DT-1100-111111_2018APartial_CMSSW101-JSON_314472-316723_MP_101X_dataRun2_Prompt_TrackAlignAPE_w22_2018_May32_GPR_01.db
* Reference Geometry (CSC): /afs/cern.ch/cms/CAF/CMSALCA/ALCA_MUONALIGN/www/muonGeometries/2018-06_data_ALCARECO_AlignmentWithRun2018A/data_CSC-1100-110001_2018A-314472-316271_CMSSW101_SingMu_MuAlCalIsoMuv1_101dataRun2PromptTrackAlignAPE_w22_2018_3iter_03.db
* JSON file (in:`/afs/cern.ch/work/a/adthomps/public/CMSSW_10_2_0/src/JSON/`)
  * Cert_315257-315974_13TeV_PromptReco_Collisions18_JSON_MuonPhys.txt (IOV Range 1) (5.27/fb)
  * Cert_316505-317089_13TeV_PromptReco_Collisions18_JSON_MuonPhys.txt (IOV Range 2) (4.925/fb)
  * Cert_318828-319993_13TeV_PromptReco_Collisions18_JSON_MuonPhys.txt (IOV Range 3) (5.651/fb)
* Filelists (in:`/afs/cern.ch/work/a/adthomps/public/CMSSW_10_2_0/src/JSON/`, without /eos/cms here: `/afs/cern.ch/work/r/rymuelle/public/102_alignment/CMSSW_10_2_1/src`):
  * `SingleMuon_Run2018Av1-315257-315974_PromptReco_ALCARECO.py` (IOV Range 1)
  * `SingleMuon2018Av3_316505-317089_PromptReco_ALCARECO.py` (IOV Range 2)
  * `SingleMuon_Run2018BC_318828-319993_PromptReco_ALCARECO.py` (IOV Range 3)
* Global Tag: `102X_dataRun2_TkAlSummerCamp_SG_v4`
* GPR: `/afs/cern.ch/user/s/spiridon/public/gpr2018/GPR_May31_2018_SW1010_GT101Tkw22_run2018A_dL4_iter1.db`

## Outputs
Output .db:

## Commands
### DT
#### IOV Range 1:
`./createJobs.py data_DT-1100-111111_2018Av1-ReReco_CMSSW102_JSON-315257-315974_dataRun2_TkAlSummerCamp_SG_v4_ 1 data_DT-1100-111111_2018APartial_CMSSW101-JSON_314472-316723_MP_101X_dataRun2_Prompt_TrackAlignAPE_w22_2018_May32_GPR_01.db SingleMuon_Run2018Av1-315257-315974_PromptReco_ALCARECO.py --json Cert_315257-315974_13TeV_PromptReco_Collisions18_JSON_MuonPhys.txt --inputInBlocks -s data_DT-1100-111111_2018A-ReReco_CMSSW102_JSON-315257-315974_dataRun2_TkAlSummerCamp_SG_v4.sh --validationLabel data_DT-1100-111111_2018A-ReReco_CMSSW102_JSON-315257-315974_dataRun2_TkAlSummerCamp_SG_v4 --b --user_mail youremail --minTrackPt 30 --maxTrackPt 200 --maxDxy 0.2 --minNCrossedChambers 1 --residualsModel pureGaussian --peakNSigma 1.6 --station123params 111111 --station4params 101111 --cscparams 110001 --useResiduals 1100 --mapplots --curvatureplots --segdiffplots --extraPlots --globalTag 102X_dataRun2_TkAlSummerCamp_SG_v4 --createAlignNtuple --noCleanUp --noCSC --gprcdconnect sqlite_file:GPR_May31_2018_SW1010_GT101Tkw22_run2018A_dL4_iter1.db --gprcd IdealGeometry --is_Alca --T0`
#### IOV Range 2:
`./createJobs.py data_DT-1100-111111_2018Av3-ReReco_CMSSW102_JSON-316505-317089_dataRun2_TkAlSummerCamp_SG_v4_ 1 data_DT-1100-111111_2018APartial_CMSSW101-JSON_314472-316723_MP_101X_dataRun2_Prompt_TrackAlignAPE_w22_2018_May32_GPR_01.db SingleMuon2018Av3_316505-317089_PromptReco_ALCARECO.py --json Cert_316505-317089_13TeV_PromptReco_Collisions18_JSON_MuonPhys.txt --inputInBlocks -s data_DT-1100-111111_2018A-ReReco_CMSSW102_JSON-316505-317089_dataRun2_TkAlSummerCamp_SG_v4.sh --validationLabel data_DT-1100-111111_2018A-ReReco_CMSSW102_JSON-316505-317089_dataRun2_TkAlSummerCamp_SG_v4 --b --user_mail youremail --minTrackPt 30 --maxTrackPt 200 --maxDxy 0.2 --minNCrossedChambers 1 --residualsModel pureGaussian --peakNSigma 1.6 --station123params 111111 --station4params 101111 --cscparams 110001 --useResiduals 1100 --mapplots --curvatureplots --segdiffplots --extraPlots --globalTag 102X_dataRun2_TkAlSummerCamp_SG_v4 --createAlignNtuple --noCleanUp --noCSC --gprcdconnect sqlite_file:GPR_May31_2018_SW1010_GT101Tkw22_run2018A_dL4_iter1.db --gprcd IdealGeometry --is_Alca --T0`
#### IOV Range 3:
`./createJobs.py data_DT-1100-111111_2018A-ReReco_CMSSW102_JSON-318828-319993_dataRun2_TkAlSummerCamp_SG_v4_ 1 data_DT-1100-111111_2018APartial_CMSSW101-JSON_314472-316723_MP_101X_dataRun2_Prompt_TrackAlignAPE_w22_2018_May32_GPR_01.db SingleMuon_Run2018BC_318828-319993_PromptReco_ALCARECO.py --json Cert_318828-319993_13TeV_PromptReco_Collisions18_JSON_MuonPhys.txt --inputInBlocks -s data_DT-1100-111111_2018A-ReReco_CMSSW102_JSON-318828-319993_dataRun2_TkAlSummerCamp_SG_v4.sh --validationLabel data_DT-1100-111111_2018A-ReReco_CMSSW102_JSON-318828-319993_dataRun2_TkAlSummerCamp_SG_v4 --b --user_mail youremail --minTrackPt 30 --maxTrackPt 200 --maxDxy 0.2 --minNCrossedChambers 1 --residualsModel pureGaussian --peakNSigma 1.6 --station123params 111111 --station4params 101111 --cscparams 110001 --useResiduals 1100 --mapplots --curvatureplots --segdiffplots --extraPlots --globalTag 102X_dataRun2_TkAlSummerCamp_SG_v4 --createAlignNtuple --noCleanUp --noCSC --gprcdconnect sqlite_file:GPR_May31_2018_SW1010_GT101Tkw22_run2018A_dL4_iter1.db --gprcd IdealGeometry --is_Alca --T0`

### CSC