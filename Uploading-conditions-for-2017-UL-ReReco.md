# Introduction

This is to serve both as a set of instructions as well as a record of what I did. Since I had to create a new destination tag that preserved the records outside of 2017, the instructions Luca provided previously to me was insufficient. So I put these instructions together based on my questions to Tapio Lampen <tlampen@mail.cern.ch>.

# Outside Material

https://indico.cern.ch/event/507993/

https://indico.cern.ch/event/507993/contributions/2020446/attachments/1252208/1847694/talk4_-_hands_on_tutorial.pdf

Those slides in particular show what needs to be done. 

Where to find tags etc...

https://cms-conddb.cern.ch/cmsDbBrowser


# Uploading DTs

CSCs and GPRs work the same way, so I only show this in detail. 

## Background information

First, ID your IOV ranges, gather your new db files to add in, find the tag currently in use.

In this case, we have three IOVs: 

IOV1: 297049-300817

IOV2: 300817-304000

IOV3: 304000-307082

our DBs are:

GPR_Apr26_2019_SW1060_GTRun2_TrAl2017_IOV1_dL4_iter1.db
GPR_Apr26_2019_SW1060_GTRun2_TrAl2017_IOV2_dL4_iter1.db
GPR_Apr27_2019_SW1060_GTRun2_TrAl2017_IOV3_dL4_iter1.db

(located in the standard folder) /afs/cern.ch/cms/CAF/CMSALCA/ALCA_MUONALIGN/www/muonGeometries/

And a search of our GT showed the currently in use tag in 105X_dataRun2_trackerAlignment2017_v1 is DTAlignment_v14_offline.

## Adding in our new DBs

Ok, now we want all the stuff in DTAlignment_v14_offline, but replace 297049-307082 with new stuff. 

So lets get the first part of the tag to work with localy:

`conddb_import -c sqlite_file:data_DT_short.db -f frontier://FrontierProd/CMS_CONDITIONS -i DTAlignment_v14_offline -t DTAlignmentRcd -b 0 -e 297049`

`conddb --db data_DT_short.db list DTAlignmentRcd `

You will see a list of Runs, Payloads, and Object Types. You should see it stops before 297049

Ok, now lets append our new DBs at the right spot:

`conddb_import -c sqlite:data_DT_short.db -f  sqlite:data_DT-1100-111111_2017UL_IOV1_CMSSW105_JSON-297099-300817_dataRun2_MuAl_v2_01.db -i DTAlignmentRcd -t DTAlignmentRcd -b 297049 -e 300817`
`conddb_import -c sqlite:data_DT_short.db -f  sqlite:data_DT-1100-111111_2017UL_IOV2_CMSSW105_JSON-302131-304000_dataRun2_MuAl_v1_01.db -i DTAlignmentRcd -t DTAlignmentRcd -b 300817 -e 304000`
`conddb_import -c sqlite:data_DT_short.db -f  sqlite:data_DT-1100-111111_2017UL_IOV3_CMSSW105_JSON-304062-305967_dataRun2_MuAl_v1_01.db -i DTAlignmentRcd -t DTAlignmentRcd -b 304000`

Trying this again:
`conddb --db data_DT_short.db list DTAlignmentRcd `

You should see new tags added in. Now lets add 2018 back in by downloading the after 2017 IOVs:

`conddb_import -c sqlite_file:data_DT_2018.db -f frontier://FrontierProd/CMS_CONDITIONS -i DTAlignment_v14_offline -t DTAlignmentRcd -b 307082`

`conddb --db data_DT_2018.db list DTAlignmentRcd`

`conddb_import -c sqlite:data_DT_short.db -f  sqlite:data_DT_2018.db -i DTAlignmentRcd -t DTAlignmentRcd`

Looking at whats in data_DT_short.db again, we should see the whole history, with new IOVs in the right spots. 

`conddb --db data_DT_short.db list DTAlignmentRcd `

Try `conddb diff DTAlignment_v14_offline DTAlignmentRcd --destdb data_DT_short.db` to see the difference in the new tag. This is formatted terribly here, damn markdown, but it gets the point across, [1, 297049)  and [307082, Infinity) is the same as before. 

>Range               pro::DTAlignment_v14_offline Payload      data_DT_short.db::DTAlignmentRcd Payload

>------------------  ----------------------------------------  ----------------------------------------

>[1, 297049)         =                                         =

>[297049, 300817)    cbbf431b2ad8aab5d570070bd889d9c04fc21311  a96ff5d1c0695c474424099048dd30253be30877

>[300817, 302131)    cbbf431b2ad8aab5d570070bd889d9c04fc21311  113e8bcb0d359ba5714a961909c47c4564d3dd7d

>[302131, 304000)    2e8d0cea957f4855541d0209b69404ccf23509a8  113e8bcb0d359ba5714a961909c47c4564d3dd7d

>[304000, 307082)    2e8d0cea957f4855541d0209b69404ccf23509a8  83998ac5dd182c22e7dde0bc33edbe1357258aeb

>[307082, Infinity)  =                                         =


## Uploading conditions

Now, just type in `uploadConditions.py data_DT_short.db`. And it will guide you through the upload process
Here are the details:

We are uploading to prod, hence oracle://cms_orcon_prod/CMS_CONDITIONS

We are making a new destination tag: DTAlignment_2017_UL_v1

InputTag is DTAlignmentRcd

The IOVs are specified, so null since.

Make your userText descriptive. 

`
{
    "destinationDatabase": "oracle://cms_orcon_prod/CMS_CONDITIONS",
    "destinationTags": {
        "DTAlignment_2017_UL_v2": {}
    },
    "inputTag": "DTAlignmentRcd",
    "since": null,
    "userText": "2017 UL ReReco DTAlignmentRcd"
}`

Ok, now go to conddb and search for your new tag "DTAlignmentRcd"

https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/DTAlignment_2017_UL_v2

Check the details are the same. Do the IOVs match? Do the Payloads match?

# CSCs and so on:

CSC:
CSCAlignment_v12_offline
CSCAlignmentRcd

Since: Run   Insertion Time       Payload                                   Object Type
-----------  -------------------  ----------------------------------------  -----------
1            2017-11-14 21:16:05  026fe1ec9ee55023890fda434bae581302838833  Alignments
126000       2017-11-14 21:16:05  bbb4c95ed02de6c5531fbdd4a569ef4613f056bf  Alignments
157866       2017-11-14 21:16:05  e95d92cd4c845ea008b1be75faeae5018ad91ebc  Alignments
185189       2017-11-14 21:16:05  5c65c6dcfc597cc4a7af16c3db3efa958c0b3087  Alignments
250933       2017-11-14 21:16:05  d41465cae4d75b4054822a21df6af8a330091a1a  Alignments
271952       2017-11-14 21:16:05  8c6841aaf4fb53cfcf3aec57aa630a19eccc6013  Alignments
293466       2017-11-14 21:19:22  0ab8834ad8d67a4bf73311be521ccee6cb6b71d7  Alignments
302131       2017-11-14 21:19:49  684e4a7182abeebfe6b9dddd5ce41ac54e2059f2  Alignments
313041       2018-09-13 21:15:01  25c002b179e37876ee27f49e35b119ff92105bc6  Alignments
316505       2018-09-13 21:16:48  1a0fa56feced18db97bce14970fd5c959a19f350  Alignments
318228       2018-09-13 21:18:27  8c94a8981f499e0e56cd2ece50fdfb1da7527bd3  Alignments

conddb_import -c sqlite_file:data_CSC_short.db -f frontier://FrontierProd/CMS_CONDITIONS -i CSCAlignment_v12_offline -t CSCAlignmentRcd -b 0 -e 297049

conddb --db data_CSC_short.db list CSCAlignmentRcd



data_CSC-1100-110001_2017UL_IOV1_CMSSW105_JSON-297099-300817_dataRun2_MuAl_v1_01.db
data_CSC-1100-110001_2017UL_IOV2_CMSSW105_JSON-302131-304000_dataRun2_MuAl_v1_01.db
data_CSC-1100-110001_2017UL_IOV3_CMSSW105_JSON-304062-305967_dataRun2_MuAl_v1_01.db

conddb_import -c sqlite:data_CSC_short.db -f  sqlite:data_CSC-1100-110001_2017UL_IOV1_CMSSW105_JSON-297099-300817_dataRun2_MuAl_v1_01.db -i CSCAlignmentRcd -t CSCAlignmentRcd -b 297049 -e 300817
conddb_import -c sqlite:data_CSC_short.db -f  sqlite:data_CSC-1100-110001_2017UL_IOV2_CMSSW105_JSON-302131-304000_dataRun2_MuAl_v1_01.db -i CSCAlignmentRcd -t CSCAlignmentRcd -b 300817 -e 304000
conddb_import -c sqlite:data_CSC_short.db -f  sqlite:data_CSC-1100-110001_2017UL_IOV3_CMSSW105_JSON-304062-305967_dataRun2_MuAl_v1_01.db -i CSCAlignmentRcd -t CSCAlignmentRcd -b 304000 


uploadConditions.py data_CSC_short.db

{
    "destinationDatabase": "oracle://cms_orcon_prod/CMS_CONDITIONS",
    "destinationTags": {
        "CSCAlignment_2017_UL_v1": {}
    },
    "inputTag": "CSCAlignmentRcd",
    "since": null,
    "userText": "2017 UL ReReco CSCAlignmentRcd"
}

https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/CSCAlignment_2017_UL_v1

conddb_import -c sqlite_file:data_CSC_2018.db -f frontier://FrontierProd/CMS_CONDITIONS -i CSCAlignment_v12_offline -t CSCAlignmentRcd -b 307082 

conddb --db data_CSC_2018.db list CSCAlignmentRcd



GPR:
GlobalAlignment_v12_offline
GlobalPositionRcd

Since: Run   Insertion Time       Payload                                   Object Type
-----------  -------------------  ----------------------------------------  -----------
1            2017-11-14 21:31:02  bebab3b872ed1374f553b40874eabeed7083bc68  Alignments
111462       2017-11-14 21:31:02  f11ab0bbcc7a5a62bd7cedd16abef7237296af5a  Alignments
125597       2017-11-14 21:31:02  715c012706896ec0f544aa98db2ac01298a998de  Alignments
125913       2017-11-14 21:31:02  ac4ea80e58fc9916c0ec040021710baec5b6dbee  Alignments
126000       2017-11-14 21:31:02  29ae6df8edf5529a71539f6fb9bde1737d5e15f0  Alignments
157866       2017-11-14 21:31:02  1fed0c079b602f496c143f9053938ad34b94aee4  Alignments
185189       2017-11-14 21:31:02  a4fa987fd3e5fce7709bd57bd25c01969de134f1  Alignments
233238       2017-11-14 21:31:02  682477060c27c698b3e346e58d18c175afebe073  Alignments
250933       2017-11-14 21:31:02  68163d6221b5ca1e76ab8aeb0f987c74ddb14373  Alignments
271952       2017-11-14 21:31:02  7f794ee33f398dc10431fbf459d328cf167c1c13  Alignments
293466       2017-11-14 21:34:06  a38e5ed21b79a3b50efd7ff735cc054f070e4415  Alignments
302131       2017-11-14 21:36:13  41669f34eb927bf1468e66abc56a850d581d573a  Alignments
313041       2018-09-13 21:41:34  fff98d5a97b8d878768307bd09cdcf240032db2e  Alignments
316505       2018-09-13 21:42:57  bef45457fb880d74615ec85c01329311638923ae  Alignments
318228       2018-09-13 21:44:17  838199b3db3098213f4648a9a59144af8db631eb  Alignments

GPR_Apr26_2019_SW1060_GTRun2_TrAl2017_IOV1_dL4_iter1.db
GPR_Apr26_2019_SW1060_GTRun2_TrAl2017_IOV2_dL4_iter1.db
GPR_Apr27_2019_SW1060_GTRun2_TrAl2017_IOV3_dL4_iter1.db

conddb_import -c sqlite_file:data_GPR_short.db -f frontier://FrontierProd/CMS_CONDITIONS -i GlobalAlignment_v12_offline -t GlobalPositionRcd -b 0 -e 297049

conddb --db data_GPR_short.db list GlobalPositionRcd



GPR_Apr26_2019_SW1060_GTRun2_TrAl2017_IOV1_dL4_iter1.db
GPR_Apr26_2019_SW1060_GTRun2_TrAl2017_IOV2_dL4_iter1.db
GPR_Apr27_2019_SW1060_GTRun2_TrAl2017_IOV3_dL4_iter1.db

conddb_import -c sqlite:data_GPR_short.db -f  sqlite:GPR_Apr26_2019_SW1060_GTRun2_TrAl2017_IOV1_dL4_iter1.db -i IdealGeometry -t GlobalPositionRcd -b 297049 -e 300817
conddb_import -c sqlite:data_GPR_short.db -f  sqlite:GPR_Apr26_2019_SW1060_GTRun2_TrAl2017_IOV2_dL4_iter1.db -i IdealGeometry -t GlobalPositionRcd -b 300817 -e 304000
conddb_import -c sqlite:data_GPR_short.db -f  sqlite:GPR_Apr27_2019_SW1060_GTRun2_TrAl2017_IOV3_dL4_iter1.db -i IdealGeometry -t GlobalPositionRcd -b 304000 


GlobalAlignment_2017_UL_v1

uploadConditions.py data_GPR_short.db

{
    "destinationDatabase": "oracle://cms_orcon_prod/CMS_CONDITIONS",
    "destinationTags": {
        "GlobalAlignment_2017_UL_v1": {}
    },
    "inputTag": "GlobalPositionRcd",
    "since": null,
    "userText": "2017 UL ReReco GlobalPositionRcd"
}

https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/GlobalAlignment_2017_UL_v1

conddb_import -c sqlite_file:data_GPR_2018.db -f frontier://FrontierProd/CMS_CONDITIONS -i GlobalAlignment_v12_offline -t GlobalPositionRcd -b 307082 

conddb --db data_GPR_2018.db list GlobalPositionRcd

