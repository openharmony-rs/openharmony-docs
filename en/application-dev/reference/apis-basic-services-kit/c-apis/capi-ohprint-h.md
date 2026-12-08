# ohprint.h

## Overview

Declares APIs for discovering and connecting to printers, printing files, and querying the list of added printers and printer information. This module can be used to integrate the printing capability to an app, helping developers conveniently manage the printing process, including printer discovery, connection, task delivery, and status monitoring.

**File to Include**: <ohprint.h>

**Library**: libohprint.so

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

**Related module**: [Print](capi-basic-services-kit-print.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [Print_StringList](capi-print-print-stringlist.md) | Print_StringList | Represents a string list, which is used to transfer multiple strings in the print module. This struct uses the **count** field to record the number of strings and the **list** field to point to the string array. It can be used to transfer multiple strings in batches. For details about related APIs, see OH_Print. |
| [Print_Property](capi-print-print-property.md) | Print_Property | Describes the printer properties in key-value pair format. You can use this struct to obtain or set printer properties. |
| [Print_PropertyList](capi-print-print-propertylist.md) | Print_PropertyList | Defines a printer property list, which is used to store and manage printer properties. You can access and operate printer properties in batches by using the property count and the pointer to the property array. **count**<br>indicates the number of properties, and **list** is a pointer to the property array. The two parameters together indicate a complete set of printer properties, which is applicable to scenarios where multiple printer properties need to be queried or set. |
| [Print_Resolution](capi-print-print-resolution.md) | Print_Resolution | Represents the printing resolution, in dpi. This API can be used to control the fineness and quality of the print output. |
| [Print_Margin](capi-print-print-margin.md) | Print_Margin | Represents the margin information of a printed page. You can set the margins in the left, top, right, and bottom directions to control the print content area. This API can be used to precisely control the distance between the content and the paper edge during printing. Proper margin settings can prevent content overflow or clipping. |
| [Print_PageSize](capi-print-print-pagesize.md) | Print_PageSize | Represents the paper size information in a print task, including key attributes such as the paper ID, name, width, and height. This API can be used to specify or query paper specifications during printing configuration. |
| [Print_PrinterCapability](capi-print-print-printercapability.md) | Print_PrinterCapability | Describes the printer capabilities, including the supported colors, duplex modes, paper sizes, media types, print quality, paper sources, copies, resolution, print orientations, and advanced capabilities. This API can be used to query or match printer capabilities, helping developers configure and adapt print tasks based on printer capabilities. |
| [Print_DefaultValue](capi-print-print-defaultvalue.md) | Print_DefaultValue | Enumerates default attributes of a printer, including the color mode, duplex mode, media type, paper size, margin, paper source, print quality, copies, resolution, and orientation. |
| [Print_PrinterInfo](capi-print-print-printerinfo.md) | Print_PrinterInfo | Represents the printer information, including the printer status, capabilities, default attributes, and identification information (such as the printer ID, name, description, location, brand, model, and URI). This API can be used by apps to obtain and display detailed printer information in printing scenarios, helping developers select appropriate printers based on their capabilities and attributes. You can obtain the value by calling [OH_Print_StartPrinterDiscovery](capi-ohprint-h.md#oh_print_startprinterdiscovery) or [OH_Print_QueryPrinterInfo](capi-ohprint-h.md#oh_print_queryprinterinfo). |
| [Print_PrintJob](capi-print-print-printjob.md) | Print_PrintJob | Represents a print job, which is used to configure the attributes of a print job, including the number of copies, paper source, color mode, duplex mode, resolution, margin, orientation mode, print quality, document format, and advanced options. You can initiate a print job by populating this struct and submitting it to the print module API. |
| [Print_Range](capi-print-print-range.md) | Print_Range | Represents the print range, which is used to specify the page range in a print task. You can use **startPage**<br>and **endPage** to specify consecutive pages, or use **pagesArray** and **pagesArrayLen** to specify an array of non-consecutive pages to be printed. |
| [Print_PrintAttributes](capi-print-print-printattributes.md) | Print_PrintAttributes | Represents the print attributes to be configured in a print task, including the print range, paper size, margin, number of copies, duplex mode, color mode, print orientation, and print options. This API can be used to perform refined control over the print output. |
| [Print_PrintDocCallback](capi-print-print-printdoccallback.md) | Print_PrintDocCallback | Represents a callback for the printed document. This API can be used by native apps written in C or C++ to provide file generation and task status receiving capabilities for the print framework. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [Print_ErrorCode](#print_errorcode) | Print_ErrorCode | Enumerates the error codes. |
| [Print_PrinterState](#print_printerstate) | Print_PrinterState | Enumerates the printer states. |
| [Print_DiscoveryEvent](#print_discoveryevent) | Print_DiscoveryEvent | Enumerates the printer discovery events. |
| [Print_PrinterEvent](#print_printerevent) | Print_PrinterEvent | Enumerates the printer change events. |
| [Print_DuplexMode](#print_duplexmode) | Print_DuplexMode | Enumerates the duplex modes. |
| [Print_ColorMode](#print_colormode) | Print_ColorMode | Enumerates the color modes. |
| [Print_OrientationMode](#print_orientationmode) | Print_OrientationMode | Enumerates the orientation modes. |
| [Print_Quality](#print_quality) | Print_Quality | Enumerates the print qualities. |
| [Print_DocumentFormat](#print_documentformat) | Print_DocumentFormat | Enumerates the MIME types. |
| [Print_JobDocAdapterState](#print_jobdocadapterstate) | Print_JobDocAdapterState | Enumerates the print job adapter states. |
| [OH_Print_JobState](#oh_print_jobstate) | OH_Print_JobState | Enumerates the print job states. |

### Functions

| Name | typedef keyword | Description |
| -- | -- | -- |
| [typedef void(\*Print_WriteResultCallback)(const char \*jobId, uint32_t code)](#print_writeresultcallback) | Print_WriteResultCallback | Defines a callback used to return the file write-back result. |
| [typedef void(\*Print_OnStartLayoutWrite)(const char \*jobId, uint32_t fd, const Print_PrintAttributes \*oldAttrs, const Print_PrintAttributes \*newAttrs, Print_WriteResultCallback writeCallback)](#print_onstartlayoutwrite) | Print_OnStartLayoutWrite | Defines a callback to be invoked when the file write-back starts. |
| [typedef void(\*Print_OnJobStateChanged)(const char \*jobId, uint32_t state)](#print_onjobstatechanged) | Print_OnJobStateChanged | Defines a callback to be invoked when the print job state changes. |
| [typedef void (\*Print_PrinterDiscoveryCallback)(Print_DiscoveryEvent event, const Print_PrinterInfo \*printerInfo)](#print_printerdiscoverycallback) | Print_PrinterDiscoveryCallback | Defines a callback used to return the discovered printers. |
| [typedef void (\*Print_PrinterChangeCallback)(Print_PrinterEvent event, const Print_PrinterInfo \*printerInfo)](#print_printerchangecallback) | Print_PrinterChangeCallback | Defines a callback to be invoked when a printer is changed. |
| [Print_ErrorCode OH_Print_Init()](#oh_print_init) | - | Checks and starts the print service, initializes the print client, and connects it with the print service. Before calling other print APIs, you must call this API to complete initialization. Otherwise, other APIs cannot work properly because the connection to the print service is not established. After using the print service, call **OH_Print_Release()** to terminate the connection and release the print client resources. Otherwise, the connection to the print service will not be closed and the client resource leak may occur. |
| [Print_ErrorCode OH_Print_Release()](#oh_print_release) | - | Disconnects from the print service, unregister all registered callbacks, and releases the print client resources. |
| [Print_ErrorCode OH_Print_StartPrinterDiscovery(Print_PrinterDiscoveryCallback callback)](#oh_print_startprinterdiscovery) | - | Starts printer discovery. During the discovery process, you can use **Print_PrinterDiscoveryCallback** to notify printer discovery events and obtain the printer information from **Print_PrinterInfo**. After the discovery is complete, you can call **OH_Print_StopPrinterDiscovery()** to stop the discovery process. Otherwise, the discovery process will continue, consuming system resources. |
| [Print_ErrorCode OH_Print_StopPrinterDiscovery()](#oh_print_stopprinterdiscovery) | - | Stops printer discovery. |
| [Print_ErrorCode OH_Print_ConnectPrinter(const char \*printerId)](#oh_print_connectprinter) | - | Connects to a printer by the printer ID. |
| [Print_ErrorCode OH_Print_StartPrintJob(const Print_PrintJob \*printJob)](#oh_print_startprintjob) | - | Starts a print job. Before calling this API, ensure that the printer to be used is in the list of connected printers. |
| [Print_ErrorCode OH_Print_RegisterPrinterChangeListener(Print_PrinterChangeCallback callback)](#oh_print_registerprinterchangelistener) | - | Registers a listener for printer changes. When you no longer need to listen for printer change events, call **OH_Print_UnregisterPrinterChangeListener()** to unregister the listener. If the listener is not unregistered, it may cause unnecessary calls and resource usage. |
| [void OH_Print_UnregisterPrinterChangeListener()](#oh_print_unregisterprinterchangelistener) | - | Unregisters this listener for printer changes. |
| [Print_ErrorCode OH_Print_QueryPrinterList(Print_StringList \*printerIdList)](#oh_print_queryprinterlist) | - | Queries the list of added printers. After using this API, call **OH_Print_ReleasePrinterList()** to release the memory occupied by the query result. Otherwise, memory leak may occur. |
| [void OH_Print_ReleasePrinterList(Print_StringList \*printerIdList)](#oh_print_releaseprinterlist) | - | Releases the memory used to store the printer list. The input pointer must come from the query result of **OH_Print_QueryPrinterList()**. |
| [Print_ErrorCode OH_Print_QueryPrinterInfo(const char \*printerId, Print_PrinterInfo \*\*printerInfo)](#oh_print_queryprinterinfo) | - | Queries printer information by printer ID. After using this API, call **OH_Print_ReleasePrinterInfo()** to release the memory occupied by the query result. Otherwise, memory leak may occur. |
| [void OH_Print_ReleasePrinterInfo(Print_PrinterInfo \*printerInfo)](#oh_print_releaseprinterinfo) | - | Releases the memory allocated for querying the printer information. The input pointer must come from the query result of **OH_Print_QueryPrinterInfo()**. |
| [Print_ErrorCode OH_Print_LaunchPrinterManager()](#oh_print_launchprintermanager) | - | Starts the printer management window of the system. |
| [Print_ErrorCode OH_Print_QueryPrinterProperties(const char \*printerId, const Print_StringList \*propertyKeyList, Print_PropertyList \*propertyList)](#oh_print_queryprinterproperties) | - | Queries the printer properties based on the list of property keys. After using this API, call **OH_Print_ReleasePrinterProperties()** to release the memory occupied by the query result. Otherwise, memory leak may occur. |
| [void OH_Print_ReleasePrinterProperties(Print_PropertyList \*propertyList)](#oh_print_releaseprinterproperties) | - | Releases the memory used to store the property list. The input pointer must come from the query result of **OH_Print_QueryPrinterProperties()**. |
| [Print_ErrorCode OH_Print_UpdatePrinterProperties(const char \*printerId, const Print_PropertyList \*propertyList)](#oh_print_updateprinterproperties) | - | Updates the printer properties based on the KV pairs.(Deprecated) |
| [Print_ErrorCode OH_Print_RestorePrinterProperties(const char \*printerId, const Print_StringList \*propertyKeyList)](#oh_print_restoreprinterproperties) | - | Restores printer properties to the default settings based on the property key list.(Deprecated) |
| [Print_ErrorCode OH_Print_StartPrintByNative(const char \*printJobName, Print_PrintDocCallback printDocCallback, void \*context)](#oh_print_startprintbynative) | - | Starts the system printing app. This API enables users to select a printer and set printing parameters (such as the number of copies, double-sided printing, and color) using the system printing app before printing. |
| [typedef void(\*OH_Print_OnJobStateChanged)(const char \*jobId, OH_Print_JobState state)](#oh_print_onjobstatechanged) | OH_Print_OnJobStateChanged | Defines a callback to be invoked when the print job state changes. Compared with **Print_OnJobStateChanged**<br>(which uses uint32_t to indicate the state and is available since API version 13), this callback uses the **OH_Print_JobState** enumeration to indicate the job state, which is clearer in semantics and more secure in type. |
| [Print_ErrorCode OH_Print_StartPrintWithJobStateCallback(const Print_PrintJob \*printJob, OH_Print_OnJobStateChanged jobStateChangedCb)](#oh_print_startprintwithjobstatecallback) | - | Starts a print job with the callback to be invoked when the print job state changes. This API can be used to listen for the print job execution status, such as success, failure, and cancellation. Before calling this API, ensure that the printer to be used is in the list of connected printers. If you do not need to listen for task status changes, call **OH_Print_StartPrintJob**. |

## Enum type description

### Print_ErrorCode

```c
enum Print_ErrorCode
```

**Description**

Enumerates the error codes.

<!--Device-enum Print_ErrorCode--><!--Device-enum Print_ErrorCode-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

| Enum item | Description |
| -- | -- |
| PRINT_ERROR_NONE = 0 | Operation successful.<br><!--Device-PRINT_ERROR_NONE = 0--><!--Device-PRINT_ERROR_NONE = 0-End--> |
| PRINT_ERROR_NO_PERMISSION = 201 | Permission verification failed. Ensure that the corresponding permission has been declared in the app configuration.<br><!--Device-PRINT_ERROR_NO_PERMISSION = 201--><!--Device-PRINT_ERROR_NO_PERMISSION = 201-End--> |
| PRINT_ERROR_INVALID_PARAMETER = 401 | Invalid parameter. Check the type and value range of the passed parameter.<br><!--Device-PRINT_ERROR_INVALID_PARAMETER = 401--><!--Device-PRINT_ERROR_INVALID_PARAMETER = 401-End--> |
| PRINT_ERROR_GENERIC_FAILURE = 24300001 | Generic internal error. Check the running status of the printing service and try again.<br><!--Device-PRINT_ERROR_GENERIC_FAILURE = 24300001--><!--Device-PRINT_ERROR_GENERIC_FAILURE = 24300001-End--> |
| PRINT_ERROR_RPC_FAILURE = 24300002 | RPC communication error. Ensure that the printing service has been started and try again.<br><!--Device-PRINT_ERROR_RPC_FAILURE = 24300002--><!--Device-PRINT_ERROR_RPC_FAILURE = 24300002-End--> |
| PRINT_ERROR_SERVER_FAILURE = 24300003 | Server error. Check the running status of the printing service.<br><!--Device-PRINT_ERROR_SERVER_FAILURE = 24300003--><!--Device-PRINT_ERROR_SERVER_FAILURE = 24300003-End--> |
| PRINT_ERROR_INVALID_EXTENSION = 24300004 | Invalid extension. Ensure that a valid printing extension has been installed.<br><!--Device-PRINT_ERROR_INVALID_EXTENSION = 24300004--><!--Device-PRINT_ERROR_INVALID_EXTENSION = 24300004-End--> |
| PRINT_ERROR_INVALID_PRINTER = 24300005 | Invalid printer. Ensure that the printer is in the list of discovered or connected printers.<br><!--Device-PRINT_ERROR_INVALID_PRINTER = 24300005--><!--Device-PRINT_ERROR_INVALID_PRINTER = 24300005-End--> |
| PRINT_ERROR_INVALID_PRINT_JOB = 24300006 | Invalid print task. Ensure that the print task information is complete and the printer is connected.<br><!--Device-PRINT_ERROR_INVALID_PRINT_JOB = 24300006--><!--Device-PRINT_ERROR_INVALID_PRINT_JOB = 24300006-End--> |
| PRINT_ERROR_FILE_IO = 24300007 | Failure to read data from or write data to the file. Check the file path and access permission.<br><!--Device-PRINT_ERROR_FILE_IO = 24300007--><!--Device-PRINT_ERROR_FILE_IO = 24300007-End--> |
| PRINT_ERROR_UNKNOWN = 24300255 | Unknown error. Check the printing service status and try again. If the issue persists, contact technical support.<br><!--Device-PRINT_ERROR_UNKNOWN = 24300255--><!--Device-PRINT_ERROR_UNKNOWN = 24300255-End--> |

### Print_PrinterState

```c
enum Print_PrinterState
```

**Description**

Enumerates the printer states.

<!--Device-enum Print_PrinterState--><!--Device-enum Print_PrinterState-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

| Enum item | Description |
| -- | -- |
| PRINTER_IDLE | The printer is idle.<br><!--Device-PRINTER_IDLE--><!--Device-PRINTER_IDLE-End--> |
| PRINTER_BUSY | The printer is busy.<br><!--Device-PRINTER_BUSY--><!--Device-PRINTER_BUSY-End--> |
| PRINTER_UNAVAILABLE | The printer is unavailable.<br><!--Device-PRINTER_UNAVAILABLE--><!--Device-PRINTER_UNAVAILABLE-End--> |

### Print_DiscoveryEvent

```c
enum Print_DiscoveryEvent
```

**Description**

Enumerates the printer discovery events.

<!--Device-enum Print_DiscoveryEvent--><!--Device-enum Print_DiscoveryEvent-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

| Enum item | Description |
| -- | -- |
| PRINTER_DISCOVERED = 0 | Printer discovered.<br><!--Device-PRINTER_DISCOVERED = 0--><!--Device-PRINTER_DISCOVERED = 0-End--> |
| PRINTER_LOST = 1 | Printer lost.<br><!--Device-PRINTER_LOST = 1--><!--Device-PRINTER_LOST = 1-End--> |
| PRINTER_CONNECTING = 2 | Printer connecting.<br><!--Device-PRINTER_CONNECTING = 2--><!--Device-PRINTER_CONNECTING = 2-End--> |
| PRINTER_CONNECTED = 3 | Printer connected.<br><!--Device-PRINTER_CONNECTED = 3--><!--Device-PRINTER_CONNECTED = 3-End--> |

### Print_PrinterEvent

```c
enum Print_PrinterEvent
```

**Description**

Enumerates the printer change events.

<!--Device-enum Print_PrinterEvent--><!--Device-enum Print_PrinterEvent-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

| Enum item | Description |
| -- | -- |
| PRINTER_ADDED = 0 | Printer added.<br><!--Device-PRINTER_ADDED = 0--><!--Device-PRINTER_ADDED = 0-End--> |
| PRINTER_DELETED = 1 | Printer deleted.<br><!--Device-PRINTER_DELETED = 1--><!--Device-PRINTER_DELETED = 1-End--> |
| PRINTER_STATE_CHANGED = 2 | Printer changed.<br><!--Device-PRINTER_STATE_CHANGED = 2--><!--Device-PRINTER_STATE_CHANGED = 2-End--> |
| PRINTER_INFO_CHANGED = 3 | Printer information changed.<br><!--Device-PRINTER_INFO_CHANGED = 3--><!--Device-PRINTER_INFO_CHANGED = 3-End--> |

### Print_DuplexMode

```c
enum Print_DuplexMode
```

**Description**

Enumerates the duplex modes.

<!--Device-enum Print_DuplexMode--><!--Device-enum Print_DuplexMode-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

| Enum item | Description |
| -- | -- |
| DUPLEX_MODE_ONE_SIDED = 0 | Single-sided mode.<br><!--Device-DUPLEX_MODE_ONE_SIDED = 0--><!--Device-DUPLEX_MODE_ONE_SIDED = 0-End--> |
| DUPLEX_MODE_TWO_SIDED_LONG_EDGE = 1 | Duplex mode with flipping on long edge.<br><!--Device-DUPLEX_MODE_TWO_SIDED_LONG_EDGE = 1--><!--Device-DUPLEX_MODE_TWO_SIDED_LONG_EDGE = 1-End--> |
| DUPLEX_MODE_TWO_SIDED_SHORT_EDGE = 2 | Duplex mode with flipping on short edge.<br><!--Device-DUPLEX_MODE_TWO_SIDED_SHORT_EDGE = 2--><!--Device-DUPLEX_MODE_TWO_SIDED_SHORT_EDGE = 2-End--> |

### Print_ColorMode

```c
enum Print_ColorMode
```

**Description**

Enumerates the color modes.

<!--Device-enum Print_ColorMode--><!--Device-enum Print_ColorMode-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

| Enum item | Description |
| -- | -- |
| COLOR_MODE_MONOCHROME = 0 | B/W mode.<br><!--Device-COLOR_MODE_MONOCHROME = 0--><!--Device-COLOR_MODE_MONOCHROME = 0-End--> |
| COLOR_MODE_COLOR = 1 | Color mode. The color mode is suitable for documents (such as images) that require color display. The monochrome mode is suitable for printing plain text or drafts to save consumables. The automatic mode allows the system to automatically select the color mode.<br><!--Device-COLOR_MODE_COLOR = 1--><!--Device-COLOR_MODE_COLOR = 1-End--> |
| COLOR_MODE_AUTO = 2 | Auto mode.<br><!--Device-COLOR_MODE_AUTO = 2--><!--Device-COLOR_MODE_AUTO = 2-End--> |

### Print_OrientationMode

```c
enum Print_OrientationMode
```

**Description**

Enumerates the orientation modes.

<!--Device-enum Print_OrientationMode--><!--Device-enum Print_OrientationMode-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

| Enum item | Description |
| -- | -- |
| ORIENTATION_MODE_PORTRAIT = 0 | Portrait mode.<br><!--Device-ORIENTATION_MODE_PORTRAIT = 0--><!--Device-ORIENTATION_MODE_PORTRAIT = 0-End--> |
| ORIENTATION_MODE_LANDSCAPE = 1 | Landscape mode.<br><!--Device-ORIENTATION_MODE_LANDSCAPE = 1--><!--Device-ORIENTATION_MODE_LANDSCAPE = 1-End--> |
| ORIENTATION_MODE_REVERSE_LANDSCAPE = 2 | Reverse landscape mode.<br><!--Device-ORIENTATION_MODE_REVERSE_LANDSCAPE = 2--><!--Device-ORIENTATION_MODE_REVERSE_LANDSCAPE = 2-End--> |
| ORIENTATION_MODE_REVERSE_PORTRAIT = 3 | Reverse portrait mode.<br><!--Device-ORIENTATION_MODE_REVERSE_PORTRAIT = 3--><!--Device-ORIENTATION_MODE_REVERSE_PORTRAIT = 3-End--> |
| ORIENTATION_MODE_NONE = 4 | Not specified.<br><!--Device-ORIENTATION_MODE_NONE = 4--><!--Device-ORIENTATION_MODE_NONE = 4-End--> |

### Print_Quality

```c
enum Print_Quality
```

**Description**

Enumerates the print qualities.

<!--Device-enum Print_Quality--><!--Device-enum Print_Quality-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

| Enum item | Description |
| -- | -- |
| PRINT_QUALITY_DRAFT = 3 | Draft-quality mode.<br><!--Device-PRINT_QUALITY_DRAFT = 3--><!--Device-PRINT_QUALITY_DRAFT = 3-End--> |
| PRINT_QUALITY_NORMAL = 4 | Normal-quality mode.<br><!--Device-PRINT_QUALITY_NORMAL = 4--><!--Device-PRINT_QUALITY_NORMAL = 4-End--> |
| PRINT_QUALITY_HIGH = 5 | High-quality mode.<br><!--Device-PRINT_QUALITY_HIGH = 5--><!--Device-PRINT_QUALITY_HIGH = 5-End--> |

### Print_DocumentFormat

```c
enum Print_DocumentFormat
```

**Description**

Enumerates the MIME types.

<!--Device-enum Print_DocumentFormat--><!--Device-enum Print_DocumentFormat-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

| Enum item | Description |
| -- | -- |
| DOCUMENT_FORMAT_AUTO | application/octet-stream.<br><!--Device-DOCUMENT_FORMAT_AUTO--><!--Device-DOCUMENT_FORMAT_AUTO-End--> |
| DOCUMENT_FORMAT_JPEG | image/jpeg.<br><!--Device-DOCUMENT_FORMAT_JPEG--><!--Device-DOCUMENT_FORMAT_JPEG-End--> |
| DOCUMENT_FORMAT_PDF | application/pdf.<br><!--Device-DOCUMENT_FORMAT_PDF--><!--Device-DOCUMENT_FORMAT_PDF-End--> |
| DOCUMENT_FORMAT_POSTSCRIPT | application/postscript.<br><!--Device-DOCUMENT_FORMAT_POSTSCRIPT--><!--Device-DOCUMENT_FORMAT_POSTSCRIPT-End--> |
| DOCUMENT_FORMAT_TEXT | text/plain.<br><!--Device-DOCUMENT_FORMAT_TEXT--><!--Device-DOCUMENT_FORMAT_TEXT-End--> |

### Print_JobDocAdapterState

```c
enum Print_JobDocAdapterState
```

**Description**

Enumerates the print job adapter states.

<!--Device-enum Print_JobDocAdapterState--><!--Device-enum Print_JobDocAdapterState-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 13

| Enum item | Description |
| -- | -- |
| PRINT_DOC_ADAPTER_PREVIEW_ABILITY_DESTROY = 0 | Print job preview destroyed.<br><!--Device-PRINT_DOC_ADAPTER_PREVIEW_ABILITY_DESTROY = 0--><!--Device-PRINT_DOC_ADAPTER_PREVIEW_ABILITY_DESTROY = 0-End--> |
| PRINT_DOC_ADAPTER_PRINT_TASK_SUCCEED = 1 | Successful print job.<br><!--Device-PRINT_DOC_ADAPTER_PRINT_TASK_SUCCEED = 1--><!--Device-PRINT_DOC_ADAPTER_PRINT_TASK_SUCCEED = 1-End--> |
| PRINT_DOC_ADAPTER_PRINT_TASK_FAIL = 2 | Print job failed.<br><!--Device-PRINT_DOC_ADAPTER_PRINT_TASK_FAIL = 2--><!--Device-PRINT_DOC_ADAPTER_PRINT_TASK_FAIL = 2-End--> |
| PRINT_DOC_ADAPTER_PRINT_TASK_CANCEL = 3 | Print job canceled.<br><!--Device-PRINT_DOC_ADAPTER_PRINT_TASK_CANCEL = 3--><!--Device-PRINT_DOC_ADAPTER_PRINT_TASK_CANCEL = 3-End--> |
| PRINT_DOC_ADAPTER_PRINT_TASK_BLOCK = 4 | Print job blocked.<br><!--Device-PRINT_DOC_ADAPTER_PRINT_TASK_BLOCK = 4--><!--Device-PRINT_DOC_ADAPTER_PRINT_TASK_BLOCK = 4-End--> |
| PRINT_DOC_ADAPTER_PREVIEW_ABILITY_DESTROY_FOR_CANCELED = 5 | Print job preview destroyed due to cancellation.<br><!--Device-PRINT_DOC_ADAPTER_PREVIEW_ABILITY_DESTROY_FOR_CANCELED = 5--><!--Device-PRINT_DOC_ADAPTER_PREVIEW_ABILITY_DESTROY_FOR_CANCELED = 5-End--> |
| PRINT_DOC_ADAPTER_PREVIEW_ABILITY_DESTROY_FOR_STARTED = 6 | Print job preview destroyed due to startup.<br><!--Device-PRINT_DOC_ADAPTER_PREVIEW_ABILITY_DESTROY_FOR_STARTED = 6--><!--Device-PRINT_DOC_ADAPTER_PREVIEW_ABILITY_DESTROY_FOR_STARTED = 6-End--> |

### OH_Print_JobState

```c
enum OH_Print_JobState
```

**Description**

Enumerates the print job states.

<!--Device-enum OH_Print_JobState--><!--Device-enum OH_Print_JobState-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 24

| Enum item | Description |
| -- | -- |
| OH_PRINT_JOB_SUCCEED = 0 | Successful print job.<br><!--Device-OH_PRINT_JOB_SUCCEED = 0--><!--Device-OH_PRINT_JOB_SUCCEED = 0-End--> |
| OH_PRINT_JOB_FAIL = 1 | Print job failed.<br><!--Device-OH_PRINT_JOB_FAIL = 1--><!--Device-OH_PRINT_JOB_FAIL = 1-End--> |
| OH_PRINT_JOB_CANCEL = 2 | Print job canceled.<br><!--Device-OH_PRINT_JOB_CANCEL = 2--><!--Device-OH_PRINT_JOB_CANCEL = 2-End--> |
| OH_PRINT_JOB_BLOCK = 3 | Print job blocked.<br><!--Device-OH_PRINT_JOB_BLOCK = 3--><!--Device-OH_PRINT_JOB_BLOCK = 3-End--> |


## Function description

### Print_WriteResultCallback()

```c
typedef void(*Print_WriteResultCallback)(const char *jobId, uint32_t code)
```

**Description**

Defines a callback used to return the file write-back result.

<!--Device-typedef void(*Print_WriteResultCallback)(const char *jobId, uint32_t code)--><!--Device-typedef void(*Print_WriteResultCallback)(const char *jobId, uint32_t code)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*jobId | Pointer to the print job ID. |
| uint32_t code | File write-back result. **0**: The file is successfully created. **1**: The file fails to be created.  **2**: The file is successfully created but not rendered. |

### Print_OnStartLayoutWrite()

```c
typedef void(*Print_OnStartLayoutWrite)(const char *jobId, uint32_t fd, const Print_PrintAttributes *oldAttrs, const Print_PrintAttributes *newAttrs, Print_WriteResultCallback writeCallback)
```

**Description**

Defines a callback to be invoked when the file write-back starts.

<!--Device-typedef void(*Print_OnStartLayoutWrite)(const char *jobId, uint32_t fd, const Print_PrintAttributes *oldAttrs, const Print_PrintAttributes *newAttrs, Print_WriteResultCallback writeCallback)--><!--Device-typedef void(*Print_OnStartLayoutWrite)(const char *jobId, uint32_t fd, const Print_PrintAttributes *oldAttrs, const Print_PrintAttributes *newAttrs, Print_WriteResultCallback writeCallback)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*jobId | Pointer to the print job ID. |
| uint32_t fd | File descriptor to write. |
| [const Print_PrintAttributes](capi-print-print-printattributes.md) \*oldAttrs | Pointer to the print attributes of the previous print job. |
| [const Print_PrintAttributes](capi-print-print-printattributes.md) \*newAttrs | Pointer to the print attributes of the current print job. |
| [Print_WriteResultCallback](capi-ohprint-h.md#print_writeresultcallback) writeCallback | Defines a callback used to return the file write-back result. |

### Print_OnJobStateChanged()

```c
typedef void(*Print_OnJobStateChanged)(const char *jobId, uint32_t state)
```

**Description**

Defines a callback to be invoked when the print job state changes.

<!--Device-typedef void(*Print_OnJobStateChanged)(const char *jobId, uint32_t state)--><!--Device-typedef void(*Print_OnJobStateChanged)(const char *jobId, uint32_t state)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*jobId | Pointer to the print job ID. |
| uint32_t state | Status of the current print task. For details about the values and meanings, see [OH_Print_JobState](capi-ohprint-h.md#oh_print_jobstate). |

### Print_PrinterDiscoveryCallback()

```c
typedef void (*Print_PrinterDiscoveryCallback)(Print_DiscoveryEvent event, const Print_PrinterInfo *printerInfo)
```

**Description**

Defines a callback used to return the discovered printers.

<!--Device-typedef void (*Print_PrinterDiscoveryCallback)(Print_DiscoveryEvent event, const Print_PrinterInfo *printerInfo)--><!--Device-typedef void (*Print_PrinterDiscoveryCallback)(Print_DiscoveryEvent event, const Print_PrinterInfo *printerInfo)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Print_DiscoveryEvent](capi-ohprint-h.md#print_discoveryevent) event | Printer discovery event. |
| [const Print_PrinterInfo](capi-print-print-printerinfo.md) \*printerInfo | Printer information when the discovery event occurs. |

### Print_PrinterChangeCallback()

```c
typedef void (*Print_PrinterChangeCallback)(Print_PrinterEvent event, const Print_PrinterInfo *printerInfo)
```

**Description**

Defines a callback to be invoked when a printer is changed.

<!--Device-typedef void (*Print_PrinterChangeCallback)(Print_PrinterEvent event, const Print_PrinterInfo *printerInfo)--><!--Device-typedef void (*Print_PrinterChangeCallback)(Print_PrinterEvent event, const Print_PrinterInfo *printerInfo)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Print_PrinterEvent](capi-ohprint-h.md#print_printerevent) event | Printer change event during the running of the print service. |
| [const Print_PrinterInfo](capi-print-print-printerinfo.md) \*printerInfo | Printer information when the change event occurs. |

### OH_Print_Init()

```c
Print_ErrorCode OH_Print_Init()
```

**Description**

Checks and starts the print service, initializes the print client, and connects it with the print service. Before calling other print APIs, you must call this API to complete initialization. Otherwise, other APIs cannot work properly because the connection to the print service is not established. After using the print service, call **OH_Print_Release()** to terminate the connection and release the print client resources. Otherwise, the connection to the print service will not be closed and the client resource leak may occur.

<!--Device-Print_ErrorCode OH_Print_Init()--><!--Device-Print_ErrorCode OH_Print_Init()-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: {@code ohos.permission.PRINT}

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_NO_PERMISSION](capi-ohprint-h.md#print_errorcode): The **ohos.permission.PRINT** permission is required. <br>[PRINT_ERROR_RPC_FAILURE](capi-ohprint-h.md#print_errorcode): The print service fails to be connected. <br>[PRINT_ERROR_SERVER_FAILURE](capi-ohprint-h.md#print_errorcode): The CUPS service fails to be started. |

### OH_Print_Release()

```c
Print_ErrorCode OH_Print_Release()
```

**Description**

Disconnects from the print service, unregister all registered callbacks, and releases the print client resources.

<!--Device-Print_ErrorCode OH_Print_Release()--><!--Device-Print_ErrorCode OH_Print_Release()-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>Currently, no other error codes will be returned. |

### OH_Print_StartPrinterDiscovery()

```c
Print_ErrorCode OH_Print_StartPrinterDiscovery(Print_PrinterDiscoveryCallback callback)
```

**Description**

Starts printer discovery. During the discovery process, you can use **Print_PrinterDiscoveryCallback** to notify printer discovery events and obtain the printer information from **Print_PrinterInfo**. After the discovery is complete, you can call **OH_Print_StopPrinterDiscovery()** to stop the discovery process. Otherwise, the discovery process will continue, consuming system resources.

<!--Device-Print_ErrorCode OH_Print_StartPrinterDiscovery(Print_PrinterDiscoveryCallback callback)--><!--Device-Print_ErrorCode OH_Print_StartPrinterDiscovery(Print_PrinterDiscoveryCallback callback)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: {@code ohos.permission.PRINT}

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Print_PrinterDiscoveryCallback](capi-ohprint-h.md#print_printerdiscoverycallback) callback | [Print_PrinterDiscoveryCallback](capi-ohprint-h.md#print_printerdiscoverycallback) to be invoked when a printer is discovered. |

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_NO_PERMISSION](capi-ohprint-h.md#print_errorcode): The **ohos.permission.PRINT** permission is required. <br>[PRINT_ERROR_RPC_FAILURE](capi-ohprint-h.md#print_errorcode): The print service fails to be connected. <br>[PRINT_ERROR_SERVER_FAILURE](capi-ohprint-h.md#print_errorcode): The print extension list fails to be obtained from the BMS. <br>[PRINT_ERROR_INVALID_EXTENSION](capi-ohprint-h.md#print_errorcode): No available print extension is found. |

### OH_Print_StopPrinterDiscovery()

```c
Print_ErrorCode OH_Print_StopPrinterDiscovery()
```

**Description**

Stops printer discovery.

<!--Device-Print_ErrorCode OH_Print_StopPrinterDiscovery()--><!--Device-Print_ErrorCode OH_Print_StopPrinterDiscovery()-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: {@code ohos.permission.PRINT}

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_NO_PERMISSION](capi-ohprint-h.md#print_errorcode): The **ohos.permission.PRINT** permission is required. <br>[PRINT_ERROR_RPC_FAILURE](capi-ohprint-h.md#print_errorcode): The print service fails to be connected. |

### OH_Print_ConnectPrinter()

```c
Print_ErrorCode OH_Print_ConnectPrinter(const char *printerId)
```

**Description**

Connects to a printer by the printer ID.

<!--Device-Print_ErrorCode OH_Print_ConnectPrinter(const char *printerId)--><!--Device-Print_ErrorCode OH_Print_ConnectPrinter(const char *printerId)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: {@code ohos.permission.PRINT}

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*printerId | ID of the printer to connect to. The printer must be in the list of discovered printers. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_NO_PERMISSION](capi-ohprint-h.md#print_errorcode): The **ohos.permission.PRINT** permission is required. <br>[PRINT_ERROR_RPC_FAILURE](capi-ohprint-h.md#print_errorcode): The print service fails to be connected. <br>[PRINT_ERROR_INVALID_PRINTER](capi-ohprint-h.md#print_errorcode): Printer does not exist in the list of discovered printers. <br>[PRINT_ERROR_SERVER_FAILURE](capi-ohprint-h.md#print_errorcode): The printer extension cannot be found. |

### OH_Print_StartPrintJob()

```c
Print_ErrorCode OH_Print_StartPrintJob(const Print_PrintJob *printJob)
```

**Description**

Starts a print job. Before calling this API, ensure that the printer to be used is in the list of connected printers.

<!--Device-Print_ErrorCode OH_Print_StartPrintJob(const Print_PrintJob *printJob)--><!--Device-Print_ErrorCode OH_Print_StartPrintJob(const Print_PrintJob *printJob)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: {@code ohos.permission.PRINT}

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const Print_PrintJob](capi-print-print-printjob.md) \*printJob | Pointer to the [Print_PrintJob](capi-print-print-printjob.md) instance. The value cannot be null. The referenced printer must have been connected using **OH_Print_ConnectPrinter**. |

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_NO_PERMISSION](capi-ohprint-h.md#print_errorcode): The **ohos.permission.PRINT** permission is required. <br>[PRINT_ERROR_RPC_FAILURE](capi-ohprint-h.md#print_errorcode): The print service fails to be connected. <br>[PRINT_ERROR_INVALID_PRINTER](capi-ohprint-h.md#print_errorcode): Printer does not exist in the list of connected printers. <br>[PRINT_ERROR_SERVER_FAILURE](capi-ohprint-h.md#print_errorcode): Failed to create a print job in the print service. <br>[PRINT_ERROR_INVALID_PRINT_JOB](capi-ohprint-h.md#print_errorcode): Failed to find the specified task in the task queue. |

### OH_Print_RegisterPrinterChangeListener()

```c
Print_ErrorCode OH_Print_RegisterPrinterChangeListener(Print_PrinterChangeCallback callback)
```

**Description**

Registers a listener for printer changes. When you no longer need to listen for printer change events, call **OH_Print_UnregisterPrinterChangeListener()** to unregister the listener. If the listener is not unregistered, it may cause unnecessary calls and resource usage.

<!--Device-Print_ErrorCode OH_Print_RegisterPrinterChangeListener(Print_PrinterChangeCallback callback)--><!--Device-Print_ErrorCode OH_Print_RegisterPrinterChangeListener(Print_PrinterChangeCallback callback)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: {@code ohos.permission.PRINT}

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Print_PrinterChangeCallback](capi-ohprint-h.md#print_printerchangecallback) callback | Callback for printer changes, which is used to receive notifications of printer addition, deletion, status change, and information change during the running of the printing service. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_NO_PERMISSION](capi-ohprint-h.md#print_errorcode): The **ohos.permission.PRINT** permission is required. <br>[PRINT_ERROR_RPC_FAILURE](capi-ohprint-h.md#print_errorcode): The print service fails to be connected. |

### OH_Print_UnregisterPrinterChangeListener()

```c
void OH_Print_UnregisterPrinterChangeListener()
```

**Description**

Unregisters this listener for printer changes.

<!--Device-void OH_Print_UnregisterPrinterChangeListener()--><!--Device-void OH_Print_UnregisterPrinterChangeListener()-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: {@code ohos.permission.PRINT}

**Since**: 12

### OH_Print_QueryPrinterList()

```c
Print_ErrorCode OH_Print_QueryPrinterList(Print_StringList *printerIdList)
```

**Description**

Queries the list of added printers. After using this API, call **OH_Print_ReleasePrinterList()** to release the memory occupied by the query result. Otherwise, memory leak may occur.

<!--Device-Print_ErrorCode OH_Print_QueryPrinterList(Print_StringList *printerIdList)--><!--Device-Print_ErrorCode OH_Print_QueryPrinterList(Print_StringList *printerIdList)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: {@code ohos.permission.PRINT}

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Print_StringList](capi-print-print-stringlist.md) \*printerIdList | Pointer to the [Print_StringList](capi-print-print-stringlist.md) instance that stores the queried printer ID list. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_NO_PERMISSION](capi-ohprint-h.md#print_errorcode): The **ohos.permission.PRINT** permission is required. <br>[PRINT_ERROR_INVALID_PARAMETER](capi-ohprint-h.md#print_errorcode): **printerIdList** is null. <br>[PRINT_ERROR_INVALID_PRINTER](capi-ohprint-h.md#print_errorcode): Failed to query any connected printers. <br>[PRINT_ERROR_GENERIC_FAILURE](capi-ohprint-h.md#print_errorcode): Failed to copy printer ID list. |

### OH_Print_ReleasePrinterList()

```c
void OH_Print_ReleasePrinterList(Print_StringList *printerIdList)
```

**Description**

Releases the memory used to store the printer list. The input pointer must come from the query result of **OH_Print_QueryPrinterList()**.

<!--Device-void OH_Print_ReleasePrinterList(Print_StringList *printerIdList)--><!--Device-void OH_Print_ReleasePrinterList(Print_StringList *printerIdList)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Print_StringList](capi-print-print-stringlist.md) \*printerIdList | Pointer to the queried printer ID list. |

### OH_Print_QueryPrinterInfo()

```c
Print_ErrorCode OH_Print_QueryPrinterInfo(const char *printerId, Print_PrinterInfo **printerInfo)
```

**Description**

Queries printer information by printer ID. After using this API, call **OH_Print_ReleasePrinterInfo()** to release the memory occupied by the query result. Otherwise, memory leak may occur.

<!--Device-Print_ErrorCode OH_Print_QueryPrinterInfo(const char *printerId, Print_PrinterInfo **printerInfo)--><!--Device-Print_ErrorCode OH_Print_QueryPrinterInfo(const char *printerId, Print_PrinterInfo **printerInfo)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: {@code ohos.permission.PRINT}

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*printerId | ID of the printer to query. The printer must be in the list of connected printers. The value cannot be null. |
| [Print_PrinterInfo](capi-print-print-printerinfo.md) \*\*printerInfo | Double pointer to the [Print_PrinterInfo](capi-print-print-printerinfo.md). The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_NO_PERMISSION](capi-ohprint-h.md#print_errorcode): The **ohos.permission.PRINT** permission is required. <br>[PRINT_ERROR_RPC_FAILURE](capi-ohprint-h.md#print_errorcode): The print service fails to be connected. <br>[PRINT_ERROR_INVALID_PARAMETER](capi-ohprint-h.md#print_errorcode): **printerId** or **printerInfo** is null. <br>[PRINT_ERROR_INVALID_PRINTER](capi-ohprint-h.md#print_errorcode): Failed to find the specified printer in the list of connected printers. |

### OH_Print_ReleasePrinterInfo()

```c
void OH_Print_ReleasePrinterInfo(Print_PrinterInfo *printerInfo)
```

**Description**

Releases the memory allocated for querying the printer information. The input pointer must come from the query result of **OH_Print_QueryPrinterInfo()**.

<!--Device-void OH_Print_ReleasePrinterInfo(Print_PrinterInfo *printerInfo)--><!--Device-void OH_Print_ReleasePrinterInfo(Print_PrinterInfo *printerInfo)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Print_PrinterInfo](capi-print-print-printerinfo.md) \*printerInfo | Pointer to the queried printer information. |

### OH_Print_LaunchPrinterManager()

```c
Print_ErrorCode OH_Print_LaunchPrinterManager()
```

**Description**

Starts the printer management window of the system.

<!--Device-Print_ErrorCode OH_Print_LaunchPrinterManager()--><!--Device-Print_ErrorCode OH_Print_LaunchPrinterManager()-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_GENERIC_FAILURE](capi-ohprint-h.md#print_errorcode): Failed to start the printer management window. |

### OH_Print_QueryPrinterProperties()

```c
Print_ErrorCode OH_Print_QueryPrinterProperties(const char *printerId, const Print_StringList *propertyKeyList, Print_PropertyList *propertyList)
```

**Description**

Queries the printer properties based on the list of property keys. After using this API, call **OH_Print_ReleasePrinterProperties()** to release the memory occupied by the query result. Otherwise, memory leak may occur.

<!--Device-Print_ErrorCode OH_Print_QueryPrinterProperties(const char *printerId, const Print_StringList *propertyKeyList, Print_PropertyList *propertyList)--><!--Device-Print_ErrorCode OH_Print_QueryPrinterProperties(const char *printerId, const Print_StringList *propertyKeyList, Print_PropertyList *propertyList)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: {@code ohos.permission.PRINT}

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*printerId | ID of the printer to query. The printer must be connected. The value cannot be null. |
| [const Print_StringList](capi-print-print-stringlist.md) \*propertyKeyList | List of property keys to query. The value cannot be null, and the internal string array cannot be null. |
| [Print_PropertyList](capi-print-print-propertylist.md) \*propertyList | Pointer to the queried printer properties. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_NO_PERMISSION](capi-ohprint-h.md#print_errorcode): The **ohos.permission.PRINT** permission is required. <br>[PRINT_ERROR_INVALID_PARAMETER](capi-ohprint-h.md#print_errorcode): One of the parameters is null or the key list is empty. <br>[PRINT_ERROR_INVALID_PRINTER](capi-ohprint-h.md#print_errorcode): Failed to find properties of the specified printer. <br>[PRINT_ERROR_GENERIC_FAILURE](capi-ohprint-h.md#print_errorcode): Failed to copy printer properties. |

### OH_Print_ReleasePrinterProperties()

```c
void OH_Print_ReleasePrinterProperties(Print_PropertyList *propertyList)
```

**Description**

Releases the memory used to store the property list. The input pointer must come from the query result of **OH_Print_QueryPrinterProperties()**.

<!--Device-void OH_Print_ReleasePrinterProperties(Print_PropertyList *propertyList)--><!--Device-void OH_Print_ReleasePrinterProperties(Print_PropertyList *propertyList)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

**Parameters**:

| Parameter | Description |
| -- | -- |
| [Print_PropertyList](capi-print-print-propertylist.md) \*propertyList | Pointer to the queried printer properties. |

### OH_Print_UpdatePrinterProperties()

```c
Print_ErrorCode OH_Print_UpdatePrinterProperties(const char *printerId, const Print_PropertyList *propertyList)
```

**Description**

Updates the printer properties based on the KV pairs.

<!--Device-Print_ErrorCode OH_Print_UpdatePrinterProperties(const char *printerId, const Print_PropertyList *propertyList)--><!--Device-Print_ErrorCode OH_Print_UpdatePrinterProperties(const char *printerId, const Print_PropertyList *propertyList)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: {@code ohos.permission.PRINT}

**Since**: 12

**Deprecated**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*printerId | ID of the printer to set. The printer must be in the list of connected printers. The value cannot be null. |
| [const Print_PropertyList](capi-print-print-propertylist.md) \*propertyList | List of printer properties to set. The value cannot be null, and the internal property array cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_NO_PERMISSION](capi-ohprint-h.md#print_errorcode): The **ohos.permission.PRINT** permission is required. <br>[PRINT_ERROR_RPC_FAILURE](capi-ohprint-h.md#print_errorcode): The print service fails to be connected. |

### OH_Print_RestorePrinterProperties()

```c
Print_ErrorCode OH_Print_RestorePrinterProperties(const char *printerId, const Print_StringList *propertyKeyList)
```

**Description**

Restores printer properties to the default settings based on the property key list.

<!--Device-Print_ErrorCode OH_Print_RestorePrinterProperties(const char *printerId, const Print_StringList *propertyKeyList)--><!--Device-Print_ErrorCode OH_Print_RestorePrinterProperties(const char *printerId, const Print_StringList *propertyKeyList)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: {@code ohos.permission.PRINT}

**Since**: 12

**Deprecated**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*printerId | ID of the printer to be restored. The printer must be in the list of connected printers. The value cannot be null. |
| [const Print_StringList](capi-print-print-stringlist.md) \*propertyKeyList | List of property keys to be restored. The value cannot be null, and the internal string array cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_NO_PERMISSION](capi-ohprint-h.md#print_errorcode): The **ohos.permission.PRINT** permission is required. <br>[PRINT_ERROR_RPC_FAILURE](capi-ohprint-h.md#print_errorcode): The print service fails to be connected. |

### OH_Print_StartPrintByNative()

```c
Print_ErrorCode OH_Print_StartPrintByNative(const char *printJobName, Print_PrintDocCallback printDocCallback, void *context)
```

**Description**

Starts the system printing app. This API enables users to select a printer and set printing parameters (such as the number of copies, double-sided printing, and color) using the system printing app before printing.

<!--Device-Print_ErrorCode OH_Print_StartPrintByNative(const char *printJobName, Print_PrintDocCallback printDocCallback, void *context)--><!--Device-Print_ErrorCode OH_Print_StartPrintByNative(const char *printJobName, Print_PrintDocCallback printDocCallback, void *context)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: {@code ohos.permission.PRINT}

**Since**: 13

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*printJobName | Pointer to the name of the print job. |
| [Print_PrintDocCallback](capi-print-print-printdoccallback.md) printDocCallback | Callback used to return the file state. |
| void \*context | Pointer to the context of the app that calls the API. If this parameter is set to null, no additional data needs to be passed. |

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_NO_PERMISSION](capi-ohprint-h.md#print_errorcode): The **ohos.permission.PRINT** permission is required. <br>[PRINT_ERROR_RPC_FAILURE](capi-ohprint-h.md#print_errorcode): The print service fails to be connected. |

### OH_Print_OnJobStateChanged()

```c
typedef void(*OH_Print_OnJobStateChanged)(const char *jobId, OH_Print_JobState state)
```

**Description**

Defines a callback to be invoked when the print job state changes. Compared with **Print_OnJobStateChanged**<br>(which uses uint32_t to indicate the state and is available since API version 13), this callback uses the **OH_Print_JobState** enumeration to indicate the job state, which is clearer in semantics and more secure in type.

<!--Device-typedef void(*OH_Print_OnJobStateChanged)(const char *jobId, OH_Print_JobState state)--><!--Device-typedef void(*OH_Print_OnJobStateChanged)(const char *jobId, OH_Print_JobState state)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| const char \*jobId | Pointer to the print job ID. |
| [OH_Print_JobState](capi-ohprint-h.md#oh_print_jobstate) state | Print job state. |

### OH_Print_StartPrintWithJobStateCallback()

```c
Print_ErrorCode OH_Print_StartPrintWithJobStateCallback(const Print_PrintJob *printJob, OH_Print_OnJobStateChanged jobStateChangedCb)
```

**Description**

Starts a print job with the callback to be invoked when the print job state changes. This API can be used to listen for the print job execution status, such as success, failure, and cancellation. Before calling this API, ensure that the printer to be used is in the list of connected printers. If you do not need to listen for task status changes, call **OH_Print_StartPrintJob**.

<!--Device-Print_ErrorCode OH_Print_StartPrintWithJobStateCallback(const Print_PrintJob *printJob, OH_Print_OnJobStateChanged jobStateChangedCb)--><!--Device-Print_ErrorCode OH_Print_StartPrintWithJobStateCallback(const Print_PrintJob *printJob, OH_Print_OnJobStateChanged jobStateChangedCb)-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Required permission**: ohos.permission.PRINT

**Since**: 24

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const Print_PrintJob](capi-print-print-printjob.md) \*printJob | Pointer to the [Print_PrintJob](capi-print-print-printjob.md) instance. The value cannot be null. The referenced printer must have been connected using **OH_Print_ConnectPrinter**. |
| [OH_Print_OnJobStateChanged](capi-ohprint-h.md#oh_print_onjobstatechanged) jobStateChangedCb | Callback for the print task status, which is used to listen for status changes of the print task specified by **printJob**. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| [Print_ErrorCode](capi-ohprint-h.md#print_errorcode) | [PRINT_ERROR_NONE](capi-ohprint-h.md#print_errorcode): The operation is successful. <br>[PRINT_ERROR_NO_PERMISSION](capi-ohprint-h.md#print_errorcode): The ohos.permission.PRINT permission is required. <br>[PRINT_ERROR_INVALID_PARAMETER](capi-ohprint-h.md#print_errorcode): **jobStateChangedCb** is null. <br>[PRINT_ERROR_GENERIC_FAILURE](capi-ohprint-h.md#print_errorcode): The callback function cannot be copied. <br>[PRINT_ERROR_RPC_FAILURE](capi-ohprint-h.md#print_errorcode): The print service fails to be connected. <br>[PRINT_ERROR_SERVER_FAILURE](capi-ohprint-h.md#print_errorcode): The print job struct fails to be created in the print service. <br>[PRINT_ERROR_INVALID_PRINTER](capi-ohprint-h.md#print_errorcode): Failed to find properties of the specified printer. <br>[PRINT_ERROR_INVALID_PRINT_JOB](capi-ohprint-h.md#print_errorcode): **printJob** is null or internal parameters are invalid. |


