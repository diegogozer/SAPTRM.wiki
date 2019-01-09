# RAPIs
RAPIs represent another option to extend your own reports and SAP queries.

RAPIs are based on the same selection algorithms as the logical databases of SAP Treasury and Risk Management; however, they are designed to carry out specific tasks. From the technical perspective, RAPIs are released function modules that are contained in function group `FTI_LDB_RAPI`.

You can find them using the Object Navigator transaction (Transaction SE80).

## Evaluation of transaction management

The following four RAPIs are available for analyzing transaction management data:


* `FTI_LDB_GET_OTC_DEAL1_DATA`
* `FTI_LDB_GET_OTC_DEAL2_DATA`
* `FTI_LDB_GET_SECURITY_DEAL1`
* FTI_LDB_GET_SWAP_DETAILS

## Evaluation of position management

These RAPIs are based on the selection algorithms of logical database FTI_TR_DEALS. The following RAPIs are available to evaluate data of position management:


* `FTI_LDB_GET_POS_DATA` 
* `FTI_LDB_GET_POS_DATA_BY_UID` 
* `FTI_LDB_GET_SUBPOS_DATA_BY_UID` 
* `FTI_LDB_GET_LOAN_DATA`

## Evaluation of Hedge Accounting for Exposures

The RAPIs utilize the algorithms of the logical database FTI_TR_POSITIONS. 

The following two RAPIs are available for analyzing data from Hedge Accounting for Exposures:

* `FTI_LDB_GET_HM_DATA_BY_HEDGE` 
* `FTI_LDB_GET_HM_DATA_GENERAL`

With the `FTI_LDB_GET_THX_DATA_BY_HREL` RAPI, you can determine information on Hedge Accounting for Positions.