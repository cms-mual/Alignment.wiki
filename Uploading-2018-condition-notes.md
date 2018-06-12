We are green lit, so upload!

1. Check to make sure we are inter-fil:

http://cmsdoc.cern.ch/cmscc/cmstv/cmstv.jsp?channel=2&frames=yes

red line at zero means nothing being delivered =  good to go.

Also see fill details here:

https://cmswbm.cern.ch/cmsdb/servlet/FillReport?N=20


2: now check alcadb for GTs.


Look into alcadb for new GTs: https://indico.cern.ch/event/735938/contributions/3035491/attachments/1665612/2670005/AlCaDB_News_11.06.2018.pdf

101X_dataRun2_Prompt_v10

101X_dataRun2_Express_v7

101X_dataRun2_HLT_v7


3: now check conddb for tags to append to. 

Check this GT: 101X_dataRun2_Prompt_v10


TAG: CSCAlignment_2009_v2_express  
Link:https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/CSCAlignment_2009_v2_express
IOV: 300262


TAG: CSCAlignmentErrorExtended_6x6_express  
Link:https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/CSCAlignmentErrorExtended_6x6_express
IOV: 311652



TAG: DTAlignment_2009_v1_express  
Link:https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/DTAlignment_2009_v1_express
IOV: 300262


TAG:DTAlignmentErrorExtended_6x6_express  
Link:https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/DTAlignmentErrorExtended_6x6_express 
IOV: 311651


TAG: GlobalAlignment_2009_v2_express  
Link:https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/GlobalAlignment_2009_v2_express
IOV: 300262


101X_dataRun2_Express_v7 is actually the same as prompt!

101X_dataRun2_HLT_v7 is different:



TAG: CSCAlignment_2009_v1_hlt  
Link:https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/CSCAlignment_2009_v1_hlt
IOV: 300262


TAG: CSCAlignmentErrorExtended_6x6_hlt  
Link:https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/CSCAlignmentErrorExtended_6x6_hlt
IOV: 311652


TAG: DTAlignment_2009_v1_hlt  
Link:https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/DTAlignment_2009_v1_hlt
IOV: 300262


TAG:DTAlignmentErrorExtended_6x6_hlt  
Link:https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/DTAlignmentErrorExtended_6x6_hlt 
IOV: 311651


TAG: GlobalAlignment_2009_v1_hlt  
Link:https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/GlobalAlignment_2009_v1_hlt
IOV: 300262


3. Ok, great, now we need to upload the new dbs to conddb. I took some notes on this here: https://github.com/cms-mual/Alignment/wiki/APE-notes-uploading-conditions

There are instructions here as well: https://twiki.cern.ch/twiki/bin/view/CMS/ConditionUploader



4. check dqm:


these are the validation plots:
efficiency eta: https://cmsweb.cern.ch/dqm/relval/session/PHkw7q

https://cmsweb.cern.ch/dqm/relval/session/VT1UrV#

chi2: https://goo.gl/bT9qj9

pulls: https://goo.gl/PgmfCY

resolution: https://goo.gl/FX7hrg

check online instead

also, post directly to hn

https://hypernews.cern.ch/HyperNews/CMS/get/calibrations.html

