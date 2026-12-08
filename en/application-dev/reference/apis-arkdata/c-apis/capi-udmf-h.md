# udmf.h

## Overview

Defines the APIs, data structs, and enums for accessing the UDMF. If the parameter type is char*, the string must end with a null character ('\0').

**Library**: libudmf.so

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Related module**: [UDMF](capi-arkdata-udmf.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md) | OH_UdmfData | Defines a struct for a unified data object. |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) | OH_UdmfRecord | Defines a struct for a data record in a unified data object. |
| [OH_UdmfRecordProvider](capi-udmf-oh-udmfrecordprovider.md) | OH_UdmfRecordProvider | Defines the data record provider in a unified data object. |
| [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md) | OH_UdmfProperty | Defines a struct for a data record property in a unified data object. |
| [OH_Udmf_ProgressInfo](capi-udmf-oh-udmf-progressinfo.md) | OH_Udmf_ProgressInfo | Defines a struct for progress information. |
| [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md) | OH_UdmfGetDataParams | Defines a struct for the parameters used to obtain UDMF data asynchronously. |
| [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md) | OH_UdmfOptions | Defines the optional parameters for data operations. |
| [OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md) | OH_UdmfDataLoadParams | Defines a struct for data loading parameters. |
| [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md) | OH_UdmfDataLoadInfo | Defines a struct for the data loading information. |
| [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) | OH_UDMF_Summary | Summarizes the data information of the **unifiedData** object, including the data type and size. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [Udmf_Intention](#udmf_intention) | Udmf_Intention | Describe the intention type of the udmf. |
| [Udmf_ShareOption](#udmf_shareoption) | Udmf_ShareOption | Describe intra-device usage range type enumeration. |
| [Udmf_FileConflictOptions](#udmf_fileconflictoptions) | Udmf_FileConflictOptions | Describe the types of file conflict options when getting data from the udmf. |
| [Udmf_ProgressIndicator](#udmf_progressindicator) | Udmf_ProgressIndicator | Describe the types of progress indicator when getting data from the udmf. |
| [Udmf_Visibility](#udmf_visibility) | Udmf_Visibility | Describe the visibility range of data |

### Macros

| Name | Description |
| -- | -- |
| UDMF_KEY_BUFFER_LEN (512) | Minimum space length of the unique identifier of a unified data object.<br>**Since**: 12 |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void (\*OH_Udmf_DataProgressListener)(OH_Udmf_ProgressInfo\* progressInfo, OH_UdmfData\* data)](#oh_udmf_dataprogresslistener) | OH_Udmf_DataProgressListener | Defines the callback used to return progress information and data. When using it, check whether a null pointer is returned. Data is returned only when the progress reaches 100%. |
| [typedef OH_UdmfData\* (\*OH_Udmf_DataLoadHandler)(OH_UdmfDataLoadInfo\* acceptableInfo)](#oh_udmf_dataloadhandler) | OH_Udmf_DataLoadHandler | Indicates the callback function for loading data. |
| [OH_UdmfData\* OH_UdmfData_Create()](#oh_udmfdata_create) | - | Creates an [OH_UdmfData](capi-udmf-oh-udmfdata.md) pointer and its instance. When the pointer is no longer needed, use OH_UdmfData_Destroy to destroy the instance; otherwise, memory leaks may occur. |
| [void OH_UdmfData_Destroy(OH_UdmfData\* pThis)](#oh_udmfdata_destroy) | - | Destroy a pointer that points to the [OH_UdmfData](capi-udmf-oh-udmfdata.md) instance. |
| [int OH_UdmfData_AddRecord(OH_UdmfData\* pThis, OH_UdmfRecord\* record)](#oh_udmfdata_addrecord) | - | Add one {OH_UdmfRecord} record to the [OH_UdmfData](capi-udmf-oh-udmfdata.md) data. |
| [bool OH_UdmfData_HasType(OH_UdmfData\* pThis, const char\* type)](#oh_udmfdata_hastype) | - | Check whether the type exists in the [OH_UdmfData](capi-udmf-oh-udmfdata.md) data. |
| [char\*\* OH_UdmfData_GetTypes(OH_UdmfData\* pThis, unsigned int\* count)](#oh_udmfdata_gettypes) | - | Get all types in the [OH_UdmfData](capi-udmf-oh-udmfdata.md) data. |
| [OH_UdmfRecord\*\* OH_UdmfData_GetRecords(OH_UdmfData\* pThis, unsigned int\* count)](#oh_udmfdata_getrecords) | - | Get all records in the [OH_UdmfData](capi-udmf-oh-udmfdata.md) data. |
| [typedef void (\*UdmfData_Finalize)(void\* context)](#udmfdata_finalize) | UdmfData_Finalize | Defines the callback function used free the context. |
| [OH_UdmfRecordProvider\* OH_UdmfRecordProvider_Create()](#oh_udmfrecordprovider_create) | - | Creates an [OH_UdmfRecordProvider](capi-udmf-oh-udmfrecordprovider.md) instance. |
| [int OH_UdmfRecordProvider_Destroy(OH_UdmfRecordProvider\* provider)](#oh_udmfrecordprovider_destroy) | - | Destroy an [OH_UdmfRecordProvider](capi-udmf-oh-udmfrecordprovider.md) instance. |
| [typedef void\* (\*OH_UdmfRecordProvider_GetData)(void\* context, const char\* type)](#oh_udmfrecordprovider_getdata) | OH_UdmfRecordProvider_GetData | Defines a callback function used to obtain data by type. |
| [int OH_UdmfRecordProvider_SetData(OH_UdmfRecordProvider\* provider, void\* context, const OH_UdmfRecordProvider_GetData callback, const UdmfData_Finalize finalize)](#oh_udmfrecordprovider_setdata) | - | Sets a callback function to obtain data. |
| [OH_UdmfRecord\* OH_UdmfRecord_Create()](#oh_udmfrecord_create) | - | Creates a pointer to the instance of the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md), it's relate with UDS data. |
| [void OH_UdmfRecord_Destroy(OH_UdmfRecord\* pThis)](#oh_udmfrecord_destroy) | - | Destroy a pointer that points to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [int OH_UdmfRecord_AddGeneralEntry(OH_UdmfRecord\* pThis, const char\* typeId, unsigned char\* entry, unsigned int count)](#oh_udmfrecord_addgeneralentry) | - | Adds user-defined general data to a unified data record [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). This API cannot be used for defined UDS types (such as PlainText, Link, and Pixelmap). |
| [int OH_UdmfRecord_AddPlainText(OH_UdmfRecord\* pThis, OH_UdsPlainText\* plainText)](#oh_udmfrecord_addplaintext) | - | Add one {OH_UdsPlainText} data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_AddHyperlink(OH_UdmfRecord\* pThis, OH_UdsHyperlink\* hyperlink)](#oh_udmfrecord_addhyperlink) | - | Add one {OH_UdsHyperlink} data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_AddHtml(OH_UdmfRecord\* pThis, OH_UdsHtml\* html)](#oh_udmfrecord_addhtml) | - | Add one {OH_UdsHtml} data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_AddAppItem(OH_UdmfRecord\* pThis, OH_UdsAppItem\* appItem)](#oh_udmfrecord_addappitem) | - | Add one {OH_UdsAppItem} data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_AddFileUri(OH_UdmfRecord\* pThis, OH_UdsFileUri\* fileUri)](#oh_udmfrecord_addfileuri) | - | Add one {OH_UdsFileUri} data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_AddPixelMap(OH_UdmfRecord\* pThis, OH_UdsPixelMap\* pixelMap)](#oh_udmfrecord_addpixelmap) | - | Add one {OH_UdsPixelMap} data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_AddArrayBuffer(OH_UdmfRecord\* record, const char\* type, OH_UdsArrayBuffer\* buffer)](#oh_udmfrecord_addarraybuffer) | - | Add one [OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md) data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_AddContentForm(OH_UdmfRecord\* pThis, OH_UdsContentForm\* contentForm)](#oh_udmfrecord_addcontentform) | - | Add one [OH_UdsContentForm](capi-udmf-oh-udscontentform.md) data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [char\*\* OH_UdmfRecord_GetTypes(OH_UdmfRecord\* pThis, unsigned int\* count)](#oh_udmfrecord_gettypes) | - | Get all types in the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_GetGeneralEntry(OH_UdmfRecord\* pThis, const char\* typeId, unsigned char\*\* entry, unsigned int\* count)](#oh_udmfrecord_getgeneralentry) | - | Get one entry data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_GetPlainText(OH_UdmfRecord\* pThis, OH_UdsPlainText\* plainText)](#oh_udmfrecord_getplaintext) | - | Get one {OH_UdsPlainText} data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_GetHyperlink(OH_UdmfRecord\* pThis, OH_UdsHyperlink\* hyperlink)](#oh_udmfrecord_gethyperlink) | - | Get one {OH_UdsHyperlink} data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_GetHtml(OH_UdmfRecord\* pThis, OH_UdsHtml\* html)](#oh_udmfrecord_gethtml) | - | Get one {OH_UdsHtml} data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_GetAppItem(OH_UdmfRecord\* pThis, OH_UdsAppItem\* appItem)](#oh_udmfrecord_getappitem) | - | Get one {OH_UdsAppItem} data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_GetFileUri(OH_UdmfRecord\* pThis, OH_UdsFileUri\* fileUri)](#oh_udmfrecord_getfileuri) | - | Get one {OH_UdsFileUri} data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_GetPixelMap(OH_UdmfRecord\* pThis, OH_UdsPixelMap\* pixelMap)](#oh_udmfrecord_getpixelmap) | - | Get one {OH_UdsPixelMap} data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_SetProvider(OH_UdmfRecord\* pThis, const char\* const\* types, unsigned int count, OH_UdmfRecordProvider\* provider)](#oh_udmfrecord_setprovider) | - | Set the data provider of the types. |
| [int OH_UdmfRecord_GetArrayBuffer(OH_UdmfRecord\* record, const char\* type, OH_UdsArrayBuffer\* buffer)](#oh_udmfrecord_getarraybuffer) | - | Get one [OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md) data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfRecord_GetContentForm(OH_UdmfRecord\* pThis, OH_UdsContentForm\* contentForm)](#oh_udmfrecord_getcontentform) | - | Get one [OH_UdsContentForm](capi-udmf-oh-udscontentform.md) data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record. |
| [int OH_UdmfData_GetPrimaryPlainText(OH_UdmfData\* data, OH_UdsPlainText\* plainText)](#oh_udmfdata_getprimaryplaintext) | - | Get primary [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md) data from the [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| [int OH_UdmfData_GetPrimaryHtml(OH_UdmfData\* data, OH_UdsHtml\* html)](#oh_udmfdata_getprimaryhtml) | - | Get one [OH_UdsHtml](capi-udmf-oh-udshtml.md) data from the [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| [int OH_UdmfData_GetRecordCount(OH_UdmfData\* data)](#oh_udmfdata_getrecordcount) | - | Get the count of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) in the [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| [OH_UdmfRecord\* OH_UdmfData_GetRecord(OH_UdmfData\* data, unsigned int index)](#oh_udmfdata_getrecord) | - | Get the record of the specified index from the [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| [bool OH_UdmfData_IsLocal(OH_UdmfData\* data)](#oh_udmfdata_islocal) | - | Checks whether the UDMF data is from a local device. |
| [OH_UdmfProperty\* OH_UdmfProperty_Create(OH_UdmfData\* unifiedData)](#oh_udmfproperty_create) | - | Creates a pointer to the instance of the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md) from a [OH_UdmfData](capi-udmf-oh-udmfdata.md) data. |
| [void OH_UdmfProperty_Destroy(OH_UdmfProperty\* pThis)](#oh_udmfproperty_destroy) | - | Destroy a pointer that points to the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md) instance. |
| [const char\* OH_UdmfProperty_GetTag(OH_UdmfProperty\* pThis)](#oh_udmfproperty_gettag) | - | Get tag value from the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| [int64_t OH_UdmfProperty_GetTimestamp(OH_UdmfProperty\* pThis)](#oh_udmfproperty_gettimestamp) | - | Get timestamp value from the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| [Udmf_ShareOption OH_UdmfProperty_GetShareOption(OH_UdmfProperty\* pThis)](#oh_udmfproperty_getshareoption) | - | Get share option value from the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| [int OH_UdmfProperty_GetExtrasIntParam(OH_UdmfProperty\* pThis, const char\* key, int defaultValue)](#oh_udmfproperty_getextrasintparam) | - | Get integer value by key from the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| [const char\* OH_UdmfProperty_GetExtrasStringParam(OH_UdmfProperty\* pThis, const char\* key)](#oh_udmfproperty_getextrasstringparam) | - | Get tag value from the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| [int OH_UdmfProperty_SetTag(OH_UdmfProperty\* pThis, const char\* tag)](#oh_udmfproperty_settag) | - | Set tag value to [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md) . |
| [int OH_UdmfProperty_SetShareOption(OH_UdmfProperty\* pThis, Udmf_ShareOption option)](#oh_udmfproperty_setshareoption) | - | Set Udmf_ShareOption value to [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| [int OH_UdmfProperty_SetExtrasIntParam(OH_UdmfProperty\* pThis, const char\* key, int param)](#oh_udmfproperty_setextrasintparam) | - | Set extras param to [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| [int OH_UdmfProperty_SetExtrasStringParam(OH_UdmfProperty\* pThis, const char\* key, const char\* param)](#oh_udmfproperty_setextrasstringparam) | - | Set extras param to [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| [int OH_UdmfProperty_SetAuthPermission(OH_UdmfProperty\* pThis, uint32_t authPolicy)](#oh_udmfproperty_setauthpermission) | - | Set auth permission to the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| [OH_UdmfOptions\* OH_UdmfOptions_Create()](#oh_udmfoptions_create) | - | Creates a pointer to the instance of the [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| [void OH_UdmfOptions_Destroy(OH_UdmfOptions\* pThis)](#oh_udmfoptions_destroy) | - | Destroy the heap memory pointed to by the pointer of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). Note that this function cannot be called repeatedly for the same pointer. |
| [const char\* OH_UdmfOptions_GetKey(OH_UdmfOptions\* pThis)](#oh_udmfoptions_getkey) | - | Get key from the [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| [int OH_UdmfOptions_SetKey(OH_UdmfOptions\* pThis, const char\* key)](#oh_udmfoptions_setkey) | - | Set the key to the [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| [Udmf_Intention OH_UdmfOptions_GetIntention(OH_UdmfOptions\* pThis)](#oh_udmfoptions_getintention) | - | Get intention from the [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| [int OH_UdmfOptions_SetIntention(OH_UdmfOptions\* pThis, Udmf_Intention intention)](#oh_udmfoptions_setintention) | - | Set intention value to [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| [int OH_UdmfOptions_Reset(OH_UdmfOptions\* pThis)](#oh_udmfoptions_reset) | - | Reset [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md) to default. |
| [Udmf_Visibility OH_UdmfOptions_GetVisibility(OH_UdmfOptions\* pThis)](#oh_udmfoptions_getvisibility) | - | Get visibility from the [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| [int OH_UdmfOptions_SetVisibility(OH_UdmfOptions\* pThis, Udmf_Visibility visibility)](#oh_udmfoptions_setvisibility) | - | Set visibility value to [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| [OH_UDMF_Summary \*OH_UDMF_CreateSummary(void)](#oh_udmf_createsummary) | - | Creates an [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) instance. |
| [void OH_UDMF_DestroySummary(OH_UDMF_Summary \*summary)](#oh_udmf_destroysummary) | - | Destroy the heap memory pointed to by the pointer of [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md). Note that this function cannot be called repeatedly for the same pointer. |
| [int OH_UDMF_GetSummaryOverviewTypes(const OH_UDMF_Summary \*summary, const char \*const \*\*types, int64_t \*count)](#oh_udmf_getsummaryoverviewtypes) | - | Gets all data types in the overview of an [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) instance.<br> The returned array and strings are owned by summary. The caller must not modify or free them. They remain valid until summary is destroyed by [OH_UDMF_DestroySummary](capi-udmf-h.md#oh_udmf_destroysummary). Each returned data type is a non-empty NUL-terminated UTF-8 string. The order of the returned data types is unspecified. If the overview is empty, *types is nullptr and *count is 0. |
| [int OH_UDMF_GetSummaryOverviewSize(const OH_UDMF_Summary \*summary, const char \*type, int64_t \*dataSize)](#oh_udmf_getsummaryoverviewsize) | - | Gets the data size associated with a data type in the overview of an [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) instance. |
| [int OH_UDMF_GetSummaryFilenameExtensions(const OH_UDMF_Summary \*summary, const char \*const \*\*filenameExtensions, int64_t \*count)](#oh_udmf_getsummaryfilenameextensions) | - | Gets all file name extensions in an [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) instance.<br> Each returned extension includes the leading period and uses lowercase ASCII letters, and is a non-empty NUL-terminated string. The returned array and strings are owned by summary. The caller must not modify or free them. They remain valid until summary is destroyed by [OH_UDMF_DestroySummary](capi-udmf-h.md#oh_udmf_destroysummary) or until the summary is populated again successfully. If no valid file name extension is available, *filenameExtensions is nullptr and *count is 0. |
| [int OH_Udmf_GetUnifiedData(const char\* key, Udmf_Intention intention, OH_UdmfData\* unifiedData)](#oh_udmf_getunifieddata) | - | Get [OH_UdmfData](capi-udmf-oh-udmfdata.md) data from udmf database. |
| [int OH_Udmf_GetUnifiedDataByOptions(OH_UdmfOptions\* options, OH_UdmfData\*\* dataArray, unsigned int\* dataSize)](#oh_udmf_getunifieddatabyoptions) | - | Get [OH_UdmfData](capi-udmf-oh-udmfdata.md) data array from udmf database by intention. |
| [int OH_Udmf_SetUnifiedData(Udmf_Intention intention, OH_UdmfData\* unifiedData, char\* key, unsigned int keyLen)](#oh_udmf_setunifieddata) | - | Set [OH_UdmfData](capi-udmf-oh-udmfdata.md) data to database. |
| [int OH_Udmf_SetUnifiedDataByOptions(OH_UdmfOptions\* options, OH_UdmfData\* unifiedData, char\* key, unsigned int keyLen)](#oh_udmf_setunifieddatabyoptions) | - | Set [OH_UdmfData](capi-udmf-oh-udmfdata.md) data to database with options. |
| [int OH_Udmf_UpdateUnifiedData(OH_UdmfOptions\* options, OH_UdmfData\* unifiedData)](#oh_udmf_updateunifieddata) | - | Update [OH_UdmfData](capi-udmf-oh-udmfdata.md) data to database with options. |
| [int OH_Udmf_DeleteUnifiedData(OH_UdmfOptions\* options, OH_UdmfData\*\* dataArray, unsigned int\* dataSize)](#oh_udmf_deleteunifieddata) | - | Delete [OH_UdmfData](capi-udmf-oh-udmfdata.md) data of database with options. |
| [OH_UdmfData\* OH_UDMF_GetDataElementAt(OH_UdmfData\*\* dataArray, unsigned int index)](#oh_udmf_getdataelementat) | - | Gets the pointer to the element at the specified index from the input array. |
| [void OH_Udmf_DestroyDataArray(OH_UdmfData\*\* dataArray, unsigned int dataSize)](#oh_udmf_destroydataarray) | - | Destroy data array memory. |
| [int OH_UdmfProgressInfo_GetProgress(OH_Udmf_ProgressInfo\* progressInfo)](#oh_udmfprogressinfo_getprogress) | - | Gets the progress from the {@OH_Udmf_ProgressInfo}. |
| [int OH_UdmfProgressInfo_GetStatus(OH_Udmf_ProgressInfo\* progressInfo)](#oh_udmfprogressinfo_getstatus) | - | Gets the status from the {@OH_Udmf_ProgressInfo}. |
| [OH_UdmfGetDataParams\* OH_UdmfGetDataParams_Create()](#oh_udmfgetdataparams_create) | - | Creates a pointer to the instance of the [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md). |
| [void OH_UdmfGetDataParams_Destroy(OH_UdmfGetDataParams\* pThis)](#oh_udmfgetdataparams_destroy) | - | Destroy a pointer that points to an instance of [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md). |
| [void OH_UdmfGetDataParams_SetDestUri(OH_UdmfGetDataParams\* params, const char\* destUri)](#oh_udmfgetdataparams_setdesturi) | - | Sets the destination path in an asynchronous request parameter {@OH_UdmfGetDataParams}.If the destination path is set, file-type data is copied to the specified path, and the file-type data obtained in the callback is replaced with the URI of the destination path. If the destination path is not set, no file copy is performed, and the file-type data obtained in the callback is the URI of the source path. If the application involves complex file processing policies or needs to copy files to multiple paths, it is recommended not to set this parameter and let the application handle the file copy. |
| [void OH_UdmfGetDataParams_SetFileConflictOptions(OH_UdmfGetDataParams\* params, const Udmf_FileConflictOptions options)](#oh_udmfgetdataparams_setfileconflictoptions) | - | Sets the file conflict options to the {@OH_UdmfGetDataParams}. |
| [void OH_UdmfGetDataParams_SetProgressIndicator(OH_UdmfGetDataParams\* params, const Udmf_ProgressIndicator progressIndicator)](#oh_udmfgetdataparams_setprogressindicator) | - | Sets the progress indicator to the {@OH_UdmfGetDataParams}. |
| [void OH_UdmfGetDataParams_SetDataProgressListener(OH_UdmfGetDataParams\* params, const OH_Udmf_DataProgressListener dataProgressListener)](#oh_udmfgetdataparams_setdataprogresslistener) | - | Sets the progress indicator to the {@OH_UdmfGetDataParams}. |
| [void OH_UdmfGetDataParams_SetAcceptableInfo(OH_UdmfGetDataParams\* params, OH_UdmfDataLoadInfo\* acceptableInfo)](#oh_udmfgetdataparams_setacceptableinfo) | - | Sets the acceptable info to the {@OH_UdmfGetDataParams}. |
| [OH_UdmfDataLoadParams\* OH_UdmfDataLoadParams_Create()](#oh_udmfdataloadparams_create) | - | Creates a pointer to the instance of the [OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md). |
| [void OH_UdmfDataLoadParams_Destroy(OH_UdmfDataLoadParams\* pThis)](#oh_udmfdataloadparams_destroy) | - | Destroy a pointer that points to an instance of [OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md). |
| [void OH_UdmfDataLoadParams_SetLoadHandler(OH_UdmfDataLoadParams\* params, const OH_Udmf_DataLoadHandler dataLoadHandler)](#oh_udmfdataloadparams_setloadhandler) | - | Sets the data load handler to the {@OH_UdmfDataLoadParams}. |
| [void OH_UdmfDataLoadParams_SetDataLoadInfo(OH_UdmfDataLoadParams\* params, OH_UdmfDataLoadInfo\* dataLoadInfo)](#oh_udmfdataloadparams_setdataloadinfo) | - | Sets the data load info to the {@OH_UdmfDataLoadParams}. |
| [OH_UdmfDataLoadInfo\* OH_UdmfDataLoadInfo_Create()](#oh_udmfdataloadinfo_create) | - | Creates a pointer to the instance of the [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md). |
| [void OH_UdmfDataLoadInfo_Destroy(OH_UdmfDataLoadInfo\* dataLoadInfo)](#oh_udmfdataloadinfo_destroy) | - | Destroy the heap memory pointed to by the pointer of [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md). Note that this function cannot be called repeatedly for the same pointer. |
| [char\*\* OH_UdmfDataLoadInfo_GetTypes(OH_UdmfDataLoadInfo\* dataLoadInfo, unsigned int\* count)](#oh_udmfdataloadinfo_gettypes) | - | Gets the types from the {@OH_UdmfDataLoadInfo}. |
| [void OH_UdmfDataLoadInfo_SetType(OH_UdmfDataLoadInfo\* dataLoadInfo, const char\* type)](#oh_udmfdataloadinfo_settype) | - | Sets the data type in a data load information {@OH_UdmfDataLoadInfo}. |
| [int OH_UdmfDataLoadInfo_GetRecordCount(OH_UdmfDataLoadInfo\* dataLoadInfo)](#oh_udmfdataloadinfo_getrecordcount) | - | Gets the record count from the {@OH_UdmfDataLoadInfo}. |
| [void OH_UdmfDataLoadInfo_SetRecordCount(OH_UdmfDataLoadInfo\* dataLoadInfo, unsigned int recordCount)](#oh_udmfdataloadinfo_setrecordcount) | - | Sets the record count to the {@OH_UdmfDataLoadInfo}. |

## Enum type description

### Udmf_Intention

```c
enum Udmf_Intention
```

**Description**

Describe the intention type of the udmf.

<!--Device-enum Udmf_Intention--><!--Device-enum Udmf_Intention-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

| Enum item | Description |
| -- | -- |
| UDMF_INTENTION_DRAG | The intention is drag.<br><!--Device-UDMF_INTENTION_DRAG--><!--Device-UDMF_INTENTION_DRAG-End--> |
| UDMF_INTENTION_PASTEBOARD | The intention is pasteboard.<br><!--Device-UDMF_INTENTION_PASTEBOARD--><!--Device-UDMF_INTENTION_PASTEBOARD-End--> |
| UDMF_INTENTION_DATA_HUB | The intention is data hub.<br>**Since**: 20<br><!--Device-UDMF_INTENTION_DATA_HUB--><!--Device-UDMF_INTENTION_DATA_HUB-End--> |
| UDMF_INTENTION_SYSTEM_SHARE | The intention is system share.<br>**Since**: 20<br><!--Device-UDMF_INTENTION_SYSTEM_SHARE--><!--Device-UDMF_INTENTION_SYSTEM_SHARE-End--> |
| UDMF_INTENTION_PICKER | The intention is picker.<br>**Since**: 20<br><!--Device-UDMF_INTENTION_PICKER--><!--Device-UDMF_INTENTION_PICKER-End--> |
| UDMF_INTENTION_MENU | The intention is menu.<br>**Since**: 20<br><!--Device-UDMF_INTENTION_MENU--><!--Device-UDMF_INTENTION_MENU-End--> |

### Udmf_ShareOption

```c
enum Udmf_ShareOption
```

**Description**

Describe intra-device usage range type enumeration.

<!--Device-enum Udmf_ShareOption--><!--Device-enum Udmf_ShareOption-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

| Enum item | Description |
| -- | -- |
| SHARE_OPTIONS_INVALID | Invalid share option.<br><!--Device-SHARE_OPTIONS_INVALID--><!--Device-SHARE_OPTIONS_INVALID-End--> |
| SHARE_OPTIONS_IN_APP | Allowed to be used in the same application on this device.<br><!--Device-SHARE_OPTIONS_IN_APP--><!--Device-SHARE_OPTIONS_IN_APP-End--> |
| SHARE_OPTIONS_CROSS_APP | Allowed to be used in the cross application on this device.<br><!--Device-SHARE_OPTIONS_CROSS_APP--><!--Device-SHARE_OPTIONS_CROSS_APP-End--> |

### Udmf_FileConflictOptions

```c
enum Udmf_FileConflictOptions
```

**Description**

Describe the types of file conflict options when getting data from the udmf.

<!--Device-enum Udmf_FileConflictOptions--><!--Device-enum Udmf_FileConflictOptions-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 15

| Enum item | Description |
| -- | -- |
| UDMF_OVERWRITE = 0 | Overwrite when dest uri has file with same name.<br><!--Device-UDMF_OVERWRITE = 0--><!--Device-UDMF_OVERWRITE = 0-End--> |
| UDMF_SKIP = 1 | Skip when dest uri has file with same name.<br><!--Device-UDMF_SKIP = 1--><!--Device-UDMF_SKIP = 1-End--> |

### Udmf_ProgressIndicator

```c
enum Udmf_ProgressIndicator
```

**Description**

Describe the types of progress indicator when getting data from the udmf.

<!--Device-enum Udmf_ProgressIndicator--><!--Device-enum Udmf_ProgressIndicator-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 15

| Enum item | Description |
| -- | -- |
| UDMF_NONE = 0 | Getting data without system default progress indicator.<br><!--Device-UDMF_NONE = 0--><!--Device-UDMF_NONE = 0-End--> |
| UDMF_DEFAULT = 1 | Getting data with system default progress indicator.<br><!--Device-UDMF_DEFAULT = 1--><!--Device-UDMF_DEFAULT = 1-End--> |

### Udmf_Visibility

```c
enum Udmf_Visibility
```

**Description**

Describe the visibility range of data

<!--Device-enum Udmf_Visibility--><!--Device-enum Udmf_Visibility-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

| Enum item | Description |
| -- | -- |
| UDMF_ALL | The visibility level that specifies that any hap or native can be obtained.<br><!--Device-UDMF_ALL--><!--Device-UDMF_ALL-End--> |
| UDMF_OWN_PROCESS | The visibility level that specifies that only data providers can be obtained.<br><!--Device-UDMF_OWN_PROCESS--><!--Device-UDMF_OWN_PROCESS-End--> |


## Function description

### OH_Udmf_DataProgressListener()

```c
typedef void (*OH_Udmf_DataProgressListener)(OH_Udmf_ProgressInfo* progressInfo, OH_UdmfData* data)
```

**Description**

Defines the callback used to return progress information and data. When using it, check whether a null pointer is returned. Data is returned only when the progress reaches 100%.

<!--Device-typedef void (*OH_Udmf_DataProgressListener)(OH_Udmf_ProgressInfo* progressInfo, OH_UdmfData* data)--><!--Device-typedef void (*OH_Udmf_DataProgressListener)(OH_Udmf_ProgressInfo* progressInfo, OH_UdmfData* data)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Udmf_ProgressInfo](capi-udmf-oh-udmf-progressinfo.md)\* progressInfo | The progress information notified to Application. |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* data | Represents the unified data. |

### OH_Udmf_DataLoadHandler()

```c
typedef OH_UdmfData* (*OH_Udmf_DataLoadHandler)(OH_UdmfDataLoadInfo* acceptableInfo)
```

**Description**

Indicates the callback function for loading data.

<!--Device-typedef OH_UdmfData* (*OH_Udmf_DataLoadHandler)(OH_UdmfDataLoadInfo* acceptableInfo)--><!--Device-typedef OH_UdmfData* (*OH_Udmf_DataLoadHandler)(OH_UdmfDataLoadInfo* acceptableInfo)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)\* acceptableInfo | Indicates the type and number of data that can be accepted by the receiver. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_UdmfData\*](capi-udmf-oh-udmfdata.md) | Returns the data to be loaded. |

### OH_UdmfData_Create()

```c
OH_UdmfData* OH_UdmfData_Create()
```

**Description**

Creates an [OH_UdmfData](capi-udmf-oh-udmfdata.md) pointer and its instance. When the pointer is no longer needed, use OH_UdmfData_Destroy to destroy the instance; otherwise, memory leaks may occur.

<!--Device-OH_UdmfData* OH_UdmfData_Create()--><!--Device-OH_UdmfData* OH_UdmfData_Create()-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [OH_UdmfData\*](capi-udmf-oh-udmfdata.md) | If the operation is successful, a pointer to the instance of the [OH_UdmfData](capi-udmf-oh-udmfdata.md) structure is returned. If the operation is failed, nullptr is returned. |

**Reference**:

OH_UdmfData


### OH_UdmfData_Destroy()

```c
void OH_UdmfData_Destroy(OH_UdmfData* pThis)
```

**Description**

Destroy a pointer that points to the [OH_UdmfData](capi-udmf-oh-udmfdata.md) instance.

<!--Device-void OH_UdmfData_Destroy(OH_UdmfData* pThis)--><!--Device-void OH_UdmfData_Destroy(OH_UdmfData* pThis)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* pThis | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |

**Reference**:

OH_UdmfData


### OH_UdmfData_AddRecord()

```c
int OH_UdmfData_AddRecord(OH_UdmfData* pThis, OH_UdmfRecord* record)
```

**Description**

Add one {OH_UdmfRecord} record to the [OH_UdmfData](capi-udmf-oh-udmfdata.md) data.

<!--Device-int OH_UdmfData_AddRecord(OH_UdmfData* pThis, OH_UdmfRecord* record)--><!--Device-int OH_UdmfData_AddRecord(OH_UdmfData* pThis, OH_UdmfRecord* record)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* pThis | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* record | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfData Udmf_ErrCode


### OH_UdmfData_HasType()

```c
bool OH_UdmfData_HasType(OH_UdmfData* pThis, const char* type)
```

**Description**

Check whether the type exists in the [OH_UdmfData](capi-udmf-oh-udmfdata.md) data.

<!--Device-bool OH_UdmfData_HasType(OH_UdmfData* pThis, const char* type)--><!--Device-bool OH_UdmfData_HasType(OH_UdmfData* pThis, const char* type)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* pThis | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| const char\* type | Represents a string pointer of the type. |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Returns the status of finding type. {@code false} is not existed. {@code true} is existed. |

**Reference**:

OH_UdmfData


### OH_UdmfData_GetTypes()

```c
char** OH_UdmfData_GetTypes(OH_UdmfData* pThis, unsigned int* count)
```

**Description**

Get all types in the [OH_UdmfData](capi-udmf-oh-udmfdata.md) data.

<!--Device-char** OH_UdmfData_GetTypes(OH_UdmfData* pThis, unsigned int* count)--><!--Device-char** OH_UdmfData_GetTypes(OH_UdmfData* pThis, unsigned int* count)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* pThis | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| unsigned int\* count | Represents the types count that is a output param. |

**Returns**:

| Type | Description |
| -- | -- |
| char\*\* | Returns string array that in [OH_UdmfData](capi-udmf-oh-udmfdata.md) when input parameters valid, otherwise return nullptr. |

**Reference**:

OH_UdmfData


### OH_UdmfData_GetRecords()

```c
OH_UdmfRecord** OH_UdmfData_GetRecords(OH_UdmfData* pThis, unsigned int* count)
```

**Description**

Get all records in the [OH_UdmfData](capi-udmf-oh-udmfdata.md) data.

<!--Device-OH_UdmfRecord** OH_UdmfData_GetRecords(OH_UdmfData* pThis, unsigned int* count)--><!--Device-OH_UdmfRecord** OH_UdmfData_GetRecords(OH_UdmfData* pThis, unsigned int* count)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* pThis | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| unsigned int\* count | Represents the records count that is a output param. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_UdmfRecord\*\*](capi-udmf-oh-udmfrecord.md) | Returns [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) pointer array when input parameters valid, otherwise return nullptr. |

**Reference**:

OH_UdmfData OH_UdmfRecord


### UdmfData_Finalize()

```c
typedef void (*UdmfData_Finalize)(void* context)
```

**Description**

Defines the callback function used free the context.

<!--Device-typedef void (*UdmfData_Finalize)(void* context)--><!--Device-typedef void (*UdmfData_Finalize)(void* context)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| void\* context | Pointer to the context which is to be free. |

### OH_UdmfRecordProvider_Create()

```c
OH_UdmfRecordProvider* OH_UdmfRecordProvider_Create()
```

**Description**

Creates an [OH_UdmfRecordProvider](capi-udmf-oh-udmfrecordprovider.md) instance.

<!--Device-OH_UdmfRecordProvider* OH_UdmfRecordProvider_Create()--><!--Device-OH_UdmfRecordProvider* OH_UdmfRecordProvider_Create()-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Returns**:

| Type | Description |
| -- | -- |
| [OH_UdmfRecordProvider\*](capi-udmf-oh-udmfrecordprovider.md) | Returns the pointer to the [OH_UdmfRecordProvider](capi-udmf-oh-udmfrecordprovider.md) instance created if the operation is successful. Returns nullptr if the memory is not enough. |

**Reference**:

OH_UdmfRecordProvider


### OH_UdmfRecordProvider_Destroy()

```c
int OH_UdmfRecordProvider_Destroy(OH_UdmfRecordProvider* provider)
```

**Description**

Destroy an [OH_UdmfRecordProvider](capi-udmf-oh-udmfrecordprovider.md) instance.

<!--Device-int OH_UdmfRecordProvider_Destroy(OH_UdmfRecordProvider* provider)--><!--Device-int OH_UdmfRecordProvider_Destroy(OH_UdmfRecordProvider* provider)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecordProvider](capi-udmf-oh-udmfrecordprovider.md)\* provider | Pointer to the [OH_UdmfRecordProvider](capi-udmf-oh-udmfrecordprovider.md) instance to destroy. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. For details, see [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). Returns [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) if the operation is successful. Returns [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) if invalid args are detected. |

**Reference**:

OH_UdmfRecordProvider Udmf_ErrCode


### OH_UdmfRecordProvider_GetData()

```c
typedef void* (*OH_UdmfRecordProvider_GetData)(void* context, const char* type)
```

**Description**

Defines a callback function used to obtain data by type.

<!--Device-typedef void* (*OH_UdmfRecordProvider_GetData)(void* context, const char* type)--><!--Device-typedef void* (*OH_UdmfRecordProvider_GetData)(void* context, const char* type)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| void\* context | Pointer to the context set by [OH_UdmfRecordProvider_SetData](capi-udmf-h.md#oh_udmfrecordprovider_setdata). |
| const char\* type | Pointer to the type of data to obtain. For details, see [udmf_meta.h](capi-udmf-meta-h.md). |

**Returns**:

| Type | Description |
| -- | -- |
| void\* | Returns the data content. |

### OH_UdmfRecordProvider_SetData()

```c
int OH_UdmfRecordProvider_SetData(OH_UdmfRecordProvider* provider, void* context, const OH_UdmfRecordProvider_GetData callback, const UdmfData_Finalize finalize)
```

**Description**

Sets a callback function to obtain data.

<!--Device-int OH_UdmfRecordProvider_SetData(OH_UdmfRecordProvider* provider, void* context, const OH_UdmfRecordProvider_GetData callback, const UdmfData_Finalize finalize)--><!--Device-int OH_UdmfRecordProvider_SetData(OH_UdmfRecordProvider* provider, void* context, const OH_UdmfRecordProvider_GetData callback, const UdmfData_Finalize finalize)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecordProvider](capi-udmf-oh-udmfrecordprovider.md)\* provider | Pointer to the [OH_UdmfRecordProvider](capi-udmf-oh-udmfrecordprovider.md) instance. |
| void\* context | Pointer to the context set, which is the first parameter in OH_UdmfRecordProvider_GetData. |
| [const OH_UdmfRecordProvider_GetData](capi-udmf-h.md#oh_udmfrecordprovider_getdata) callback | Callback to set. For details, see [OH_UdmfRecordProvider_GetData](capi-udmf-h.md#oh_udmfrecordprovider_getdata). |
| [const UdmfData_Finalize](capi-udmf-h.md#udmfdata_finalize) finalize | Optional callback that can free context when destroy provider. For details, see [UdmfData_Finalize](capi-udmf-h.md#udmfdata_finalize). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. For details, see [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). Returns [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) if the operation is successful. Returns [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) if invalid args are detected. |

**Reference**:

OH_UdmfRecordProvider OH_UdmfRecordProvider_GetData UdmfData_Finalize Udmf_ErrCode


### OH_UdmfRecord_Create()

```c
OH_UdmfRecord* OH_UdmfRecord_Create()
```

**Description**

Creates a pointer to the instance of the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md), it's relate with UDS data.

<!--Device-OH_UdmfRecord* OH_UdmfRecord_Create()--><!--Device-OH_UdmfRecord* OH_UdmfRecord_Create()-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [OH_UdmfRecord\*](capi-udmf-oh-udmfrecord.md) | If the operation is successful, a pointer to the instance of the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) structure is returned. If the operation is failed, nullptr is returned. |

**Reference**:

OH_UdmfRecord


### OH_UdmfRecord_Destroy()

```c
void OH_UdmfRecord_Destroy(OH_UdmfRecord* pThis)
```

**Description**

Destroy a pointer that points to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md).

<!--Device-void OH_UdmfRecord_Destroy(OH_UdmfRecord* pThis)--><!--Device-void OH_UdmfRecord_Destroy(OH_UdmfRecord* pThis)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |

**Reference**:

OH_UdmfRecord


### OH_UdmfRecord_AddGeneralEntry()

```c
int OH_UdmfRecord_AddGeneralEntry(OH_UdmfRecord* pThis, const char* typeId, unsigned char* entry, unsigned int count)
```

**Description**

Adds user-defined general data to a unified data record [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). This API cannot be used for defined UDS types (such as PlainText, Link, and Pixelmap).

<!--Device-int OH_UdmfRecord_AddGeneralEntry(OH_UdmfRecord* pThis, const char* typeId, unsigned char* entry, unsigned int count)--><!--Device-int OH_UdmfRecord_AddGeneralEntry(OH_UdmfRecord* pThis, const char* typeId, unsigned char* entry, unsigned int count)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| const char\* typeId | Represents record type, reference udmf_meta.h. |
| unsigned char\* entry | Represents custom data. |
| unsigned int count | Represents the size of data param. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord Udmf_ErrCode


### OH_UdmfRecord_AddPlainText()

```c
int OH_UdmfRecord_AddPlainText(OH_UdmfRecord* pThis, OH_UdsPlainText* plainText)
```

**Description**

Add one {OH_UdsPlainText} data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_AddPlainText(OH_UdmfRecord* pThis, OH_UdsPlainText* plainText)--><!--Device-int OH_UdmfRecord_AddPlainText(OH_UdmfRecord* pThis, OH_UdsPlainText* plainText)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)\* plainText | Represents a pointer to an instance of [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord OH_UdsPlainText Udmf_ErrCode


### OH_UdmfRecord_AddHyperlink()

```c
int OH_UdmfRecord_AddHyperlink(OH_UdmfRecord* pThis, OH_UdsHyperlink* hyperlink)
```

**Description**

Add one {OH_UdsHyperlink} data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_AddHyperlink(OH_UdmfRecord* pThis, OH_UdsHyperlink* hyperlink)--><!--Device-int OH_UdmfRecord_AddHyperlink(OH_UdmfRecord* pThis, OH_UdsHyperlink* hyperlink)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)\* hyperlink | Represents a pointer to an instance of [OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord OH_UdsHyperlink Udmf_ErrCode


### OH_UdmfRecord_AddHtml()

```c
int OH_UdmfRecord_AddHtml(OH_UdmfRecord* pThis, OH_UdsHtml* html)
```

**Description**

Add one {OH_UdsHtml} data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_AddHtml(OH_UdmfRecord* pThis, OH_UdsHtml* html)--><!--Device-int OH_UdmfRecord_AddHtml(OH_UdmfRecord* pThis, OH_UdsHtml* html)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsHtml](capi-udmf-oh-udshtml.md)\* html | Represents a pointer to an instance of [OH_UdsHtml](capi-udmf-oh-udshtml.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord OH_UdsHtml Udmf_ErrCode


### OH_UdmfRecord_AddAppItem()

```c
int OH_UdmfRecord_AddAppItem(OH_UdmfRecord* pThis, OH_UdsAppItem* appItem)
```

**Description**

Add one {OH_UdsAppItem} data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_AddAppItem(OH_UdmfRecord* pThis, OH_UdsAppItem* appItem)--><!--Device-int OH_UdmfRecord_AddAppItem(OH_UdmfRecord* pThis, OH_UdsAppItem* appItem)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* appItem | Represents a pointer to an instance of [OH_UdsAppItem](capi-udmf-oh-udsappitem.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord OH_UdsAppItem Udmf_ErrCode


### OH_UdmfRecord_AddFileUri()

```c
int OH_UdmfRecord_AddFileUri(OH_UdmfRecord* pThis, OH_UdsFileUri* fileUri)
```

**Description**

Add one {OH_UdsFileUri} data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_AddFileUri(OH_UdmfRecord* pThis, OH_UdsFileUri* fileUri)--><!--Device-int OH_UdmfRecord_AddFileUri(OH_UdmfRecord* pThis, OH_UdsFileUri* fileUri)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)\* fileUri | Represents a pointer to an instance of [OH_UdsFileUri](capi-udmf-oh-udsfileuri.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord OH_UdsFileUri Udmf_ErrCode


### OH_UdmfRecord_AddPixelMap()

```c
int OH_UdmfRecord_AddPixelMap(OH_UdmfRecord* pThis, OH_UdsPixelMap* pixelMap)
```

**Description**

Add one {OH_UdsPixelMap} data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_AddPixelMap(OH_UdmfRecord* pThis, OH_UdsPixelMap* pixelMap)--><!--Device-int OH_UdmfRecord_AddPixelMap(OH_UdmfRecord* pThis, OH_UdsPixelMap* pixelMap)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)\* pixelMap | Represents a pointer to an instance of [OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord OH_UdsPixelMap Udmf_ErrCode


### OH_UdmfRecord_AddArrayBuffer()

```c
int OH_UdmfRecord_AddArrayBuffer(OH_UdmfRecord* record, const char* type, OH_UdsArrayBuffer* buffer)
```

**Description**

Add one [OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md) data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_AddArrayBuffer(OH_UdmfRecord* record, const char* type, OH_UdsArrayBuffer* buffer)--><!--Device-int OH_UdmfRecord_AddArrayBuffer(OH_UdmfRecord* record, const char* type, OH_UdsArrayBuffer* buffer)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* record | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| const char\* type | Represents record type, reference udmf_meta.h. |
| [OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)\* buffer | Represents a pointer to an instance of [OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord OH_UdsArrayBuffer Udmf_ErrCode


### OH_UdmfRecord_AddContentForm()

```c
int OH_UdmfRecord_AddContentForm(OH_UdmfRecord* pThis, OH_UdsContentForm* contentForm)
```

**Description**

Add one [OH_UdsContentForm](capi-udmf-oh-udscontentform.md) data to the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_AddContentForm(OH_UdmfRecord* pThis, OH_UdsContentForm* contentForm)--><!--Device-int OH_UdmfRecord_AddContentForm(OH_UdmfRecord* pThis, OH_UdsContentForm* contentForm)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 14

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* contentForm | Represents a pointer to an instance of [OH_UdsContentForm](capi-udmf-oh-udscontentform.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord OH_UdsContentForm Udmf_ErrCode


### OH_UdmfRecord_GetTypes()

```c
char** OH_UdmfRecord_GetTypes(OH_UdmfRecord* pThis, unsigned int* count)
```

**Description**

Get all types in the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-char** OH_UdmfRecord_GetTypes(OH_UdmfRecord* pThis, unsigned int* count)--><!--Device-char** OH_UdmfRecord_GetTypes(OH_UdmfRecord* pThis, unsigned int* count)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| unsigned int\* count | Represents the types count that is a output param. |

**Returns**:

| Type | Description |
| -- | -- |
| char\*\* | Returns string array that in [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) when input parameters valid, otherwise return nullptr. |

**Reference**:

OH_UdmfRecord


### OH_UdmfRecord_GetGeneralEntry()

```c
int OH_UdmfRecord_GetGeneralEntry(OH_UdmfRecord* pThis, const char* typeId, unsigned char** entry, unsigned int* count)
```

**Description**

Get one entry data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_GetGeneralEntry(OH_UdmfRecord* pThis, const char* typeId, unsigned char** entry, unsigned int* count)--><!--Device-int OH_UdmfRecord_GetGeneralEntry(OH_UdmfRecord* pThis, const char* typeId, unsigned char** entry, unsigned int* count)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| const char\* typeId | Represents record type, reference udmf_meta.h. |
| unsigned char\*\* entry | Represents a pointer to entry data that is a output param. |
| unsigned int\* count | Represents the entry data length that is a output param. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. [UDMF_ERR](capi-udmf-err-code-h.md#udmf_errcode) Internal data error. |

**Reference**:

OH_UdmfRecord Udmf_ErrCode


### OH_UdmfRecord_GetPlainText()

```c
int OH_UdmfRecord_GetPlainText(OH_UdmfRecord* pThis, OH_UdsPlainText* plainText)
```

**Description**

Get one {OH_UdsPlainText} data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_GetPlainText(OH_UdmfRecord* pThis, OH_UdsPlainText* plainText)--><!--Device-int OH_UdmfRecord_GetPlainText(OH_UdmfRecord* pThis, OH_UdsPlainText* plainText)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)\* plainText | Represents a pointer to an instance of [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. [UDMF_ERR](capi-udmf-err-code-h.md#udmf_errcode) Internal data error. |

**Reference**:

OH_UdmfRecord OH_UdsPlainText Udmf_ErrCode


### OH_UdmfRecord_GetHyperlink()

```c
int OH_UdmfRecord_GetHyperlink(OH_UdmfRecord* pThis, OH_UdsHyperlink* hyperlink)
```

**Description**

Get one {OH_UdsHyperlink} data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_GetHyperlink(OH_UdmfRecord* pThis, OH_UdsHyperlink* hyperlink)--><!--Device-int OH_UdmfRecord_GetHyperlink(OH_UdmfRecord* pThis, OH_UdsHyperlink* hyperlink)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md)\* hyperlink | Represents a pointer to an instance of [OH_UdsHyperlink](capi-udmf-oh-udshyperlink.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. [UDMF_ERR](capi-udmf-err-code-h.md#udmf_errcode) Internal data error. |

**Reference**:

OH_UdmfRecord OH_UdsHyperlink Udmf_ErrCode


### OH_UdmfRecord_GetHtml()

```c
int OH_UdmfRecord_GetHtml(OH_UdmfRecord* pThis, OH_UdsHtml* html)
```

**Description**

Get one {OH_UdsHtml} data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_GetHtml(OH_UdmfRecord* pThis, OH_UdsHtml* html)--><!--Device-int OH_UdmfRecord_GetHtml(OH_UdmfRecord* pThis, OH_UdsHtml* html)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsHtml](capi-udmf-oh-udshtml.md)\* html | Represents a pointer to an instance of [OH_UdsHtml](capi-udmf-oh-udshtml.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. [UDMF_ERR](capi-udmf-err-code-h.md#udmf_errcode) Internal data error. |

**Reference**:

OH_UdmfRecord OH_UdsHtml Udmf_ErrCode


### OH_UdmfRecord_GetAppItem()

```c
int OH_UdmfRecord_GetAppItem(OH_UdmfRecord* pThis, OH_UdsAppItem* appItem)
```

**Description**

Get one {OH_UdsAppItem} data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_GetAppItem(OH_UdmfRecord* pThis, OH_UdsAppItem* appItem)--><!--Device-int OH_UdmfRecord_GetAppItem(OH_UdmfRecord* pThis, OH_UdsAppItem* appItem)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsAppItem](capi-udmf-oh-udsappitem.md)\* appItem | Represents a pointer to an instance of [OH_UdsAppItem](capi-udmf-oh-udsappitem.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. [UDMF_ERR](capi-udmf-err-code-h.md#udmf_errcode) Internal data error. |

**Reference**:

OH_UdmfRecord OH_UdsAppItem Udmf_ErrCode


### OH_UdmfRecord_GetFileUri()

```c
int OH_UdmfRecord_GetFileUri(OH_UdmfRecord* pThis, OH_UdsFileUri* fileUri)
```

**Description**

Get one {OH_UdsFileUri} data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_GetFileUri(OH_UdmfRecord* pThis, OH_UdsFileUri* fileUri)--><!--Device-int OH_UdmfRecord_GetFileUri(OH_UdmfRecord* pThis, OH_UdsFileUri* fileUri)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsFileUri](capi-udmf-oh-udsfileuri.md)\* fileUri | Represents a pointer to an instance of [OH_UdsFileUri](capi-udmf-oh-udsfileuri.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord OH_UdsFileUri Udmf_ErrCode


### OH_UdmfRecord_GetPixelMap()

```c
int OH_UdmfRecord_GetPixelMap(OH_UdmfRecord* pThis, OH_UdsPixelMap* pixelMap)
```

**Description**

Get one {OH_UdsPixelMap} data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_GetPixelMap(OH_UdmfRecord* pThis, OH_UdsPixelMap* pixelMap)--><!--Device-int OH_UdmfRecord_GetPixelMap(OH_UdmfRecord* pThis, OH_UdsPixelMap* pixelMap)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md)\* pixelMap | Represents a pointer to an instance of [OH_UdsPixelMap](capi-udmf-oh-udspixelmap.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord OH_UdsPixelMap Udmf_ErrCode


### OH_UdmfRecord_SetProvider()

```c
int OH_UdmfRecord_SetProvider(OH_UdmfRecord* pThis, const char* const* types, unsigned int count, OH_UdmfRecordProvider* provider)
```

**Description**

Set the data provider of the types.

<!--Device-int OH_UdmfRecord_SetProvider(OH_UdmfRecord* pThis, const char* const* types, unsigned int count, OH_UdmfRecordProvider* provider)--><!--Device-int OH_UdmfRecord_SetProvider(OH_UdmfRecord* pThis, const char* const* types, unsigned int count, OH_UdmfRecordProvider* provider)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| const char\* const\* types | Represents a pointer to a group of data types; |
| unsigned int count | Represents the number of data types; |
| [OH_UdmfRecordProvider](capi-udmf-oh-udmfrecordprovider.md)\* provider | Represents a pointer an instance of [OH_UdmfRecordProvider](capi-udmf-oh-udmfrecordprovider.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord OH_UdmfRecordProvider Udmf_ErrCode


### OH_UdmfRecord_GetArrayBuffer()

```c
int OH_UdmfRecord_GetArrayBuffer(OH_UdmfRecord* record, const char* type, OH_UdsArrayBuffer* buffer)
```

**Description**

Get one [OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md) data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_GetArrayBuffer(OH_UdmfRecord* record, const char* type, OH_UdsArrayBuffer* buffer)--><!--Device-int OH_UdmfRecord_GetArrayBuffer(OH_UdmfRecord* record, const char* type, OH_UdsArrayBuffer* buffer)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* record | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| const char\* type | Represents record type, reference udmf_meta.h. |
| [OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md)\* buffer | Represents a pointer to an instance of [OH_UdsArrayBuffer](capi-udmf-oh-udsarraybuffer.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord OH_UdsArrayBuffer Udmf_ErrCode


### OH_UdmfRecord_GetContentForm()

```c
int OH_UdmfRecord_GetContentForm(OH_UdmfRecord* pThis, OH_UdsContentForm* contentForm)
```

**Description**

Get one [OH_UdsContentForm](capi-udmf-oh-udscontentform.md) data from the [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) record.

<!--Device-int OH_UdmfRecord_GetContentForm(OH_UdmfRecord* pThis, OH_UdsContentForm* contentForm)--><!--Device-int OH_UdmfRecord_GetContentForm(OH_UdmfRecord* pThis, OH_UdsContentForm* contentForm)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 14

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md)\* pThis | Represents a pointer to an instance of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md). |
| [OH_UdsContentForm](capi-udmf-oh-udscontentform.md)\* contentForm | Represents a pointer to an instance of [OH_UdsContentForm](capi-udmf-oh-udscontentform.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfRecord OH_UdsContentForm Udmf_ErrCode


### OH_UdmfData_GetPrimaryPlainText()

```c
int OH_UdmfData_GetPrimaryPlainText(OH_UdmfData* data, OH_UdsPlainText* plainText)
```

**Description**

Get primary [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md) data from the [OH_UdmfData](capi-udmf-oh-udmfdata.md).

<!--Device-int OH_UdmfData_GetPrimaryPlainText(OH_UdmfData* data, OH_UdsPlainText* plainText)--><!--Device-int OH_UdmfData_GetPrimaryPlainText(OH_UdmfData* data, OH_UdsPlainText* plainText)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* data | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md)\* plainText | Represents a pointer to an instance of [OH_UdsPlainText](capi-udmf-oh-udsplaintext.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfData OH_UdsPlainText Udmf_ErrCode


### OH_UdmfData_GetPrimaryHtml()

```c
int OH_UdmfData_GetPrimaryHtml(OH_UdmfData* data, OH_UdsHtml* html)
```

**Description**

Get one [OH_UdsHtml](capi-udmf-oh-udshtml.md) data from the [OH_UdmfData](capi-udmf-oh-udmfdata.md).

<!--Device-int OH_UdmfData_GetPrimaryHtml(OH_UdmfData* data, OH_UdsHtml* html)--><!--Device-int OH_UdmfData_GetPrimaryHtml(OH_UdmfData* data, OH_UdsHtml* html)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* data | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| [OH_UdsHtml](capi-udmf-oh-udshtml.md)\* html | Represents a pointer to an instance of [OH_UdsHtml](capi-udmf-oh-udshtml.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfData OH_UdsHtml Udmf_ErrCode


### OH_UdmfData_GetRecordCount()

```c
int OH_UdmfData_GetRecordCount(OH_UdmfData* data)
```

**Description**

Get the count of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) in the [OH_UdmfData](capi-udmf-oh-udmfdata.md).

<!--Device-int OH_UdmfData_GetRecordCount(OH_UdmfData* data)--><!--Device-int OH_UdmfData_GetRecordCount(OH_UdmfData* data)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* data | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the count of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) |

**Reference**:

OH_UdmfData


### OH_UdmfData_GetRecord()

```c
OH_UdmfRecord* OH_UdmfData_GetRecord(OH_UdmfData* data, unsigned int index)
```

**Description**

Get the record of the specified index from the [OH_UdmfData](capi-udmf-oh-udmfdata.md).

<!--Device-OH_UdmfRecord* OH_UdmfData_GetRecord(OH_UdmfData* data, unsigned int index)--><!--Device-OH_UdmfRecord* OH_UdmfData_GetRecord(OH_UdmfData* data, unsigned int index)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* data | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| unsigned int index | Represents the index of [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) in the [OH_UdmfData](capi-udmf-oh-udmfdata.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_UdmfRecord\*](capi-udmf-oh-udmfrecord.md) | Returns [OH_UdmfRecord](capi-udmf-oh-udmfrecord.md) pointer when input parameters valid, otherwise return nullptr. |

**Reference**:

OH_UdmfData


### OH_UdmfData_IsLocal()

```c
bool OH_UdmfData_IsLocal(OH_UdmfData* data)
```

**Description**

Checks whether the UDMF data is from a local device.

<!--Device-bool OH_UdmfData_IsLocal(OH_UdmfData* data)--><!--Device-bool OH_UdmfData_IsLocal(OH_UdmfData* data)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* data | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |

**Returns**:

| Type | Description |
| -- | -- |
| bool | Returns a boolean value, which indicates whether the UDMF data is from a local device. The value {@code true} means the data is from a local device. The value {@code false} means the opposite. |

**Reference**:

OH_UdmfData


### OH_UdmfProperty_Create()

```c
OH_UdmfProperty* OH_UdmfProperty_Create(OH_UdmfData* unifiedData)
```

**Description**

Creates a pointer to the instance of the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md) from a [OH_UdmfData](capi-udmf-oh-udmfdata.md) data.

<!--Device-OH_UdmfProperty* OH_UdmfProperty_Create(OH_UdmfData* unifiedData)--><!--Device-OH_UdmfProperty* OH_UdmfProperty_Create(OH_UdmfData* unifiedData)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* unifiedData | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_UdmfProperty\*](capi-udmf-oh-udmfproperty.md) | If the operation is successful, a pointer to the instance of the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md) structure is returned. If the operation is failed, nullptr is returned. |

**Reference**:

OH_UdmfData OH_UdmfProperty


### OH_UdmfProperty_Destroy()

```c
void OH_UdmfProperty_Destroy(OH_UdmfProperty* pThis)
```

**Description**

Destroy a pointer that points to the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md) instance.

<!--Device-void OH_UdmfProperty_Destroy(OH_UdmfProperty* pThis)--><!--Device-void OH_UdmfProperty_Destroy(OH_UdmfProperty* pThis)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)\* pThis | Represents a pointer to an instance of [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |

**Reference**:

OH_UdmfProperty


### OH_UdmfProperty_GetTag()

```c
const char* OH_UdmfProperty_GetTag(OH_UdmfProperty* pThis)
```

**Description**

Get tag value from the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md).

<!--Device-const char* OH_UdmfProperty_GetTag(OH_UdmfProperty* pThis)--><!--Device-const char* OH_UdmfProperty_GetTag(OH_UdmfProperty* pThis)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)\* pThis | Represents a pointer to an instance of [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | Returns a pointer of the tag value string when input parameters valid, otherwise return nullptr. |

**Reference**:

OH_UdmfProperty


### OH_UdmfProperty_GetTimestamp()

```c
int64_t OH_UdmfProperty_GetTimestamp(OH_UdmfProperty* pThis)
```

**Description**

Get timestamp value from the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md).

<!--Device-int64_t OH_UdmfProperty_GetTimestamp(OH_UdmfProperty* pThis)--><!--Device-int64_t OH_UdmfProperty_GetTimestamp(OH_UdmfProperty* pThis)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)\* pThis | Represents a pointer to an instance of [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int64_t | Returns timestamp value. |

**Reference**:

[OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)


### OH_UdmfProperty_GetShareOption()

```c
Udmf_ShareOption OH_UdmfProperty_GetShareOption(OH_UdmfProperty* pThis)
```

**Description**

Get share option value from the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md).

<!--Device-Udmf_ShareOption OH_UdmfProperty_GetShareOption(OH_UdmfProperty* pThis)--><!--Device-Udmf_ShareOption OH_UdmfProperty_GetShareOption(OH_UdmfProperty* pThis)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)\* pThis | Represents a pointer to an instance of [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [Udmf_ShareOption](capi-udmf-h.md#udmf_shareoption) | Returns [Udmf_ShareOption](capi-udmf-h.md#udmf_shareoption) value. |

**Reference**:

OH_UdmfProperty Udmf_ShareOption


### OH_UdmfProperty_GetExtrasIntParam()

```c
int OH_UdmfProperty_GetExtrasIntParam(OH_UdmfProperty* pThis, const char* key, int defaultValue)
```

**Description**

Get integer value by key from the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md).

<!--Device-int OH_UdmfProperty_GetExtrasIntParam(OH_UdmfProperty* pThis, const char* key, int defaultValue)--><!--Device-int OH_UdmfProperty_GetExtrasIntParam(OH_UdmfProperty* pThis, const char* key, int defaultValue)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)\* pThis | Represents a pointer to an instance of [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| const char\* key | Represents key-value pair's key |
| int defaultValue | Represents when get value failure. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns value associated with the key in successfully, otherwise return defaultValue. |

**Reference**:

OH_UdmfProperty


### OH_UdmfProperty_GetExtrasStringParam()

```c
const char* OH_UdmfProperty_GetExtrasStringParam(OH_UdmfProperty* pThis, const char* key)
```

**Description**

Get tag value from the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md).

<!--Device-const char* OH_UdmfProperty_GetExtrasStringParam(OH_UdmfProperty* pThis, const char* key)--><!--Device-const char* OH_UdmfProperty_GetExtrasStringParam(OH_UdmfProperty* pThis, const char* key)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)\* pThis | Represents a pointer to an instance of [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| const char\* key | Represents key-value pair's key. |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | Returns a pointer of the key value string when input parameters valid, otherwise return nullptr. |

**Reference**:

[OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)


### OH_UdmfProperty_SetTag()

```c
int OH_UdmfProperty_SetTag(OH_UdmfProperty* pThis, const char* tag)
```

**Description**

Set tag value to [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md) .

<!--Device-int OH_UdmfProperty_SetTag(OH_UdmfProperty* pThis, const char* tag)--><!--Device-int OH_UdmfProperty_SetTag(OH_UdmfProperty* pThis, const char* tag)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)\* pThis | Represents a pointer to an instance of [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| const char\* tag | Represents new tag param. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfProperty Udmf_ErrCode


### OH_UdmfProperty_SetShareOption()

```c
int OH_UdmfProperty_SetShareOption(OH_UdmfProperty* pThis, Udmf_ShareOption option)
```

**Description**

Set Udmf_ShareOption value to [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md).

<!--Device-int OH_UdmfProperty_SetShareOption(OH_UdmfProperty* pThis, Udmf_ShareOption option)--><!--Device-int OH_UdmfProperty_SetShareOption(OH_UdmfProperty* pThis, Udmf_ShareOption option)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)\* pThis | Represents a pointer to an instance of [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| [Udmf_ShareOption](capi-udmf-h.md#udmf_shareoption) option | Represents new [Udmf_ShareOption](capi-udmf-h.md#udmf_shareoption) param. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfProperty Udmf_ShareOption Udmf_ErrCode


### OH_UdmfProperty_SetExtrasIntParam()

```c
int OH_UdmfProperty_SetExtrasIntParam(OH_UdmfProperty* pThis, const char* key, int param)
```

**Description**

Set extras param to [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md).

<!--Device-int OH_UdmfProperty_SetExtrasIntParam(OH_UdmfProperty* pThis, const char* key, int param)--><!--Device-int OH_UdmfProperty_SetExtrasIntParam(OH_UdmfProperty* pThis, const char* key, int param)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)\* pThis | Represents a pointer to an instance of [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| const char\* key | Represents extras param's key value. |
| int param | Represents value of k-v pairs. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfProperty Udmf_ErrCode


### OH_UdmfProperty_SetExtrasStringParam()

```c
int OH_UdmfProperty_SetExtrasStringParam(OH_UdmfProperty* pThis, const char* key, const char* param)
```

**Description**

Set extras param to [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md).

<!--Device-int OH_UdmfProperty_SetExtrasStringParam(OH_UdmfProperty* pThis, const char* key, const char* param)--><!--Device-int OH_UdmfProperty_SetExtrasStringParam(OH_UdmfProperty* pThis, const char* key, const char* param)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)\* pThis | Represents a pointer to an instance of [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| const char\* key | Represents extras param's key value. |
| const char\* param | Represents value of k-v pairs. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfProperty Udmf_ErrCode


### OH_UdmfProperty_SetAuthPermission()

```c
int OH_UdmfProperty_SetAuthPermission(OH_UdmfProperty* pThis, uint32_t authPolicy)
```

**Description**

Set auth permission to the [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md).

<!--Device-int OH_UdmfProperty_SetAuthPermission(OH_UdmfProperty* pThis, uint32_t authPolicy)--><!--Device-int OH_UdmfProperty_SetAuthPermission(OH_UdmfProperty* pThis, uint32_t authPolicy)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md)\* pThis | Represents a pointer to an instance of [OH_UdmfProperty](capi-udmf-oh-udmfproperty.md). |
| uint32_t authPolicy | Represents auth permission. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfProperty Udmf_ErrCode


### OH_UdmfOptions_Create()

```c
OH_UdmfOptions* OH_UdmfOptions_Create()
```

**Description**

Creates a pointer to the instance of the [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md).

<!--Device-OH_UdmfOptions* OH_UdmfOptions_Create()--><!--Device-OH_UdmfOptions* OH_UdmfOptions_Create()-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [OH_UdmfOptions\*](capi-udmf-oh-udmfoptions.md) | If the operation is successful, a pointer to the instance of the [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md) structure is returned. If the operation is failed, nullptr is returned. |

**Reference**:

OH_UdmfOptions


### OH_UdmfOptions_Destroy()

```c
void OH_UdmfOptions_Destroy(OH_UdmfOptions* pThis)
```

**Description**

Destroy the heap memory pointed to by the pointer of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). Note that this function cannot be called repeatedly for the same pointer.

<!--Device-void OH_UdmfOptions_Destroy(OH_UdmfOptions* pThis)--><!--Device-void OH_UdmfOptions_Destroy(OH_UdmfOptions* pThis)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)\* pThis | Represents a pointer to an instance of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |

**Reference**:

OH_UdmfOptions


### OH_UdmfOptions_GetKey()

```c
const char* OH_UdmfOptions_GetKey(OH_UdmfOptions* pThis)
```

**Description**

Get key from the [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md).

<!--Device-const char* OH_UdmfOptions_GetKey(OH_UdmfOptions* pThis)--><!--Device-const char* OH_UdmfOptions_GetKey(OH_UdmfOptions* pThis)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)\* pThis | Represents a pointer to an instance of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |

**Returns**:

| Type | Description |
| -- | -- |
| const char\* | Returns a pointer of the value string when input args normally, otherwise return nullptr. |

**Reference**:

[OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)


### OH_UdmfOptions_SetKey()

```c
int OH_UdmfOptions_SetKey(OH_UdmfOptions* pThis, const char* key)
```

**Description**

Set the key to the [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md).

<!--Device-int OH_UdmfOptions_SetKey(OH_UdmfOptions* pThis, const char* key)--><!--Device-int OH_UdmfOptions_SetKey(OH_UdmfOptions* pThis, const char* key)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)\* pThis | Represents a pointer to an instance of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| const char\* key | Represents a new string value of the key. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfOptions Udmf_ErrCode


### OH_UdmfOptions_GetIntention()

```c
Udmf_Intention OH_UdmfOptions_GetIntention(OH_UdmfOptions* pThis)
```

**Description**

Get intention from the [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md).

<!--Device-Udmf_Intention OH_UdmfOptions_GetIntention(OH_UdmfOptions* pThis)--><!--Device-Udmf_Intention OH_UdmfOptions_GetIntention(OH_UdmfOptions* pThis)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)\* pThis | Represents a pointer to an instance of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [Udmf_Intention](capi-udmf-h.md#udmf_intention) | Returns [Udmf_Intention](capi-udmf-h.md#udmf_intention) value. |

**Reference**:

OH_UdmfOptions Udmf_Intention


### OH_UdmfOptions_SetIntention()

```c
int OH_UdmfOptions_SetIntention(OH_UdmfOptions* pThis, Udmf_Intention intention)
```

**Description**

Set intention value to [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md).

<!--Device-int OH_UdmfOptions_SetIntention(OH_UdmfOptions* pThis, Udmf_Intention intention)--><!--Device-int OH_UdmfOptions_SetIntention(OH_UdmfOptions* pThis, Udmf_Intention intention)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)\* pThis | Represents a pointer to an instance of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| [Udmf_Intention](capi-udmf-h.md#udmf_intention) intention | Represents new [Udmf_Intention](capi-udmf-h.md#udmf_intention) param. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfOptions Udmf_Intention Udmf_ErrCode


### OH_UdmfOptions_Reset()

```c
int OH_UdmfOptions_Reset(OH_UdmfOptions* pThis)
```

**Description**

Reset [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md) to default.

<!--Device-int OH_UdmfOptions_Reset(OH_UdmfOptions* pThis)--><!--Device-int OH_UdmfOptions_Reset(OH_UdmfOptions* pThis)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)\* pThis | Represents a pointer to an instance of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfOptions Udmf_ErrCode


### OH_UdmfOptions_GetVisibility()

```c
Udmf_Visibility OH_UdmfOptions_GetVisibility(OH_UdmfOptions* pThis)
```

**Description**

Get visibility from the [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md).

<!--Device-Udmf_Visibility OH_UdmfOptions_GetVisibility(OH_UdmfOptions* pThis)--><!--Device-Udmf_Visibility OH_UdmfOptions_GetVisibility(OH_UdmfOptions* pThis)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)\* pThis | Represents a pointer to an instance of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [Udmf_Visibility](capi-udmf-h.md#udmf_visibility) | Returns [Udmf_Visibility](capi-udmf-h.md#udmf_visibility) value. |

**Reference**:

OH_UdmfOptions Udmf_Visibility


### OH_UdmfOptions_SetVisibility()

```c
int OH_UdmfOptions_SetVisibility(OH_UdmfOptions* pThis, Udmf_Visibility visibility)
```

**Description**

Set visibility value to [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md).

<!--Device-int OH_UdmfOptions_SetVisibility(OH_UdmfOptions* pThis, Udmf_Visibility visibility)--><!--Device-int OH_UdmfOptions_SetVisibility(OH_UdmfOptions* pThis, Udmf_Visibility visibility)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)\* pThis | Represents a pointer to an instance of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| [Udmf_Visibility](capi-udmf-h.md#udmf_visibility) visibility | Represents new [Udmf_Visibility](capi-udmf-h.md#udmf_visibility) param. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. |

**Reference**:

OH_UdmfOptions Udmf_Visibility Udmf_ErrCode


### OH_UDMF_CreateSummary()

```c
OH_UDMF_Summary *OH_UDMF_CreateSummary(void)
```

**Description**

Creates an [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) instance.

<!--Device-OH_UDMF_Summary *OH_UDMF_CreateSummary(void)--><!--Device-OH_UDMF_Summary *OH_UDMF_CreateSummary(void)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 26.0.1

**Resource release**: [OH_UDMF_DestroySummary](#oh_udmf_destroysummary)

**Returns**:

| Type | Description |
| -- | -- |
| [OH_UDMF_Summary \*](capi-udmf-oh-udmf-summary.md) | Returns a pointer to the [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) instance created if the operation is successful. The caller owns the returned instance and must release it by calling [OH_UDMF_DestroySummary](capi-udmf-h.md#oh_udmf_destroysummary) when it is no longer needed. <br>Returns nullptr if the memory is insufficient. |

**Reference**:

[OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md)
[OH_UDMF_DestroySummary](capi-udmf-h.md#oh_udmf_destroysummary)


### OH_UDMF_DestroySummary()

```c
void OH_UDMF_DestroySummary(OH_UDMF_Summary *summary)
```

**Description**

Destroy the heap memory pointed to by the pointer of [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md). Note that this function cannot be called repeatedly for the same pointer.

<!--Device-void OH_UDMF_DestroySummary(OH_UDMF_Summary *summary)--><!--Device-void OH_UDMF_DestroySummary(OH_UDMF_Summary *summary)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) \*summary | [in] Represents a pointer to an instance of [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md). This instance must be a valid instance created by [OH_UDMF_CreateSummary](capi-udmf-h.md#oh_udmf_createsummary). The pointer must not be NULL. |

**Reference**:

[OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md)
[OH_UDMF_CreateSummary](capi-udmf-h.md#oh_udmf_createsummary)


### OH_UDMF_GetSummaryOverviewTypes()

```c
int OH_UDMF_GetSummaryOverviewTypes(const OH_UDMF_Summary *summary, const char *const **types, int64_t *count)
```

**Description**

Gets all data types in the overview of an [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) instance.<br> The returned array and strings are owned by summary. The caller must not modify or free them. They remain valid until summary is destroyed by [OH_UDMF_DestroySummary](capi-udmf-h.md#oh_udmf_destroysummary). Each returned data type is a non-empty NUL-terminated UTF-8 string. The order of the returned data types is unspecified. If the overview is empty, *types is nullptr and *count is 0.

<!--Device-int OH_UDMF_GetSummaryOverviewTypes(const OH_UDMF_Summary *summary, const char *const **types, int64_t *count)--><!--Device-int OH_UDMF_GetSummaryOverviewTypes(const OH_UDMF_Summary *summary, const char *const **types, int64_t *count)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) \*summary | [in] Represents a pointer to an [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) instance. The pointer must not be NULL. |
| const char \*const \*\*types | [out] Represents the output array of data types. Each element is a non-empty NUL-terminated UTF-8 string. This parameter becomes invalid after the [OH_UDMF_DestroySummary](capi-udmf-h.md#oh_udmf_destroysummary) method is called. The pointer must not be NULL. If this function returns any value other than [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode), *types is unchanged. |
| int64_t \*count | [out] Represents the number of data types in the output array. The value is a non-negative integer within the range of int64_t and is 0 when the overview is empty. The pointer must not be NULL. If this function returns any value other than [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode), *count is unchanged. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). <ul> <li>[UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success.</li> <li>[UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args.</li> </ul> |

**Reference**:

[OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md)
[OH_UDMF_GetSummaryOverviewSize](capi-udmf-h.md#oh_udmf_getsummaryoverviewsize)
[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)


### OH_UDMF_GetSummaryOverviewSize()

```c
int OH_UDMF_GetSummaryOverviewSize(const OH_UDMF_Summary *summary, const char *type, int64_t *dataSize)
```

**Description**

Gets the data size associated with a data type in the overview of an [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) instance.

<!--Device-int OH_UDMF_GetSummaryOverviewSize(const OH_UDMF_Summary *summary, const char *type, int64_t *dataSize)--><!--Device-int OH_UDMF_GetSummaryOverviewSize(const OH_UDMF_Summary *summary, const char *type, int64_t *dataSize)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) \*summary | [in] Represents a pointer to an [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) instance. The pointer must not be NULL. |
| const char \*type | [in] Represents the data type used as the overview key. It is a NUL-terminated UTF-8 string and must not be empty. The pointer must not be NULL. |
| int64_t \*dataSize | [out] Represents the output data size in bytes. The value is valid only when this function returns [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode). If the data type is not found, *dataSize is set to -1. If this function returns [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode), *dataSize is unchanged. The pointer must not be NULL. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). <ul> <li>[UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success.</li> <li>[UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args.</li> <li>[UDMF_ERR](capi-udmf-err-code-h.md#udmf_errcode) Internal data error. The possible cause is that the server is faulty or the memory is insufficient.</li> </ul> |

**Reference**:

[OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md)
[OH_UDMF_GetSummaryOverviewTypes](capi-udmf-h.md#oh_udmf_getsummaryoverviewtypes)
[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)


### OH_UDMF_GetSummaryFilenameExtensions()

```c
int OH_UDMF_GetSummaryFilenameExtensions(const OH_UDMF_Summary *summary, const char *const **filenameExtensions, int64_t *count)
```

**Description**

Gets all file name extensions in an [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) instance.<br> Each returned extension includes the leading period and uses lowercase ASCII letters, and is a non-empty NUL-terminated string. The returned array and strings are owned by summary. The caller must not modify or free them. They remain valid until summary is destroyed by [OH_UDMF_DestroySummary](capi-udmf-h.md#oh_udmf_destroysummary) or until the summary is populated again successfully. If no valid file name extension is available, *filenameExtensions is nullptr and *count is 0.

<!--Device-int OH_UDMF_GetSummaryFilenameExtensions(const OH_UDMF_Summary *summary, const char *const **filenameExtensions, int64_t *count)--><!--Device-int OH_UDMF_GetSummaryFilenameExtensions(const OH_UDMF_Summary *summary, const char *const **filenameExtensions, int64_t *count)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) \*summary | [in] Represents a pointer to an [OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md) instance. The pointer must not be NULL. |
| const char \*const \*\*filenameExtensions | [out] Represents the output array of file name extensions. Each element is a non-empty NUL-terminated ASCII string. This parameter becomes invalid after the [OH_UDMF_DestroySummary](capi-udmf-h.md#oh_udmf_destroysummary) method is called. The pointer must not be NULL. If this function returns any value other than [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode), *filenameExtensions is unchanged. |
| int64_t \*count | [out] Represents the number of file name extensions in the output array. The value is a non-negative integer within the range of int64_t and is 0 when no file name extension is available. The pointer must not be NULL. If this function returns any value other than [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode), *count is unchanged. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). <ul> <li>[UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success.</li> <li>[UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args.</li> </ul> |

**Reference**:

[OH_UDMF_Summary](capi-udmf-oh-udmf-summary.md)
[Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode)


### OH_Udmf_GetUnifiedData()

```c
int OH_Udmf_GetUnifiedData(const char* key, Udmf_Intention intention, OH_UdmfData* unifiedData)
```

**Description**

Get [OH_UdmfData](capi-udmf-oh-udmfdata.md) data from udmf database.

<!--Device-int OH_Udmf_GetUnifiedData(const char* key, Udmf_Intention intention, OH_UdmfData* unifiedData)--><!--Device-int OH_Udmf_GetUnifiedData(const char* key, Udmf_Intention intention, OH_UdmfData* unifiedData)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char\* key | Represents database store's key value. |
| [Udmf_Intention](capi-udmf-h.md#udmf_intention) intention | Represents data type [Udmf_Intention](capi-udmf-h.md#udmf_intention) |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* unifiedData | Represents output params of [OH_UdmfData](capi-udmf-oh-udmfdata.md); |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. [UDMF_ERR](capi-udmf-err-code-h.md#udmf_errcode) Internal data error. The possible cause is that the server is faulty or the memory is insufficient. |

**Reference**:

OH_UdmfProperty Udmf_Intention Udmf_ErrCode


### OH_Udmf_GetUnifiedDataByOptions()

```c
int OH_Udmf_GetUnifiedDataByOptions(OH_UdmfOptions* options, OH_UdmfData** dataArray, unsigned int* dataSize)
```

**Description**

Get [OH_UdmfData](capi-udmf-oh-udmfdata.md) data array from udmf database by intention.

<!--Device-int OH_Udmf_GetUnifiedDataByOptions(OH_UdmfOptions* options, OH_UdmfData** dataArray, unsigned int* dataSize)--><!--Device-int OH_Udmf_GetUnifiedDataByOptions(OH_UdmfOptions* options, OH_UdmfData** dataArray, unsigned int* dataSize)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)\* options | Represents a pointer to an instance of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\*\* dataArray | Represents output params of [OH_UdmfData](capi-udmf-oh-udmfdata.md). It should be accessed using [OH_UDMF_GetDataElementAt](capi-udmf-h.md#oh_udmf_getdataelementat) to retrieve elements by index. This pointer needs to be released using the [OH_Udmf_DestroyDataArray](capi-udmf-h.md#oh_udmf_destroydataarray) function. |
| unsigned int\* dataSize | Represents the data count of output params. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. [UDMF_ERR](capi-udmf-err-code-h.md#udmf_errcode) Internal data error. The possible cause is that the server is faulty or the memory is insufficient. |

**Reference**:

OH_UdmfData Udmf_Intention Udmf_ErrCode


### OH_Udmf_SetUnifiedData()

```c
int OH_Udmf_SetUnifiedData(Udmf_Intention intention, OH_UdmfData* unifiedData, char* key, unsigned int keyLen)
```

**Description**

Set [OH_UdmfData](capi-udmf-oh-udmfdata.md) data to database.

<!--Device-int OH_Udmf_SetUnifiedData(Udmf_Intention intention, OH_UdmfData* unifiedData, char* key, unsigned int keyLen)--><!--Device-int OH_Udmf_SetUnifiedData(Udmf_Intention intention, OH_UdmfData* unifiedData, char* key, unsigned int keyLen)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Udmf_Intention](capi-udmf-h.md#udmf_intention) intention | Represents data type [Udmf_Intention](capi-udmf-h.md#udmf_intention). |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* unifiedData | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| char\* key | Represents return value after set data to database successfully, it's memory size not less than [UDMF_KEY_BUFFER_LEN](capi-udmf-h.md#macros). |
| unsigned int keyLen | Represents size of key param. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. [UDMF_ERR](capi-udmf-err-code-h.md#udmf_errcode) Internal data error. The possible cause is that the server is faulty or the memory is insufficient. |

**Reference**:

OH_UdmfProperty Udmf_Intention Udmf_ErrCode


### OH_Udmf_SetUnifiedDataByOptions()

```c
int OH_Udmf_SetUnifiedDataByOptions(OH_UdmfOptions* options, OH_UdmfData* unifiedData, char* key, unsigned int keyLen)
```

**Description**

Set [OH_UdmfData](capi-udmf-oh-udmfdata.md) data to database with options.

<!--Device-int OH_Udmf_SetUnifiedDataByOptions(OH_UdmfOptions* options, OH_UdmfData* unifiedData, char* key, unsigned int keyLen)--><!--Device-int OH_Udmf_SetUnifiedDataByOptions(OH_UdmfOptions* options, OH_UdmfData* unifiedData, char* key, unsigned int keyLen)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)\* options | Represents a pointer to an instance of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* unifiedData | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| char\* key | Represents return value after set data to database successfully, it's memory size not less than [UDMF_KEY_BUFFER_LEN](capi-udmf-h.md#macros). |
| unsigned int keyLen | Represents size of key param. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. [UDMF_ERR](capi-udmf-err-code-h.md#udmf_errcode) Internal data error. The possible cause is that the server is faulty or the memory is insufficient. |

**Reference**:

OH_UdmfOptions OH_UdmfData Udmf_ErrCode


### OH_Udmf_UpdateUnifiedData()

```c
int OH_Udmf_UpdateUnifiedData(OH_UdmfOptions* options, OH_UdmfData* unifiedData)
```

**Description**

Update [OH_UdmfData](capi-udmf-oh-udmfdata.md) data to database with options.

<!--Device-int OH_Udmf_UpdateUnifiedData(OH_UdmfOptions* options, OH_UdmfData* unifiedData)--><!--Device-int OH_Udmf_UpdateUnifiedData(OH_UdmfOptions* options, OH_UdmfData* unifiedData)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)\* options | Represents a pointer to an instance of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\* unifiedData | Represents a pointer to an instance of [OH_UdmfData](capi-udmf-oh-udmfdata.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. [UDMF_ERR](capi-udmf-err-code-h.md#udmf_errcode) Internal data error. The possible cause is that the server is faulty or the memory is insufficient. |

**Reference**:

OH_UdmfOptions OH_UdmfData Udmf_ErrCode


### OH_Udmf_DeleteUnifiedData()

```c
int OH_Udmf_DeleteUnifiedData(OH_UdmfOptions* options, OH_UdmfData** dataArray, unsigned int* dataSize)
```

**Description**

Delete [OH_UdmfData](capi-udmf-oh-udmfdata.md) data of database with options.

<!--Device-int OH_Udmf_DeleteUnifiedData(OH_UdmfOptions* options, OH_UdmfData** dataArray, unsigned int* dataSize)--><!--Device-int OH_Udmf_DeleteUnifiedData(OH_UdmfOptions* options, OH_UdmfData** dataArray, unsigned int* dataSize)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md)\* options | Represents a pointer to an instance of [OH_UdmfOptions](capi-udmf-oh-udmfoptions.md). |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\*\* dataArray | Represents output params of [OH_UdmfData](capi-udmf-oh-udmfdata.md). It should be accessed using [OH_UDMF_GetDataElementAt](capi-udmf-h.md#oh_udmf_getdataelementat) to retrieve elements by index. This pointer needs to be released using the [OH_Udmf_DestroyDataArray](capi-udmf-h.md#oh_udmf_destroydataarray) function. |
| unsigned int\* dataSize | Represents the data count of output params. |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code of the execution. See [Udmf_ErrCode](capi-udmf-err-code-h.md#udmf_errcode). [UDMF_E_OK](capi-udmf-err-code-h.md#udmf_errcode) success. [UDMF_E_INVALID_PARAM](capi-udmf-err-code-h.md#udmf_errcode) The error code for common invalid args. [UDMF_ERR](capi-udmf-err-code-h.md#udmf_errcode) Internal data error. The possible cause is that the server is faulty or the memory is insufficient. |

**Reference**:

OH_UdmfData Udmf_Intention Udmf_ErrCode


### OH_UDMF_GetDataElementAt()

```c
OH_UdmfData* OH_UDMF_GetDataElementAt(OH_UdmfData** dataArray, unsigned int index)
```

**Description**

Gets the pointer to the element at the specified index from the input array.

<!--Device-OH_UdmfData* OH_UDMF_GetDataElementAt(OH_UdmfData** dataArray, unsigned int index)--><!--Device-OH_UdmfData* OH_UDMF_GetDataElementAt(OH_UdmfData** dataArray, unsigned int index)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\*\* dataArray | A pointer to an array of [OH_UdmfData](capi-udmf-oh-udmfdata.md) pointers. |
| unsigned int index | The index of the desired element. Note that the input index should not exceed the array range. |

**Returns**:

| Type | Description |
| -- | -- |
| [OH_UdmfData\*](capi-udmf-oh-udmfdata.md) | A pointer to the [OH_UdmfData](capi-udmf-oh-udmfdata.md) element at the specified index; returns NULL if the array is NULL. |

**Reference**:

[OH_UdmfData](capi-udmf-oh-udmfdata.md)


### OH_Udmf_DestroyDataArray()

```c
void OH_Udmf_DestroyDataArray(OH_UdmfData** dataArray, unsigned int dataSize)
```

**Description**

Destroy data array memory.

<!--Device-void OH_Udmf_DestroyDataArray(OH_UdmfData** dataArray, unsigned int dataSize)--><!--Device-void OH_Udmf_DestroyDataArray(OH_UdmfData** dataArray, unsigned int dataSize)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfData](capi-udmf-oh-udmfdata.md)\*\* dataArray | Represents a point to [OH_UdmfData](capi-udmf-oh-udmfdata.md). |
| unsigned int dataSize | Represents data size in list. |

**Reference**:

[OH_UdmfData](capi-udmf-oh-udmfdata.md)


### OH_UdmfProgressInfo_GetProgress()

```c
int OH_UdmfProgressInfo_GetProgress(OH_Udmf_ProgressInfo* progressInfo)
```

**Description**

Gets the progress from the {@OH_Udmf_ProgressInfo}.

<!--Device-int OH_UdmfProgressInfo_GetProgress(OH_Udmf_ProgressInfo* progressInfo)--><!--Device-int OH_UdmfProgressInfo_GetProgress(OH_Udmf_ProgressInfo* progressInfo)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Udmf_ProgressInfo](capi-udmf-oh-udmf-progressinfo.md)\* progressInfo | Represents a pointer to an instance of [OH_Udmf_ProgressInfo](capi-udmf-oh-udmf-progressinfo.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the progress. |

**Reference**:

[OH_Udmf_ProgressInfo](capi-udmf-oh-udmf-progressinfo.md)


### OH_UdmfProgressInfo_GetStatus()

```c
int OH_UdmfProgressInfo_GetStatus(OH_Udmf_ProgressInfo* progressInfo)
```

**Description**

Gets the status from the {@OH_Udmf_ProgressInfo}.

<!--Device-int OH_UdmfProgressInfo_GetStatus(OH_Udmf_ProgressInfo* progressInfo)--><!--Device-int OH_UdmfProgressInfo_GetStatus(OH_Udmf_ProgressInfo* progressInfo)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_Udmf_ProgressInfo](capi-udmf-oh-udmf-progressinfo.md)\* progressInfo | Represents a pointer to an instance of [OH_Udmf_ProgressInfo](capi-udmf-oh-udmf-progressinfo.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the status code. See [Udmf_ListenerStatus](capi-udmf-err-code-h.md#udmf_listenerstatus). |

**Reference**:

OH_Udmf_ProgressInfo Udmf_ListenerStatus


### OH_UdmfGetDataParams_Create()

```c
OH_UdmfGetDataParams* OH_UdmfGetDataParams_Create()
```

**Description**

Creates a pointer to the instance of the [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md).

<!--Device-OH_UdmfGetDataParams* OH_UdmfGetDataParams_Create()--><!--Device-OH_UdmfGetDataParams* OH_UdmfGetDataParams_Create()-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 15

**Returns**:

| Type | Description |
| -- | -- |
| [OH_UdmfGetDataParams\*](capi-udmf-oh-udmfgetdataparams.md) | If the operation is successful, a pointer to the instance of the [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md) structure is returned. If the operation is failed, nullptr is returned. |

**Reference**:

[OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md)


### OH_UdmfGetDataParams_Destroy()

```c
void OH_UdmfGetDataParams_Destroy(OH_UdmfGetDataParams* pThis)
```

**Description**

Destroy a pointer that points to an instance of [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md).

<!--Device-void OH_UdmfGetDataParams_Destroy(OH_UdmfGetDataParams* pThis)--><!--Device-void OH_UdmfGetDataParams_Destroy(OH_UdmfGetDataParams* pThis)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md)\* pThis | Represents a pointer to an instance of [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md). |

**Reference**:

[OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md)


### OH_UdmfGetDataParams_SetDestUri()

```c
void OH_UdmfGetDataParams_SetDestUri(OH_UdmfGetDataParams* params, const char* destUri)
```

**Description**

Sets the destination path in an asynchronous request parameter {@OH_UdmfGetDataParams}.If the destination path is set, file-type data is copied to the specified path, and the file-type data obtained in the callback is replaced with the URI of the destination path. If the destination path is not set, no file copy is performed, and the file-type data obtained in the callback is the URI of the source path. If the application involves complex file processing policies or needs to copy files to multiple paths, it is recommended not to set this parameter and let the application handle the file copy.

<!--Device-void OH_UdmfGetDataParams_SetDestUri(OH_UdmfGetDataParams* params, const char* destUri)--><!--Device-void OH_UdmfGetDataParams_SetDestUri(OH_UdmfGetDataParams* params, const char* destUri)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md)\* params | Represents a pointer to an instance of [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md). |
| const char\* destUri | Pointer to a destination uri. |

**Reference**:

[OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md)


### OH_UdmfGetDataParams_SetFileConflictOptions()

```c
void OH_UdmfGetDataParams_SetFileConflictOptions(OH_UdmfGetDataParams* params, const Udmf_FileConflictOptions options)
```

**Description**

Sets the file conflict options to the {@OH_UdmfGetDataParams}.

<!--Device-void OH_UdmfGetDataParams_SetFileConflictOptions(OH_UdmfGetDataParams* params, const Udmf_FileConflictOptions options)--><!--Device-void OH_UdmfGetDataParams_SetFileConflictOptions(OH_UdmfGetDataParams* params, const Udmf_FileConflictOptions options)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md)\* params | Represents a pointer to an instance of [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md). |
| [const Udmf_FileConflictOptions](capi-udmf-h.md#udmf_fileconflictoptions) options | Represents to the file conflict options. |

**Reference**:

OH_UdmfGetDataParams Udmf_FileConflictOptions


### OH_UdmfGetDataParams_SetProgressIndicator()

```c
void OH_UdmfGetDataParams_SetProgressIndicator(OH_UdmfGetDataParams* params, const Udmf_ProgressIndicator progressIndicator)
```

**Description**

Sets the progress indicator to the {@OH_UdmfGetDataParams}.

<!--Device-void OH_UdmfGetDataParams_SetProgressIndicator(OH_UdmfGetDataParams* params, const Udmf_ProgressIndicator progressIndicator)--><!--Device-void OH_UdmfGetDataParams_SetProgressIndicator(OH_UdmfGetDataParams* params, const Udmf_ProgressIndicator progressIndicator)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md)\* params | Represents a pointer to an instance of [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md). |
| [const Udmf_ProgressIndicator](capi-udmf-h.md#udmf_progressindicator) progressIndicator | Represents to the progress indicator. |

**Reference**:

OH_UdmfGetDataParams Udmf_ProgressIndicator


### OH_UdmfGetDataParams_SetDataProgressListener()

```c
void OH_UdmfGetDataParams_SetDataProgressListener(OH_UdmfGetDataParams* params, const OH_Udmf_DataProgressListener dataProgressListener)
```

**Description**

Sets the progress indicator to the {@OH_UdmfGetDataParams}.

<!--Device-void OH_UdmfGetDataParams_SetDataProgressListener(OH_UdmfGetDataParams* params, const OH_Udmf_DataProgressListener dataProgressListener)--><!--Device-void OH_UdmfGetDataParams_SetDataProgressListener(OH_UdmfGetDataParams* params, const OH_Udmf_DataProgressListener dataProgressListener)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 15

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md)\* params | Represents a pointer to an instance of [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md). |
| [const OH_Udmf_DataProgressListener](capi-udmf-h.md#oh_udmf_dataprogresslistener) dataProgressListener | Represents to the data progress listener. |

**Reference**:

OH_UdmfGetDataParams OH_Udmf_DataProgressListener


### OH_UdmfGetDataParams_SetAcceptableInfo()

```c
void OH_UdmfGetDataParams_SetAcceptableInfo(OH_UdmfGetDataParams* params, OH_UdmfDataLoadInfo* acceptableInfo)
```

**Description**

Sets the acceptable info to the {@OH_UdmfGetDataParams}.

<!--Device-void OH_UdmfGetDataParams_SetAcceptableInfo(OH_UdmfGetDataParams* params, OH_UdmfDataLoadInfo* acceptableInfo)--><!--Device-void OH_UdmfGetDataParams_SetAcceptableInfo(OH_UdmfGetDataParams* params, OH_UdmfDataLoadInfo* acceptableInfo)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md)\* params | Represents a pointer to an instance of [OH_UdmfGetDataParams](capi-udmf-oh-udmfgetdataparams.md). |
| [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)\* acceptableInfo | Represents a pointer to an instance of [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md). |

**Reference**:

OH_UdmfGetDataParams OH_UdmfDataLoadInfo


### OH_UdmfDataLoadParams_Create()

```c
OH_UdmfDataLoadParams* OH_UdmfDataLoadParams_Create()
```

**Description**

Creates a pointer to the instance of the [OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md).

<!--Device-OH_UdmfDataLoadParams* OH_UdmfDataLoadParams_Create()--><!--Device-OH_UdmfDataLoadParams* OH_UdmfDataLoadParams_Create()-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [OH_UdmfDataLoadParams\*](capi-udmf-oh-udmfdataloadparams.md) | If the operation is successful, a pointer to the instance of the [OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md) structure is returned. If the operation is failed, nullptr is returned. |

**Reference**:

[OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md)


### OH_UdmfDataLoadParams_Destroy()

```c
void OH_UdmfDataLoadParams_Destroy(OH_UdmfDataLoadParams* pThis)
```

**Description**

Destroy a pointer that points to an instance of [OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md).

<!--Device-void OH_UdmfDataLoadParams_Destroy(OH_UdmfDataLoadParams* pThis)--><!--Device-void OH_UdmfDataLoadParams_Destroy(OH_UdmfDataLoadParams* pThis)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md)\* pThis | Represents a pointer to an instance of [OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md). |

**Reference**:

[OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md)


### OH_UdmfDataLoadParams_SetLoadHandler()

```c
void OH_UdmfDataLoadParams_SetLoadHandler(OH_UdmfDataLoadParams* params, const OH_Udmf_DataLoadHandler dataLoadHandler)
```

**Description**

Sets the data load handler to the {@OH_UdmfDataLoadParams}.

<!--Device-void OH_UdmfDataLoadParams_SetLoadHandler(OH_UdmfDataLoadParams* params, const OH_Udmf_DataLoadHandler dataLoadHandler)--><!--Device-void OH_UdmfDataLoadParams_SetLoadHandler(OH_UdmfDataLoadParams* params, const OH_Udmf_DataLoadHandler dataLoadHandler)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md)\* params | Represents a pointer to an instance of [OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md). |
| [const OH_Udmf_DataLoadHandler](capi-udmf-h.md#oh_udmf_dataloadhandler) dataLoadHandler | Represents to the data load handler. |

**Reference**:

OH_UdmfDataLoadParams OH_Udmf_DataLoadHandler


### OH_UdmfDataLoadParams_SetDataLoadInfo()

```c
void OH_UdmfDataLoadParams_SetDataLoadInfo(OH_UdmfDataLoadParams* params, OH_UdmfDataLoadInfo* dataLoadInfo)
```

**Description**

Sets the data load info to the {@OH_UdmfDataLoadParams}.

<!--Device-void OH_UdmfDataLoadParams_SetDataLoadInfo(OH_UdmfDataLoadParams* params, OH_UdmfDataLoadInfo* dataLoadInfo)--><!--Device-void OH_UdmfDataLoadParams_SetDataLoadInfo(OH_UdmfDataLoadParams* params, OH_UdmfDataLoadInfo* dataLoadInfo)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md)\* params | Represents a pointer to an instance of [OH_UdmfDataLoadParams](capi-udmf-oh-udmfdataloadparams.md). |
| [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)\* dataLoadInfo | Represents a pointer to an instance of [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md). |

**Reference**:

OH_UdmfDataLoadParams OH_UdmfDataLoadInfo


### OH_UdmfDataLoadInfo_Create()

```c
OH_UdmfDataLoadInfo* OH_UdmfDataLoadInfo_Create()
```

**Description**

Creates a pointer to the instance of the [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md).

<!--Device-OH_UdmfDataLoadInfo* OH_UdmfDataLoadInfo_Create()--><!--Device-OH_UdmfDataLoadInfo* OH_UdmfDataLoadInfo_Create()-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [OH_UdmfDataLoadInfo\*](capi-udmf-oh-udmfdataloadinfo.md) | If the operation is successful, a pointer to the instance of the [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md) structure is returned. If the operation is failed, nullptr is returned. |

**Reference**:

[OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)


### OH_UdmfDataLoadInfo_Destroy()

```c
void OH_UdmfDataLoadInfo_Destroy(OH_UdmfDataLoadInfo* dataLoadInfo)
```

**Description**

Destroy the heap memory pointed to by the pointer of [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md). Note that this function cannot be called repeatedly for the same pointer.

<!--Device-void OH_UdmfDataLoadInfo_Destroy(OH_UdmfDataLoadInfo* dataLoadInfo)--><!--Device-void OH_UdmfDataLoadInfo_Destroy(OH_UdmfDataLoadInfo* dataLoadInfo)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)\* dataLoadInfo | Represents a pointer to an instance of [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md). |

**Reference**:

[OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)


### OH_UdmfDataLoadInfo_GetTypes()

```c
char** OH_UdmfDataLoadInfo_GetTypes(OH_UdmfDataLoadInfo* dataLoadInfo, unsigned int* count)
```

**Description**

Gets the types from the {@OH_UdmfDataLoadInfo}.

<!--Device-char** OH_UdmfDataLoadInfo_GetTypes(OH_UdmfDataLoadInfo* dataLoadInfo, unsigned int* count)--><!--Device-char** OH_UdmfDataLoadInfo_GetTypes(OH_UdmfDataLoadInfo* dataLoadInfo, unsigned int* count)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)\* dataLoadInfo | Represents a pointer to an instance of [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md). |
| unsigned int\* count | the types count of data. |

**Returns**:

| Type | Description |
| -- | -- |
| char\*\* | Returns the types of data. |

**Reference**:

[OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)


### OH_UdmfDataLoadInfo_SetType()

```c
void OH_UdmfDataLoadInfo_SetType(OH_UdmfDataLoadInfo* dataLoadInfo, const char* type)
```

**Description**

Sets the data type in a data load information {@OH_UdmfDataLoadInfo}.

<!--Device-void OH_UdmfDataLoadInfo_SetType(OH_UdmfDataLoadInfo* dataLoadInfo, const char* type)--><!--Device-void OH_UdmfDataLoadInfo_SetType(OH_UdmfDataLoadInfo* dataLoadInfo, const char* type)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)\* dataLoadInfo | Represents a pointer to an instance of [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md). |
| const char\* type | Represents the type of data. |

**Reference**:

[OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)


### OH_UdmfDataLoadInfo_GetRecordCount()

```c
int OH_UdmfDataLoadInfo_GetRecordCount(OH_UdmfDataLoadInfo* dataLoadInfo)
```

**Description**

Gets the record count from the {@OH_UdmfDataLoadInfo}.

<!--Device-int OH_UdmfDataLoadInfo_GetRecordCount(OH_UdmfDataLoadInfo* dataLoadInfo)--><!--Device-int OH_UdmfDataLoadInfo_GetRecordCount(OH_UdmfDataLoadInfo* dataLoadInfo)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)\* dataLoadInfo | Represents a pointer to an instance of [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md). |

**Returns**:

| Type | Description |
| -- | -- |
| int | Returns the record count. |

**Reference**:

[OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)


### OH_UdmfDataLoadInfo_SetRecordCount()

```c
void OH_UdmfDataLoadInfo_SetRecordCount(OH_UdmfDataLoadInfo* dataLoadInfo, unsigned int recordCount)
```

**Description**

Sets the record count to the {@OH_UdmfDataLoadInfo}.

<!--Device-void OH_UdmfDataLoadInfo_SetRecordCount(OH_UdmfDataLoadInfo* dataLoadInfo, unsigned int recordCount)--><!--Device-void OH_UdmfDataLoadInfo_SetRecordCount(OH_UdmfDataLoadInfo* dataLoadInfo, unsigned int recordCount)-End-->

**System capability**: SystemCapability.DistributedDataManager.UDMF.Core

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)\* dataLoadInfo | Represents a pointer to an instance of [OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md). |
| unsigned int recordCount | Represents the types of data. |

**Reference**:

[OH_UdmfDataLoadInfo](capi-udmf-oh-udmfdataloadinfo.md)



