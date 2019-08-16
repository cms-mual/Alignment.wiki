
IOV1: 313041 - 320376

IOV2: 320377 - 322602

IOV3: 322603



GPR

latest tag: GlobalAlignment_2017_UL_v1

GPR_Aug03_2019_SW1060_GT106X_dataRun2_newTkAl_v18_IOV1_dL_iter2.db

GPR_Aug03_2019_SW1060_GT106X_dataRun2_newTkAl_v18_IOV2_dL_iter1.db

GPR_Aug03_2019_SW1060_GT106X_dataRun2_newTkAl_v18_IOV3_dL_iter1.db


conddb_import -c sqlite_file:data_GPR_short.db -f frontier://FrontierProd/CMS_CONDITIONS -i GlobalAlignment_2017_UL_v1 -t GlobalPositionRcd -b 0 -e 313040

conddb --db data_GPR_short.db list GlobalPositionRcd

[2019-08-16 21:09:27,781] INFO: Connecting to data_GPR_short.db [sqlite:///data_GPR_short.db]
[2019-08-16 21:09:27,848] INFO: Listing with a limit of 500 IOVs, starting from the highest since. If you need to see more, please increase the limit of returned results.
Since: Run   Insertion Time              Payload                                   Object Type
-----------  --------------------------  ----------------------------------------  -----------
1            2019-08-16 19:09:21.057154  bebab3b872ed1374f553b40874eabeed7083bc68  Alignments
111462       2019-08-16 19:09:21.060969  f11ab0bbcc7a5a62bd7cedd16abef7237296af5a  Alignments
125597       2019-08-16 19:09:21.064663  715c012706896ec0f544aa98db2ac01298a998de  Alignments
125913       2019-08-16 19:09:21.068308  ac4ea80e58fc9916c0ec040021710baec5b6dbee  Alignments
126000       2019-08-16 19:09:21.069602  29ae6df8edf5529a71539f6fb9bde1737d5e15f0  Alignments
157866       2019-08-16 19:09:21.070616  1fed0c079b602f496c143f9053938ad34b94aee4  Alignments
185189       2019-08-16 19:09:21.071584  a4fa987fd3e5fce7709bd57bd25c01969de134f1  Alignments
233238       2019-08-16 19:09:21.075150  682477060c27c698b3e346e58d18c175afebe073  Alignments
250933       2019-08-16 19:09:21.076173  68163d6221b5ca1e76ab8aeb0f987c74ddb14373  Alignments
271952       2019-08-16 19:09:21.077492  7f794ee33f398dc10431fbf459d328cf167c1c13  Alignments
293466       2019-08-16 19:09:21.078392  a38e5ed21b79a3b50efd7ff735cc054f070e4415  Alignments
297049       2019-08-16 19:09:21.079551  cf403b0b4391bdc6b4d949c5da740a4631a33cd9  Alignments
300817       2019-08-16 19:09:21.080527  9c82ef40a18decc7de1300c5340f43c3ec9d9547  Alignments
304000       2019-08-16 19:09:21.081569  cc19d5f61e7ee5ec19a6f8bc50a3e07abff9269f  Alignments
307082       2019-08-16 19:09:21.082595  41669f34eb927bf1468e66abc56a850d581d573a  Alignments

conddb_import -c sqlite:data_GPR_short.db -f sqlite:GPR_Aug03_2019_SW1060_GT106X_dataRun2_newTkAl_v18_IOV1_dL_iter2.db -i IdealGeometry -t GlobalPositionRcd -b 313041  -e 320376

conddb_import -c sqlite:data_GPR_short.db -f sqlite:GPR_Aug03_2019_SW1060_GT106X_dataRun2_newTkAl_v18_IOV2_dL_iter1.db -i IdealGeometry -t GlobalPositionRcd -b 320377  -e 322602

conddb_import -c sqlite:data_GPR_short.db -f sqlite:GPR_Aug03_2019_SW1060_GT106X_dataRun2_newTkAl_v18_IOV3_dL_iter1.db -i IdealGeometry -t GlobalPositionRcd -b 322603  

https://cms-conddb.cern.ch/cmsDbBrowser/list/Prod/tags/GlobalAlignment_2018_UL_v1

