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

Try `conddb diff DTAlignment_v14_offline DTAlignmentRcd --destdb data_DT_short.db` to see the difference in the new tag. 

> Range               pro::DTAlignment_v14_offline Payload      data_DT_short.db::DTAlignmentRcd Payload
> ------------------  ----------------------------------------  ----------------------------------------
> [1, 297049)         =                                         =
> [297049, 300817)    cbbf431b2ad8aab5d570070bd889d9c04fc21311  a96ff5d1c0695c474424099048dd30253be30877
> [300817, 302131)    cbbf431b2ad8aab5d570070bd889d9c04fc21311  113e8bcb0d359ba5714a961909c47c4564d3dd7d
> [302131, 304000)    2e8d0cea957f4855541d0209b69404ccf23509a8  113e8bcb0d359ba5714a961909c47c4564d3dd7d
> [304000, 307082)    2e8d0cea957f4855541d0209b69404ccf23509a8  83998ac5dd182c22e7dde0bc33edbe1357258aeb
> [307082, Infinity)  =                                         =