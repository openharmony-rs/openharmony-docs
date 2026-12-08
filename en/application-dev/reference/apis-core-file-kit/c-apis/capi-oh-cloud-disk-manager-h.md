# oh_cloud_disk_manager.h

## Overview

This file defines the APIs for the cloud disk management module.

**Library**: libohclouddiskmanager.so

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

**Related module**: [CloudDisk](capi-core-file-kit-clouddisk.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_CloudDisk_OperationTypeArray](capi-clouddisk-oh-clouddisk-operationtypearray.md) | OH_CloudDisk_OperationTypeArray | Array that stores the enumeration of file change types. |
| [CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) | CloudDisk_PathInfo | A struct that encapsulates the file path information. |
| [CloudDisk_FileSyncState](capi-clouddisk-clouddisk-filesyncstate.md) | CloudDisk_FileSyncState | A struct that encapsulates the file sync state. |
| [CloudDisk_ChangeData](capi-clouddisk-clouddisk-changedata.md) | CloudDisk_ChangeData | A struct that encapsulates the event data generated when a single file under the sync root path is changed. It includes the file's unique ID, the parent directory's unique ID, relative path, change type, file size, and timestamp. |
| [CloudDisk_ChangesResult](capi-clouddisk-clouddisk-changesresult.md) | CloudDisk_ChangesResult | A struct that encapsulates the file change result under the sync root path. It includes the next change sequence number, end flag, and an array of change data items. |
| [CloudDisk_FailedList](capi-clouddisk-clouddisk-failedlist.md) | CloudDisk_FailedList | A struct that encapsulates the list of files that failed to synchronize. It includes the file path information and the specific failure cause. |
| [CloudDisk_ResultList](capi-clouddisk-clouddisk-resultlist.md) | CloudDisk_ResultList | A struct that encapsulates the file sync result. It includes the absolute path of the file, sync result, and sync state or failure cause. |
| [CloudDisk_DisplayNameInfo](capi-clouddisk-clouddisk-displaynameinfo.md) | CloudDisk_DisplayNameInfo | A struct that encapsulates the display name of the sync root path. |
| [CloudDisk_SyncFolder](capi-clouddisk-clouddisk-syncfolder.md) | CloudDisk_SyncFolder | A struct that encapsulates the sync root property information. |
| [OH_CloudDisk_SyncFolderEx](capi-clouddisk-oh-clouddisk-syncfolderex.md) | OH_CloudDisk_SyncFolderEx | Defines the sync folder of cloud disk with placeholder support.<br> The version field must be set to a valid version macro (e.g. [OH_CLOUD_DISK_SYNC_FOLDER_EX_VERSION_1](capi-oh-cloud-disk-manager-h.md#macros)) before passing this structure to any API. The runtime uses version to determine which fields are valid; fields introduced in a later version are ignored when a lower version is specified. |
| [OH_CloudDisk_PlaceholderInfo](capi-clouddisk-oh-clouddisk-placeholderinfo.md) | OH_CloudDisk_PlaceholderInfo | Metadata information for the placeholder file. |
| [OH_CloudDisk_PlaceholderCustomInfo](capi-clouddisk-oh-clouddisk-placeholdercustominfo.md) | OH_CloudDisk_PlaceholderCustomInfo | Opaque custom information associated with a placeholder. |
| [OH_CloudDisk_DataBuf](capi-clouddisk-oh-clouddisk-databuf.md) | OH_CloudDisk_DataBuf | A struct that encapsulates the cloud disk data buffer. |
| [OH_CloudDisk_CallbackReqHead](capi-clouddisk-oh-clouddisk-callbackreqhead.md) | OH_CloudDisk_CallbackReqHead | A struct that encapsulates the cloud disk callback request header. |
| [OH_CloudDisk_DehydrateInfo](capi-clouddisk-oh-clouddisk-dehydrateinfo.md) | OH_CloudDisk_DehydrateInfo | A struct that encapsulates the dehydrate authorization information. |
| [OH_CloudDisk_FetchDataRequest](capi-clouddisk-oh-clouddisk-fetchdatarequest.md) | OH_CloudDisk_FetchDataRequest | A struct that encapsulates the fetch data request information. |
| [OH_CloudDisk_CallbackContext](capi-clouddisk-oh-clouddisk-callbackcontext.md) | OH_CloudDisk_CallbackContext | A union that encapsulates callback request context information. |
| [OH_CloudDisk_FetchData](capi-clouddisk-oh-clouddisk-fetchdata.md) | OH_CloudDisk_FetchData | A struct that encapsulates fetched cloud file data. |
| [OH_CloudDisk_CallbackResponse](capi-clouddisk-oh-clouddisk-callbackresponse.md) | OH_CloudDisk_CallbackResponse | A union that encapsulates callback response information. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [CloudDisk_SyncState](#clouddisk_syncstate) | CloudDisk_SyncState | Enumerates the file sync states. |
| [CloudDisk_OperationType](#clouddisk_operationtype) | CloudDisk_OperationType | Enumerates the file change types. |
| [CloudDisk_ErrorReason](#clouddisk_errorreason) | CloudDisk_ErrorReason | Enumerates the file sync failure causes. |
| [CloudDisk_SyncFolderState](#clouddisk_syncfolderstate) | CloudDisk_SyncFolderState | Enumerates the sync root path states. |
| [OH_CloudDisk_PlaceholderState](#oh_clouddisk_placeholderstate) | OH_CloudDisk_PlaceholderState | Enumerates the placeholder states. |
| [OH_CloudDisk_CallbackType](#oh_clouddisk_callbacktype) | OH_CloudDisk_CallbackType | Enumerates the cloud disk callback types. |
| [OH_CloudDisk_HydratePriority](#oh_clouddisk_hydratepriority) | OH_CloudDisk_HydratePriority | Enumerates the hydrate priorities. |

### Macros

| Name | Description |
| -- | -- |
| OH_CLOUD_DISK_SYNC_FOLDER_EX_VERSION_1 1 | Indicates the version 1 of OH_CloudDisk_SyncFolderEx.<br> When the structure is extended, a new version macro will be defined. The runtime uses the version field to determine which fields are valid.<br>**Since**: 26.0.1 |

### Functions

| Name | Description |
| -- | -- |
| [CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, void (\*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))](#oh_clouddisk_registersyncfolderchanges) | Registers a callback to obtain file changes in the sync root path. |
| [CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath)](#oh_clouddisk_unregistersyncfolderchanges) | Unregisters the callback for file changes in the sync root path. |
| [CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, uint64_t startUsn, size_t count, CloudDisk_ChangesResult \*\*changesResult)](#oh_clouddisk_getsyncfolderchanges) | Obtains the change history in the sync root path. |
| [CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, const OH_CloudDisk_OperationTypeArray \*operationTypes, void (\*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))](#oh_clouddisk_registersyncfolderchangeswithevents) | Registers a callback function for listening for synchronization folder changes and filters events by the specified operation type. |
| [CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, int64_t startUsn, int64_t count, const OH_CloudDisk_OperationTypeArray \*operationTypes, CloudDisk_ChangesResult \*\*changesResult)](#oh_clouddisk_getsyncfolderchangeswithevents) | This interface is used to obtain the change data filtered by operation type in a specified folder. |
| [CloudDisk_ErrorCode OH_CloudDisk_SetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_FileSyncState fileSyncStates[], size_t bufferLength, CloudDisk_FailedList \*\*failedLists, size_t \*failedCount)](#oh_clouddisk_setfilesyncstates) | Sets the file sync state in the sync root path. |
| [CloudDisk_ErrorCode OH_CloudDisk_GetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo paths[], size_t bufferLength, CloudDisk_ResultList \*\*resultLists, size_t \*resultCount)](#oh_clouddisk_getfilesyncstates) | Obtains the file sync state in the sync root path. |
| [CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolder(const CloudDisk_SyncFolder \*syncFolder)](#oh_clouddisk_registersyncfolder) | Registers a sync root. |
| [CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)](#oh_clouddisk_unregistersyncfolder) | Unregisters the sync root. |
| [CloudDisk_ErrorCode OH_CloudDisk_ActiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)](#oh_clouddisk_activesyncfolder) | Activates the sync root. |
| [CloudDisk_ErrorCode OH_CloudDisk_DeactiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)](#oh_clouddisk_deactivesyncfolder) | Deactivates the sync root. |
| [CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolders(CloudDisk_SyncFolder \*\*syncFolders, size_t \*count)](#oh_clouddisk_getsyncfolders) | Obtains all sync roots. |
| [CloudDisk_ErrorCode OH_CloudDisk_UpdateCustomAlias(const CloudDisk_SyncFolderPath syncFolderPath, const char \*customAlias, size_t customAliasLength)](#oh_clouddisk_updatecustomalias) | Updates the sync root alias. |
| [CloudDisk_ErrorCode OH_CloudDisk_CreatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo \*customInfo)](#oh_clouddisk_createplaceholder) | Creates a placeholder file in the registered sync root path. When the placeholder file is created, the system sets the local file size to the value of **logicalSize** in **placeholderInfo**. The system does not guarantee the consistency between the size of the local placeholder file and that of the cloud file. The app needs to ensure the consistency between the metadata of the local placeholder file and that of the cloud file using **OH_CloudDisk_UpdatePlaceholder()**. |
| [CloudDisk_ErrorCode OH_CloudDisk_IsPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, bool \*isPlaceholder)](#oh_clouddisk_isplaceholderfile) | Checks whether a file in a sync folder is a placeholder file. |
| [CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderState(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, OH_CloudDisk_PlaceholderState \*state)](#oh_clouddisk_getplaceholderstate) | Gets the placeholder state of a file in a registered sync folder. |
| [CloudDisk_ErrorCode OH_CloudDisk_ConvertPlaceholderToFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)](#oh_clouddisk_convertplaceholdertofile) | Converts a placeholder file to a 0-byte normal file. |
| [CloudDisk_ErrorCode OH_CloudDisk_MarkFileAsPlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)](#oh_clouddisk_markfileasplaceholder) | Marks a normal file as a fully hydrated placeholder without changing its data or metadata. |
| [CloudDisk_ErrorCode OH_CloudDisk_UnmarkPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)](#oh_clouddisk_unmarkplaceholderfile) | Converts a fully hydrated placeholder to a normal file without changing its data or metadata. |
| [CloudDisk_ErrorCode OH_CloudDisk_UpdatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo \*customInfo)](#oh_clouddisk_updateplaceholder) | Updates file metadata (supports placeholder and normal files). |
| [CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderCustomInfo(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, uint8_t \*dataBuf, size_t \*inOutDataLength)](#oh_clouddisk_getplaceholdercustominfo) | Gets opaque custom information associated with a placeholder. |
| [CloudDisk_ErrorCode OH_CloudDisk_RegisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath, void (\*callback)(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext))](#oh_clouddisk_registercallbacktable) | Registers a callback table for hydration and dehydrate requests. |
| [CloudDisk_ErrorCode OH_CloudDisk_UnregisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath)](#oh_clouddisk_unregistercallbacktable) | Unregisters the callback table for hydration and dehydrate requests. |
| [CloudDisk_ErrorCode OH_CloudDisk_Execute(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext, OH_CloudDisk_CallbackResponse rsp)](#oh_clouddisk_execute) | Responds to a callback request and writes the obtained data block to the active placeholder hydration task. The size of a single data block cannot exceed 128 KiB. Before returning a result, the function copies all input fields and data. The total amount of data to be hydrated is subject to the **fetchData.totalSize** returned for the first time. The size must be the same for subsequent calls. |
| [CloudDisk_ErrorCode OH_CloudDisk_HydratePlaceholder(const CloudDisk_SyncFolderPath \*syncFolderPath, const CloudDisk_PathInfo \*filePath, OH_CloudDisk_CallbackType type, OH_CloudDisk_HydratePriority priority)](#oh_clouddisk_hydrateplaceholder) | Actively hydrates a placeholder file or cancels hydration. |
| [CloudDisk_ErrorCode OH_CloudDisk_DehydrateFile(const CloudDisk_SyncFolderPath \*syncFolderPath, const CloudDisk_PathInfo \*filePath)](#oh_clouddisk_dehydratefile) | Dehydrates a fully hydrated placeholder file. |
| [CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderEx(const OH_CloudDisk_SyncFolderEx \*syncFolder)](#oh_clouddisk_registersyncfolderex) | Registers a sync folder with placeholder support info. |
| [CloudDisk_ErrorCode OH_CloudDisk_GetSyncFoldersEx(OH_CloudDisk_SyncFolderEx \*\*syncFolders, size_t \*count)](#oh_clouddisk_getsyncfoldersex) | Gets the sync folders with placeholder support info. |

### Variables

| Name | Description |
| -- | -- |
| CloudDisk_PathInfo CloudDisk_FileIdInfo | a struct that encapsulates the file ID.<br>**Since**: 21<br>**System capability**: SystemCapability.FileManagement.CloudDiskManager<br><!--Device-CloudDisk_PathInfo CloudDisk_FileIdInfo--><!--Device-CloudDisk_PathInfo CloudDisk_FileIdInfo-End--> |
| CloudDisk_PathInfo CloudDisk_SyncFolderPath | a struct that encapsulates the sync root path.<br>**Since**: 21<br>**System capability**: SystemCapability.FileManagement.CloudDiskManager<br><!--Device-CloudDisk_PathInfo CloudDisk_SyncFolderPath--><!--Device-CloudDisk_PathInfo CloudDisk_SyncFolderPath-End--> |

## Enum type description

### CloudDisk_SyncState

```c
enum CloudDisk_SyncState
```

**Description**

Enumerates the file sync states.

<!--Device-enum CloudDisk_SyncState--><!--Device-enum CloudDisk_SyncState-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

| Enum item | Description |
| -- | -- |
| IDLE = 0 | The file is idle, and no sync operation is performed.<br>**Since**: 21<br><!--Device-IDLE = 0--><!--Device-IDLE = 0-End--> |
| SYNCING = 1 | The file is being synced.<br>**Since**: 21<br><!--Device-SYNCING = 1--><!--Device-SYNCING = 1-End--> |
| SYNC_SUCCEEDED = 2 | The file is synced successfully.<br>**Since**: 21<br><!--Device-SYNC_SUCCEEDED = 2--><!--Device-SYNC_SUCCEEDED = 2-End--> |
| SYNC_FAILED = 3 | The file fails to be synced.<br>**Since**: 21<br><!--Device-SYNC_FAILED = 3--><!--Device-SYNC_FAILED = 3-End--> |
| SYNC_CANCELED = 4 | The file sync is canceled.<br>**Since**: 21<br><!--Device-SYNC_CANCELED = 4--><!--Device-SYNC_CANCELED = 4-End--> |
| SYNC_CONFLICTED = 5 | The file sync conflicts.<br>**Since**: 21<br><!--Device-SYNC_CONFLICTED = 5--><!--Device-SYNC_CONFLICTED = 5-End--> |

### CloudDisk_OperationType

```c
enum CloudDisk_OperationType
```

**Description**

Enumerates the file change types.

<!--Device-enum CloudDisk_OperationType--><!--Device-enum CloudDisk_OperationType-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

| Enum item | Description |
| -- | -- |
| CREATE = 0 | Create a file or directory.<br>**Since**: 21<br><!--Device-CREATE = 0--><!--Device-CREATE = 0-End--> |
| DELETE = 1 | Delete a file or directory.<br>**Since**: 21<br><!--Device-DELETE = 1--><!--Device-DELETE = 1-End--> |
| MOVE_FROM = 2 | Move this file or directory.<br>**Since**: 21<br><!--Device-MOVE_FROM = 2--><!--Device-MOVE_FROM = 2-End--> |
| MOVE_TO = 3 | Move to this file or directory.<br>**Since**: 21<br><!--Device-MOVE_TO = 3--><!--Device-MOVE_TO = 3-End--> |
| CLOSE_WRITE = 4 | Close the file after the write operation.<br>**Since**: 21<br><!--Device-CLOSE_WRITE = 4--><!--Device-CLOSE_WRITE = 4-End--> |
| SYNC_FOLDER_INVALID = 5 | Invalid sync root path.<br>**Since**: 21<br><!--Device-SYNC_FOLDER_INVALID = 5--><!--Device-SYNC_FOLDER_INVALID = 5-End--> |
| OH_CLOUD_DISK_CLOSE_MODIFY = 6 | Close a file after modifying content.<br>**Since**: 26.0.1<br><!--Device-OH_CLOUD_DISK_CLOSE_MODIFY = 6--><!--Device-OH_CLOUD_DISK_CLOSE_MODIFY = 6-End--> |
| OH_CLOUD_DISK_FILE_OPEN = 7 | Open the file.<br>**Since**: 26.1.0<br><!--Device-OH_CLOUD_DISK_FILE_OPEN = 7--><!--Device-OH_CLOUD_DISK_FILE_OPEN = 7-End--> |

### CloudDisk_ErrorReason

```c
enum CloudDisk_ErrorReason
```

**Description**

Enumerates the file sync failure causes.

<!--Device-enum CloudDisk_ErrorReason--><!--Device-enum CloudDisk_ErrorReason-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

| Enum item | Description |
| -- | -- |
| INVALID_ARGUMENT = 0 | The input parameter is invalid.<br>**Since**: 21<br><!--Device-INVALID_ARGUMENT = 0--><!--Device-INVALID_ARGUMENT = 0-End--> |
| NO_SUCH_FILE = 1 | The file or directory does not exist.<br>**Since**: 21<br><!--Device-NO_SUCH_FILE = 1--><!--Device-NO_SUCH_FILE = 1-End--> |
| NO_SPACE_LEFT = 2 | The remaining space on the device is insufficient.<br>**Since**: 21<br><!--Device-NO_SPACE_LEFT = 2--><!--Device-NO_SPACE_LEFT = 2-End--> |
| OUT_OF_RANGE = 3 | The file is not in the sync root path.<br>**Since**: 21<br><!--Device-OUT_OF_RANGE = 3--><!--Device-OUT_OF_RANGE = 3-End--> |
| NO_SYNC_STATE = 4 | The sync state is not set.<br>**Since**: 21<br><!--Device-NO_SYNC_STATE = 4--><!--Device-NO_SYNC_STATE = 4-End--> |

### CloudDisk_SyncFolderState

```c
enum CloudDisk_SyncFolderState
```

**Description**

Enumerates the sync root path states.

<!--Device-enum CloudDisk_SyncFolderState--><!--Device-enum CloudDisk_SyncFolderState-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

| Enum item | Description |
| -- | -- |
| INACTIVE = 0 | The sync root path is inactive.<br>**Since**: 21<br><!--Device-INACTIVE = 0--><!--Device-INACTIVE = 0-End--> |
| ACTIVE = 1 | The sync root path is active.<br>**Since**: 21<br><!--Device-ACTIVE = 1--><!--Device-ACTIVE = 1-End--> |

### OH_CloudDisk_PlaceholderState

```c
enum OH_CloudDisk_PlaceholderState
```

**Description**

Enumerates the placeholder states.

<!--Device-enum OH_CloudDisk_PlaceholderState--><!--Device-enum OH_CloudDisk_PlaceholderState-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

| Enum item | Description |
| -- | -- |
| OH_CLOUD_DISK_PLACEHOLDER_STATE_NONE = 0 | The file is not a placeholder.<br>**Since**: 26.0.1<br><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_NONE = 0--><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_NONE = 0-End--> |
| OH_CLOUD_DISK_PLACEHOLDER_STATE_UNHYDRATED = 1 | The placeholder has no local data.<br>**Since**: 26.0.1<br><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_UNHYDRATED = 1--><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_UNHYDRATED = 1-End--> |
| OH_CLOUD_DISK_PLACEHOLDER_STATE_PARTIALLY_HYDRATED = 2 | The placeholder has partial local data.<br>**Since**: 26.0.1<br><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_PARTIALLY_HYDRATED = 2--><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_PARTIALLY_HYDRATED = 2-End--> |
| OH_CLOUD_DISK_PLACEHOLDER_STATE_FULLY_HYDRATED = 3 | The placeholder has complete local data.<br>**Since**: 26.0.1<br><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_FULLY_HYDRATED = 3--><!--Device-OH_CLOUD_DISK_PLACEHOLDER_STATE_FULLY_HYDRATED = 3-End--> |

### OH_CloudDisk_CallbackType

```c
enum OH_CloudDisk_CallbackType
```

**Description**

Enumerates the cloud disk callback types.

<!--Device-enum OH_CloudDisk_CallbackType--><!--Device-enum OH_CloudDisk_CallbackType-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

| Enum item | Description |
| -- | -- |
| OH_CLOUD_DISK_CALLBACK_TYPE_FETCH_DATA = 0 | Fetch cloud file data for hydration.<br>**Since**: 26.0.1<br><!--Device-OH_CLOUD_DISK_CALLBACK_TYPE_FETCH_DATA = 0--><!--Device-OH_CLOUD_DISK_CALLBACK_TYPE_FETCH_DATA = 0-End--> |
| OH_CLOUD_DISK_CALLBACK_TYPE_CANCEL_FETCH_DATA = 1 | Cancel fetching cloud file data.<br>**Since**: 26.0.1<br><!--Device-OH_CLOUD_DISK_CALLBACK_TYPE_CANCEL_FETCH_DATA = 1--><!--Device-OH_CLOUD_DISK_CALLBACK_TYPE_CANCEL_FETCH_DATA = 1-End--> |
| OH_CLOUD_DISK_CALLBACK_TYPE_DEHYDRATE = 2 | Request authorization for dehydrate.<br>**Since**: 26.0.1<br><!--Device-OH_CLOUD_DISK_CALLBACK_TYPE_DEHYDRATE = 2--><!--Device-OH_CLOUD_DISK_CALLBACK_TYPE_DEHYDRATE = 2-End--> |

### OH_CloudDisk_HydratePriority

```c
enum OH_CloudDisk_HydratePriority
```

**Description**

Enumerates the hydrate priorities.

<!--Device-enum OH_CloudDisk_HydratePriority--><!--Device-enum OH_CloudDisk_HydratePriority-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

| Enum item | Description |
| -- | -- |
| OH_CLOUD_DISK_HYDRATE_PRIORITY_LOW = 0 | Low priority.<br>**Since**: 26.0.1<br><!--Device-OH_CLOUD_DISK_HYDRATE_PRIORITY_LOW = 0--><!--Device-OH_CLOUD_DISK_HYDRATE_PRIORITY_LOW = 0-End--> |
| OH_CLOUD_DISK_HYDRATE_PRIORITY_NORMAL = 1 | Normal priority.<br>**Since**: 26.0.1<br><!--Device-OH_CLOUD_DISK_HYDRATE_PRIORITY_NORMAL = 1--><!--Device-OH_CLOUD_DISK_HYDRATE_PRIORITY_NORMAL = 1-End--> |
| OH_CLOUD_DISK_HYDRATE_PRIORITY_HIGH = 2 | High priority.<br>**Since**: 26.0.1<br><!--Device-OH_CLOUD_DISK_HYDRATE_PRIORITY_HIGH = 2--><!--Device-OH_CLOUD_DISK_HYDRATE_PRIORITY_HIGH = 2-End--> |


## Function description

### OH_CloudDisk_RegisterSyncFolderChanges()

```c
CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, void (*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))
```

**Description**

Registers a callback to obtain file changes in the sync root path.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, void (*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, void (*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | Sync root path. For details, see [CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md). |
| void (\*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength) | Registered callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_UnregisterSyncFolderChanges()

```c
CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath)
```

**Description**

Unregisters the callback for file changes in the sync root path.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | Sync root path. For details, see [CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_GetSyncFolderChanges()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, uint64_t startUsn, size_t count, CloudDisk_ChangesResult **changesResult)
```

**Description**

Obtains the change history in the sync root path.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, uint64_t startUsn, size_t count, CloudDisk_ChangesResult **changesResult)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChanges(const CloudDisk_SyncFolderPath syncFolderPath, uint64_t startUsn, size_t count, CloudDisk_ChangesResult **changesResult)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | Sync root path. For details, see [CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md). |
| uint64_t startUsn | Start change sequence number. The value range is [0, 2^64 – 1]. |
| size_t count | Number of file changes. The value range is [1, 100]. |
| [CloudDisk_ChangesResult](capi-clouddisk-clouddisk-changesresult.md) \*\*changesResult | File change result. For details, see [CloudDisk_ChangesResult](capi-clouddisk-clouddisk-changesresult.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_RegisterSyncFolderChangesWithEvents()

```c
CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, const OH_CloudDisk_OperationTypeArray *operationTypes, void (*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))
```

**Description**

Registers a callback function for listening for synchronization folder changes and filters events by the specified operation type.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, const OH_CloudDisk_OperationTypeArray *operationTypes, void (*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, const OH_CloudDisk_OperationTypeArray *operationTypes, void (*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength))-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] indicates the synchronization root path. For details, see [CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md). |
| [const OH_CloudDisk_OperationTypeArray](capi-clouddisk-oh-clouddisk-operationtypearray.md) \*operationTypes | [in] indicates the array used to filter file changes. For details, see [OH_CloudDisk_OperationTypeArray](capi-clouddisk-oh-clouddisk-operationtypearray.md). |
| void (\*callback)(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_ChangeData changeDatas[], size_t bufferLength) | [in] Registered callback function. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | If the callback function is successfully registered, [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) is returned. <br>Otherwise, the error code defined in [cloud_disk_error_code.h](capi-cloud-disk-error-code-h.md) is returned. |

### OH_CloudDisk_GetSyncFolderChangesWithEvents()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, int64_t startUsn, int64_t count, const OH_CloudDisk_OperationTypeArray *operationTypes, CloudDisk_ChangesResult **changesResult)
```

**Description**

This interface is used to obtain the change data filtered by operation type in a specified folder.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, int64_t startUsn, int64_t count, const OH_CloudDisk_OperationTypeArray *operationTypes, CloudDisk_ChangesResult **changesResult)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolderChangesWithEvents(const CloudDisk_SyncFolderPath syncFolderPath, int64_t startUsn, int64_t count, const OH_CloudDisk_OperationTypeArray *operationTypes, CloudDisk_ChangesResult **changesResult)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] indicates the synchronization root path. For details, see [CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md). |
| int64_t startUsn | [in] indicates the start update sequence number. |
| int64_t count | [in] indicates the number of files. The value ranges from 1 to 100. |
| [const OH_CloudDisk_OperationTypeArray](capi-clouddisk-oh-clouddisk-operationtypearray.md) \*operationTypes | [in] indicates the array used to filter file changes. For details, see [OH_CloudDisk_OperationTypeArray](capi-clouddisk-oh-clouddisk-operationtypearray.md). |
| [CloudDisk_ChangesResult](capi-clouddisk-clouddisk-changesresult.md) \*\*changesResult | [in] indicates the file change query result. For details, see [CloudDisk_ChangesResult](capi-clouddisk-clouddisk-changesresult.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | If the function is successfully executed, [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) is returned. <br>Otherwise, the error code defined in [cloud_disk_error_code.h](capi-cloud-disk-error-code-h.md) is returned. |

### OH_CloudDisk_SetFileSyncStates()

```c
CloudDisk_ErrorCode OH_CloudDisk_SetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_FileSyncState fileSyncStates[], size_t bufferLength, CloudDisk_FailedList **failedLists, size_t *failedCount)
```

**Description**

Sets the file sync state in the sync root path.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_SetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_FileSyncState fileSyncStates[], size_t bufferLength, CloudDisk_FailedList **failedLists, size_t *failedCount)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_SetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_FileSyncState fileSyncStates[], size_t bufferLength, CloudDisk_FailedList **failedLists, size_t *failedCount)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | Sync root path. For details, see [CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md). |
| [const CloudDisk_FileSyncState](capi-clouddisk-clouddisk-filesyncstate.md) fileSyncStates[] | The array of [CloudDisk_FileSyncState](capi-clouddisk-clouddisk-filesyncstate.md) specifying the file paths and their target sync states. |
| size_t bufferLength | Length of the sync state array to be set. The value range is [1, 100]. |
| [CloudDisk_FailedList](capi-clouddisk-clouddisk-failedlist.md) \*\*failedLists | Double pointer to the [CloudDisk_FailedList](capi-clouddisk-clouddisk-failedlist.md) array that contains files whose sync states failed to be set. |
| size_t \*failedCount | Pointer to the length of the file list array whose sync states failed to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_GetFileSyncStates()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo paths[], size_t bufferLength, CloudDisk_ResultList **resultLists, size_t *resultCount)
```

**Description**

Obtains the file sync state in the sync root path.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo paths[], size_t bufferLength, CloudDisk_ResultList **resultLists, size_t *resultCount)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetFileSyncStates(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo paths[], size_t bufferLength, CloudDisk_ResultList **resultLists, size_t *resultCount)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | Sync root path. For details, see [CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md). |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) paths[] | The array of file paths to query. |
| size_t bufferLength | Length of the sync state array. The value range is [1, 100]. |
| [CloudDisk_ResultList](capi-clouddisk-clouddisk-resultlist.md) \*\*resultLists | Double pointer to the file sync result. For details, see [CloudDisk_ResultList](capi-clouddisk-clouddisk-resultlist.md). |
| size_t \*resultCount | Pointer to the number of files that fail to be synchronized. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_RegisterSyncFolder()

```c
CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolder(const CloudDisk_SyncFolder *syncFolder)
```

**Description**

Registers a sync root.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolder(const CloudDisk_SyncFolder *syncFolder)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolder(const CloudDisk_SyncFolder *syncFolder)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const CloudDisk_SyncFolder](capi-clouddisk-clouddisk-syncfolder.md) \*syncFolder | Sync root path to be registered. For details, see [CloudDisk_SyncFolder](capi-clouddisk-clouddisk-syncfolder.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_UnregisterSyncFolder()

```c
CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)
```

**Description**

Unregisters the sync root.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnregisterSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | Sync root path. For details, see [CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_ActiveSyncFolder()

```c
CloudDisk_ErrorCode OH_CloudDisk_ActiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)
```

**Description**

Activates the sync root.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_ActiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_ActiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | Sync root path. For details, see [CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_DeactiveSyncFolder()

```c
CloudDisk_ErrorCode OH_CloudDisk_DeactiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)
```

**Description**

Deactivates the sync root.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_DeactiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_DeactiveSyncFolder(const CloudDisk_SyncFolderPath syncFolderPath)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | Sync root path. For details, see [CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md). |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_GetSyncFolders()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolders(CloudDisk_SyncFolder **syncFolders, size_t *count)
```

**Description**

Obtains all sync roots.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolders(CloudDisk_SyncFolder **syncFolders, size_t *count)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFolders(CloudDisk_SyncFolder **syncFolders, size_t *count)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| [CloudDisk_SyncFolder](capi-clouddisk-clouddisk-syncfolder.md) \*\*syncFolders | Double pointer to the sync root path array [CloudDisk_SyncFolder](capi-clouddisk-clouddisk-syncfolder.md). |
| size_t \*count | Pointer to the number of sync roots registered by the current cloud disk. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_UpdateCustomAlias()

```c
CloudDisk_ErrorCode OH_CloudDisk_UpdateCustomAlias(const CloudDisk_SyncFolderPath syncFolderPath, const char *customAlias, size_t customAliasLength)
```

**Description**

Updates the sync root alias.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_UpdateCustomAlias(const CloudDisk_SyncFolderPath syncFolderPath, const char *customAlias, size_t customAliasLength)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_UpdateCustomAlias(const CloudDisk_SyncFolderPath syncFolderPath, const char *customAlias, size_t customAliasLength)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 21

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | Sync root path. For details, see [CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md). |
| const char \*customAlias | Indicates the user-defined alias. |
| size_t customAliasLength | Length of the custom alias. Value range: [0, 255]. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_CreatePlaceholder()

```c
CloudDisk_ErrorCode OH_CloudDisk_CreatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo *customInfo)
```

**Description**

Creates a placeholder file in the registered sync root path. When the placeholder file is created, the system sets the local file size to the value of **logicalSize** in **placeholderInfo**. The system does not guarantee the consistency between the size of the local placeholder file and that of the cloud file. The app needs to ensure the consistency between the metadata of the local placeholder file and that of the cloud file using **OH_CloudDisk_UpdatePlaceholder()**.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_CreatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo *customInfo)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_CreatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo *customInfo)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | Registered sync root path. |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | Relative path in the sync root. |
| [const OH_CloudDisk_PlaceholderInfo](capi-clouddisk-oh-clouddisk-placeholderinfo.md) placeholderInfo | Placeholder metadata information. |
| [const OH_CloudDisk_PlaceholderCustomInfo](capi-clouddisk-oh-clouddisk-placeholdercustominfo.md) \*customInfo | Optional opaque custom information. **NULL** indicates that the information is not provided. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | _DISK_OK is returned if the operation is successful. <br>[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) is returned otherwise. |

### OH_CloudDisk_IsPlaceholderFile()

```c
CloudDisk_ErrorCode OH_CloudDisk_IsPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, bool *isPlaceholder)
```

**Description**

Checks whether a file in a sync folder is a placeholder file.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_IsPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, bool *isPlaceholder)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_IsPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, bool *isPlaceholder)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] Indicates the registered sync folder path. |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | [in] Indicates the relative path in the sync folder. |
| bool \*isPlaceholder | [out] Output parameter. The value is valid only when the return value is [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode). Returns true if the file is a placeholder file; returns false otherwise. The value is set to false on error. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; <br>returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_GetPlaceholderState()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderState(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, OH_CloudDisk_PlaceholderState *state)
```

**Description**

Gets the placeholder state of a file in a registered sync folder.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderState(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, OH_CloudDisk_PlaceholderState *state)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderState(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, OH_CloudDisk_PlaceholderState *state)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] Indicates the registered sync folder path. |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | [in] Indicates the relative path in the sync folder. |
| [OH_CloudDisk_PlaceholderState](capi-oh-cloud-disk-manager-h.md#oh_clouddisk_placeholderstate) \*state | [out] Output parameter. The placeholder state. The value is set to [OH_CLOUD_DISK_PLACEHOLDER_STATE_NONE](capi-oh-cloud-disk-manager-h.md#oh_clouddisk_placeholderstate) on error. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; <br>returns [OH_CLOUD_DISK_INVALID_PLACEHOLDER_STATE](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the stored state is invalid; <br>returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_ConvertPlaceholderToFile()

```c
CloudDisk_ErrorCode OH_CloudDisk_ConvertPlaceholderToFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)
```

**Description**

Converts a placeholder file to a 0-byte normal file.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_ConvertPlaceholderToFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_ConvertPlaceholderToFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] Indicates the registered sync folder path. |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | [in] Indicates the relative path in the sync folder. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; <br>returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_MarkFileAsPlaceholder()

```c
CloudDisk_ErrorCode OH_CloudDisk_MarkFileAsPlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)
```

**Description**

Marks a normal file as a fully hydrated placeholder without changing its data or metadata.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_MarkFileAsPlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_MarkFileAsPlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] Indicates the registered sync folder path. |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | [in] Indicates the relative path in the sync folder. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; <br>returns [OH_CLOUD_DISK_IS_A_PLACEHOLDER](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the file is already a placeholder; <br>returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_UnmarkPlaceholderFile()

```c
CloudDisk_ErrorCode OH_CloudDisk_UnmarkPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)
```

**Description**

Converts a fully hydrated placeholder to a normal file without changing its data or metadata.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnmarkPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnmarkPlaceholderFile(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] Indicates the registered sync folder path. |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | [in] Indicates the relative path in the sync folder. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; <br>returns [OH_CLOUD_DISK_NOT_A_PLACEHOLDER](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the file is not a placeholder; <br>returns [OH_CLOUD_DISK_PLACEHOLDER_NOT_FULLY_HYDRATED](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if it is not fully hydrated; <br>returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_UpdatePlaceholder()

```c
CloudDisk_ErrorCode OH_CloudDisk_UpdatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo *customInfo)
```

**Description**

Updates file metadata (supports placeholder and normal files).

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_UpdatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo *customInfo)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_UpdatePlaceholder(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, const OH_CloudDisk_PlaceholderInfo placeholderInfo, const OH_CloudDisk_PlaceholderCustomInfo *customInfo)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] Indicates the registered sync folder path. |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | [in] Indicates the relative path in the sync folder. |
| [const OH_CloudDisk_PlaceholderInfo](capi-clouddisk-oh-clouddisk-placeholderinfo.md) placeholderInfo | [in] Indicates the placeholder metadata. |
| [const OH_CloudDisk_PlaceholderCustomInfo](capi-clouddisk-oh-clouddisk-placeholdercustominfo.md) \*customInfo | [in] Optional opaque custom information. NULL means the existing value is preserved. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; <br>returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_GetPlaceholderCustomInfo()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderCustomInfo(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, uint8_t *dataBuf, size_t *inOutDataLength)
```

**Description**

Gets opaque custom information associated with a placeholder.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderCustomInfo(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, uint8_t *dataBuf, size_t *inOutDataLength)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetPlaceholderCustomInfo(const CloudDisk_SyncFolderPath syncFolderPath, const CloudDisk_PathInfo relativePathInfo, uint8_t *dataBuf, size_t *inOutDataLength)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] Indicates the registered sync folder path. |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) relativePathInfo | [in] Indicates the relative path in the sync folder. |
| uint8_t \*dataBuf | [out] Caller-allocated output buffer. |
| size_t \*inOutDataLength | [out] Input buffer capacity and output actual data length. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; <br>returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_RegisterCallbackTable()

```c
CloudDisk_ErrorCode OH_CloudDisk_RegisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath, void (*callback)(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext))
```

**Description**

Registers a callback table for hydration and dehydrate requests.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath, void (*callback)(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext))--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath, void (*callback)(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext))-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] Indicates the registered sync folder path. |
| void (\*callback)(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext) | [in] Registered callback. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; <br>returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

**Reference**:

[OH_CloudDisk_UnregisterCallbackTable](capi-oh-cloud-disk-manager-h.md#oh_clouddisk_unregistercallbacktable)


### OH_CloudDisk_UnregisterCallbackTable()

```c
CloudDisk_ErrorCode OH_CloudDisk_UnregisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath)
```

**Description**

Unregisters the callback table for hydration and dehydrate requests.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnregisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_UnregisterCallbackTable(const CloudDisk_SyncFolderPath syncFolderPath)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath syncFolderPath | [in] Indicates the registered sync folder path. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; <br>returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_Execute()

```c
CloudDisk_ErrorCode OH_CloudDisk_Execute(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext, OH_CloudDisk_CallbackResponse rsp)
```

**Description**

Responds to a callback request and writes the obtained data block to the active placeholder hydration task. The size of a single data block cannot exceed 128 KiB. Before returning a result, the function copies all input fields and data. The total amount of data to be hydrated is subject to the **fetchData.totalSize** returned for the first time. The size must be the same for subsequent calls.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_Execute(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext, OH_CloudDisk_CallbackResponse rsp)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_Execute(const OH_CloudDisk_CallbackReqHead reqHead, OH_CloudDisk_CallbackContext reqContext, OH_CloudDisk_CallbackResponse rsp)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_CloudDisk_CallbackReqHead](capi-clouddisk-oh-clouddisk-callbackreqhead.md) reqHead | Callback request header. |
| [OH_CloudDisk_CallbackContext](capi-clouddisk-oh-clouddisk-callbackcontext.md) reqContext | Callback request context. |
| [OH_CloudDisk_CallbackResponse](capi-clouddisk-oh-clouddisk-callbackresponse.md) rsp | Callback response. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | _DISK_OK is returned if the operation is successful. <br>[CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) is returned otherwise. |

### OH_CloudDisk_HydratePlaceholder()

```c
CloudDisk_ErrorCode OH_CloudDisk_HydratePlaceholder(const CloudDisk_SyncFolderPath *syncFolderPath, const CloudDisk_PathInfo *filePath, OH_CloudDisk_CallbackType type, OH_CloudDisk_HydratePriority priority)
```

**Description**

Actively hydrates a placeholder file or cancels hydration.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_HydratePlaceholder(const CloudDisk_SyncFolderPath *syncFolderPath, const CloudDisk_PathInfo *filePath, OH_CloudDisk_CallbackType type, OH_CloudDisk_HydratePriority priority)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_HydratePlaceholder(const CloudDisk_SyncFolderPath *syncFolderPath, const CloudDisk_PathInfo *filePath, OH_CloudDisk_CallbackType type, OH_CloudDisk_HydratePriority priority)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath \*syncFolderPath | [in] Indicates the registered sync folder path. |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) \*filePath | [in] Indicates the relative path in the sync folder. |
| [OH_CloudDisk_CallbackType](capi-oh-cloud-disk-manager-h.md#oh_clouddisk_callbacktype) type | [in] Indicates the callback type for hydration or cancellation. |
| [OH_CloudDisk_HydratePriority](capi-oh-cloud-disk-manager-h.md#oh_clouddisk_hydratepriority) priority | [in] Indicates the hydrate priority. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; <br>returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_DehydrateFile()

```c
CloudDisk_ErrorCode OH_CloudDisk_DehydrateFile(const CloudDisk_SyncFolderPath *syncFolderPath, const CloudDisk_PathInfo *filePath)
```

**Description**

Dehydrates a fully hydrated placeholder file.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_DehydrateFile(const CloudDisk_SyncFolderPath *syncFolderPath, const CloudDisk_PathInfo *filePath)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_DehydrateFile(const CloudDisk_SyncFolderPath *syncFolderPath, const CloudDisk_PathInfo *filePath)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| const CloudDisk_SyncFolderPath \*syncFolderPath | [in] Indicates the registered sync folder path. |
| [const CloudDisk_PathInfo](capi-clouddisk-clouddisk-pathinfo.md) \*filePath | [in] Indicates the relative path in the sync folder. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the API is called successfully; <br>returns [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_RegisterSyncFolderEx()

```c
CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderEx(const OH_CloudDisk_SyncFolderEx *syncFolder)
```

**Description**

Registers a sync folder with placeholder support info.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderEx(const OH_CloudDisk_SyncFolderEx *syncFolder)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_RegisterSyncFolderEx(const OH_CloudDisk_SyncFolderEx *syncFolder)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [const OH_CloudDisk_SyncFolderEx](capi-clouddisk-oh-clouddisk-syncfolderex.md) \*syncFolder | [in] Indicates the sync folder with placeholder support. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the operation is successful; <br> returns an error code defined in [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |

### OH_CloudDisk_GetSyncFoldersEx()

```c
CloudDisk_ErrorCode OH_CloudDisk_GetSyncFoldersEx(OH_CloudDisk_SyncFolderEx **syncFolders, size_t *count)
```

**Description**

Gets the sync folders with placeholder support info.

<!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFoldersEx(OH_CloudDisk_SyncFolderEx **syncFolders, size_t *count)--><!--Device-CloudDisk_ErrorCode OH_CloudDisk_GetSyncFoldersEx(OH_CloudDisk_SyncFolderEx **syncFolders, size_t *count)-End-->

**System capability**: SystemCapability.FileManagement.CloudDiskManager

**Since**: 26.0.1

**Parameters**:

| Parameter | Description |
| -- | -- |
| [OH_CloudDisk_SyncFolderEx](capi-clouddisk-oh-clouddisk-syncfolderex.md) \*\*syncFolders | [out] Output parameter. <br> Returns the array of [OH_CloudDisk_SyncFolderEx](capi-clouddisk-oh-clouddisk-syncfolderex.md) to store the sync folders. |
| size_t \*count | [out] Output parameter. Returns the number of sync folders. |

**Returns**:

| Type | Description |
| -- | -- |
| [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) | Returns [CLOUD_DISK_OK](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) if the operation is successful; <br> returns an error code defined in [CloudDisk_ErrorCode](capi-cloud-disk-error-code-h.md#clouddisk_errorcode) otherwise. |


