# @ohos.data.cloudData (Cloud Service) (System API)
<!--Kit: ArkData-->
<!--Subsystem: DistributedDataManager-->
<!--Owner: @lvcong_oh-->
<!--Designer: @lvcong_oh-->
<!--Tester: @ltttjs; @logic42-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=5d302aee0a10d65eb99032e758e93311ed002f89 translatedAt=2026-12-01T01:34:24.300Z pushedAt=2026-12-04T08:49:48.849Z nl=1 -->

The **cloudData** module provides APIs for implementing device-cloud sync and device-cloud sharing.

Device-cloud sync enables sync of the structured data (in RDB stores) between devices and the cloud. The cloud serves as a data hub to implement data backup in the cloud and data consistency between the devices with the same account.

Device-cloud sharing enables data sharing across accounts based on device-cloud sync. Understanding the following concepts helps you better understand the device-cloud sharing process: **sharingResource**: an identifier of the string type generated for each data record shared by an application when device-cloud sync is performed. It uniquely identifies the data record being shared.

The device-cloud sharing participant refers to all the people selected by the sharing initiator from the friend list to participate in the current data sharing.

The device-cloud sharing invitation code refers to the following: after a share is initiated, an invitation code for the current sharing operation is generated on the sharing server, and the invitation code is attached to the current sharing invitation and pushed to the devices of the invitees through push messages. The invitees can use the invitation code to confirm the invitation.

The **cloudData** module provides the following functionalities:

- [Config](#config): provides APIs for setting device-cloud sync, including enabling and disabling device-cloud sync, clearing data, and notifying data changes.
- [sharing](#sharing11): provides APIs for device-cloud sharing, including sharing or unsharing data, exiting a share, changing the privilege on the shared data, querying participants, confirming an invitation, changing a confirmed invitation, and querying shared resources.

> **NOTE** 
>
> - The initial APIs of this module are supported since API version 10. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> - This topic describes only the system APIs provided by the module. For details about its public APIs, see [@ohos.data.cloudData (Cloud Service)](js-apis-data-cloudData.md).
>
> - Before using this module, ensure that the cloud service is available.

## Modules to Import

```ts
import { cloudData } from '@kit.ArkData';
```

## ClearAction

Enumerates the operations for clearing the downloaded cloud data locally.

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

| Name      |  Value | Description                         |
| --------- | --- | ---------------------------- |
| CLEAR_CLOUD_INFO | 0 | Clear the cloud identifier of the data downloaded from the cloud (the flag indicating that the data comes from the cloud) and retain the data locally. |
| CLEAR_CLOUD_DATA_AND_INFO | 1 | Clear the data downloaded from the cloud, excluding the cloud data that has been modified locally.   |
| CLEAR_CLOUD_NONE<sup>23+</sup> | 2 | Do not clear any data.   |

## ExtraData<sup>11+</sup>

Represents the transparently transmitted data, which contains information required for a data change notification.

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

| Name      | Type   | Read-Only | Optional | Description                                                         |
| --------- | ------ | ---- | ---- | ------------------------------------------------------------ |
| eventId   | string | No   | No   | Event ID. Currently, only the value **cloud_data_change** is supported, indicating cloud data change. Other values are invalid. |
| extraData | string | No   | No   | Data to be transmitted transparently. **extraData** is a JSON string that must contain the **data** field. The **data** field contains information required for a change notification, including the account ID, application bundle name, database name, database type, and database table name. None of the fields can be empty. |

**Example**

```ts
// accountId: ID of the cloud account opened by the user.
// bundleName: application bundle name.
// containerName: name of the database in the cloud.
// databaseScopes: type of the database in the cloud.
// recordTypes: name of the database table in the cloud.

let extraData: cloudData.ExtraData = {
  eventId: "cloud_data_change",
  extraData: '{"data": "{"accountId": "aaa", "bundleName": "com.bbb.xxx", "containerName": "alias", "databaseScopes": ["private", "shared"], "recordTypes": ["xxx", "yyy", "zzz"]}"}',
}
```

## StatisticInfo<sup>12+</sup>

Represents the device-cloud sync statistics.

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

| Name      | Type   | Read-Only | Optional | Description                                                  |
| --------- | ------ | ---- | ---- |-----------------------------------------------------|
| table   | string | No   | No   | Name of the table queried. For example, the value **cloud_notes** indicates that the sync information of the **cloud_notes** table is queried. |
| inserted   | number | No   | No   | Number of data records that are added locally but not synced to the cloud. For example, the value **2** indicates that two data records are added locally but not synced to the cloud.          |
| updated   | number | No   | No   | Number of data records that are modified locally or on the cloud but have not been synced. For example, the value **2** indicates that the table has two data records that are updated locally or on the cloud but not synced. |
| normal | number | No   | No   | Number of consistent data records between the device and the cloud. For example, the value **2** indicates that table has two data records that are consistent between the device and the cloud. |

## SyncStatus<sup>18+</sup>

Enumerates the device-cloud sync task statuses.

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

| Name      | Value   | Description              |
| -------- |-----|-----------------|
| RUNNING | 0  | The device-cloud sync task is running. |
| FINISHED | 1   | The device-cloud sync task is complete. |

## SyncInfo<sup>12+</sup>

Represents device-cloud sync information, including the time, result, and status of the last device-cloud sync.

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

| Name       | Type                                                         | Read-Only | Optional | Description                       |
| ---------- | ------------------------------------------------------------ | ---- | ---- | -------------------------- |
| startTime  | Date                                                         | No   | No   | Start time of the last device-cloud sync. |
| finishTime | Date                                                         | No   | No   | End time of the last device-cloud sync. |
| code       | [relationalStore.ProgressCode](arkts-apis-data-relationalStore-e.md#progresscode10) | No | No | Result of the last device-cloud sync. |
| syncStatus<sup>18+</sup> | [SyncStatus](#syncstatus18) | No | Yes | Status of the last device-cloud sync. The default value is **cloudData.SyncStatus.RUNNING**. |

## DBSwitchInfo<sup>23+</sup>

Defines the switch information of a device-cloud synergy database.

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

| Name      | Type            | Read-Only | Optional | Description                       |
| ---------- | -------------- | ---- | ---- | -------------------------- |
| enable     | boolean           | No   | No   | Whether to enable device-cloud sync for the database. The value **true** indicates that the device-cloud sync is enabled, and the value **false** indicates the opposite. |
| tableInfo  | Record<string, boolean> | No   | Yes   | Device-cloud sync configuration of a table. The key is the table name, and the value is the switch status of the table. The value **true** indicates that device-cloud sync is enabled for the table, and the value **false** indicates the opposite. If this parameter is not set, the device-cloud sync is enabled for the database by default. |

## SwitchConfig<sup>23+</sup>

Defines the switch configuration of a device-cloud synergy database.

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

| Name       | Type            | Read-Only | Optional | Description                       |
| ---------- | -------------- | ---- | ---- | -------------------------- |
| dbInfo     | Record<string, [DBSwitchInfo](#dbswitchinfo23)>    | No   | No   | Switch configuration information of a database. The key is the database name, and the value is the configuration information of the database.   |

## DBActionInfo<sup>23+</sup>

Defines the database-level clear configuration information of device-cloud collaboration.

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

| Name       | Type            | Read-Only | Optional | Description                       |
| ---------- | -------------- | ---- | ---- | -------------------------- |
| action     | [ClearAction](#clearaction)           | No   | No   | Default data clearing rule of the database. |
| tableInfo  | Record<string, [ClearAction](#clearaction)> | No   | Yes   | Table information of the data to be cleared and the clearing rule of each table. The key is the table name, and the value is the clearing rule of the table. If this parameter is not configured, the data clearing rule of the database is used by default.   |

## BundleInfo

Defines the device-cloud sync application information.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

| Name       | Type            | Read-Only | Optional | Description                       |
| ---------- | -------------- | ---- | ---- | -------------------------- |
| bundleName | string           | No   | No   | Application bundle name. |
| storeId    | string | No   | Yes   | Name of the RDB store. The default value is an empty string. If the default value is used, this API queries all databases of this application. |

## ClearConfig<sup>23+</sup>

Defines the database-level clear configuration of device-cloud collaboration.

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

| Name       | Type            | Read-Only | Optional | Description                       |
| ---------- | -------------- | ---- | ---- | -------------------------- |
| dbInfo     | Record<string, [DBActionInfo](#dbactioninfo23)>    | No   | No   | Database information and clear rules for the data to be cleared. The key is the database name, and the value is the clear configuration information of the database.   |

## Config

Provides APIs for setting device-cloud sync, including enabling and disabling device-cloud sync, clearing data, and notifying data changes.

### enableCloud

static enableCloud(accountId: string, switches: Record<string, boolean>, callback: AsyncCallback&lt;void&gt;): void

Enables device-cloud sync. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name      | Type                            | Mandatory | Description                                                         |
| --------- | ------------------------------- | --------- | ------------------------------------------------------------ |
| accountId | string                          | Yes       | ID of the logged-in cloud account.                                         |
| switches  | Record<string, boolean>         | Yes       | Device-cloud sync switch information of each application. The value **true** means to enable the device-cloud switch of the application; the value **false** means the opposite. |
| callback  | AsyncCallback&lt;void&gt;       | Yes       | Callback used to return the result. If device-cloud sync is enabled successfully, the value of **err** is **undefined**; otherwise, the value is an error object. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let account: string = "test_id";
let switches: Record<string, boolean> = { 'test_bundleName1': true, 'test_bundleName2': false };
try {
  cloudData.Config.enableCloud(account, switches, (err: BusinessError) => {
    if (err === undefined) {
      console.info('Succeeded in enabling cloud');
    } else {
      console.error(`Failed to enable.Code: ${err.code}, message: ${err.message}`);
    }
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### enableCloud

static enableCloud(accountId: string, switches: Record<string, boolean>): Promise&lt;void&gt;

Enables device-cloud sync. This API uses a promise to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name      | Type                    | Mandatory | Description                                                        |
| --------- | ----------------------- | --------- | ------------------------------------------------------------------ |
| accountId | string                  | Yes       | ID of the logged-in cloud account.                                 |
| switches  | Record<string, boolean> | Yes       | Device-cloud sync switch settings of each application. The value **true** means to enable the device-cloud switch of the application, and **false** means to disable it. |

**Returns**

| Type                | Description                          |
| ------------------- | ------------------------------------ |
| Promise&lt;void&gt; | Promise that returns no value.       |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let account: string = "test_id";
let switches: Record<string, boolean> = { 'test_bundleName1': true, 'test_bundleName2': false };
try {
  cloudData.Config.enableCloud(account, switches).then(() => {
    console.info('Succeeded in enabling cloud');
  }).catch((err: BusinessError) => {
    console.error(`Failed to enable.Code: ${err.code}, message: ${err.message}`);
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### disableCloud

static disableCloud(accountId: string, callback: AsyncCallback&lt;void&gt;): void

Disables device-cloud synergy. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name      | Type                      | Mandatory | Description                 |
| --------- | ------------------------- | --------- | --------------------------- |
| accountId | string                    | Yes       | ID of the logged-in cloud account. |
| callback  | AsyncCallback&lt;void&gt; | Yes       | Callback used to return the result. If device-cloud sync is disabled successfully, the value of **err** is **undefined**. Otherwise, the value is an error object. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let account: string = "test_id";
try {
  cloudData.Config.disableCloud(account, (err: BusinessError) => {
    if (err === undefined) {
      console.info('Succeeded in disabling cloud');
    } else {
      console.error(`Failed to disableCloud. Code: ${err.code}, message: ${err.message}`);
    }
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### disableCloud

static disableCloud(accountId: string): Promise&lt;void&gt;

Disables device-cloud synergy. This API uses a promise to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name      | Type   | Mandatory | Description                          |
| --------- | ------ | --------- | ------------------------------------ |
| accountId | string | Yes       | ID of the logged-in cloud account. |

**Returns**

| Type                | Description                    |
| ------------------- | ------------------------------ |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let account: string = "test_id";
try {
  cloudData.Config.disableCloud(account).then(() => {
    console.info('Succeeded in disabling cloud');
  }).catch((err: BusinessError) => {
    console.error(`Failed to disableCloud. Code: ${err.code}, message: ${err.message}`);
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### changeAppCloudSwitch

static changeAppCloudSwitch(accountId: string, bundleName: string, status: boolean, callback: AsyncCallback&lt;void&gt;): void

Changes the device-cloud synergy setting for an application. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name      | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| accountId | string                          | Yes  | ID of the logged-in cloud account. |
| bundleName| string                         | Yes  | Application bundle name. |
| status    | boolean                        | Yes  | New device-cloud sync setting. The value **true** means to enable device-cloud sync; the value **false** means the opposite. |
| callback  | AsyncCallback&lt;void&gt;       | Yes  | Callback used to return the result. If the device-cloud sync setting for an application is successfully changed, the value of **err** is **undefined**; otherwise, the value is an error object. |

**Error Codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let account: string = "test_id";
let bundleName: string = "test_bundleName";
try {
  cloudData.Config.changeAppCloudSwitch(account, bundleName, true, (err: BusinessError) => {
    if (err === undefined) {
      console.info('Succeeded in changing App cloud switch');
    } else {
      console.error(`Failed to change App cloud switch. Code: ${err.code}, message: ${err.message}`);
    }
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### changeAppCloudSwitch

static changeAppCloudSwitch(accountId: string, bundleName: string, status: boolean): Promise&lt;void&gt;

Changes the device-cloud synergy setting for an application. This API uses a promise to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name       | Type                            | Mandatory | Description                         |
| ---------- | ------------------------------- | --------- | ----------------------------------- |
| accountId  | string                          | Yes       | ID of the logged-in cloud account. |
| bundleName | string                          | Yes       | Application bundle name. |
| status     | boolean                         | Yes       | New device-cloud sync setting. The value **true** means to enable device-cloud sync; the value **false** means the opposite. |

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error Codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let account: string = "test_id";
let bundleName: string = "test_bundleName";
try {
  cloudData.Config.changeAppCloudSwitch(account, bundleName, true).then(() => {
    console.info('Succeeded in changing App cloud switch');
  }).catch((err: BusinessError) => {
    console.error(`Failed to change App cloud switch. Code is ${err.code}, message is ${err.message}`);
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### changeAppCloudSwitch<sup>23+</sup>

static changeAppCloudSwitch(accountId: string, bundleName: string, status: boolean, config?: SwitchConfig): Promise&lt;void&gt;

Changes the device-cloud synergy setting for an application. This API uses a promise to return the result.

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name      | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | --------- | ----------------------------------- |
| accountId | string                          | Yes       | ID of the logged-in cloud account. |
| bundleName| string                         | Yes       | Application bundle name. |
| status    | boolean                        | Yes       | New device-cloud sync setting. The value **true** means to enable device-cloud sync; the value **false** means the opposite. |
| config    | [SwitchConfig](#switchconfig23)   | No        | Switch configuration of a device-cloud sync database. Device-cloud sync priority: application > database > table. If this parameter is not set, the application-level device-cloud sync is used by default.|

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let account: string = "test_id";
let bundleName: string = "test_bundleName";
let config: cloudData.SwitchConfig = {
  dbInfo: {
    'test_storeName1': {
      enable: true,
      tableInfo: {
        'test_tableName1': true,
        'test_tableName2': false
      }
    }
  }
}
try {
  cloudData.Config.changeAppCloudSwitch(account, bundleName, true, config).then(() => {
    console.info('Succeeded in changing App cloud switch');
  }).catch((err: BusinessError) => {
    console.error(`Failed to change App cloud switch. Code is ${err.code}, message is ${err.message}`);
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### notifyDataChange

static notifyDataChange(accountId: string, bundleName: string, callback: AsyncCallback&lt;void&gt;): void

Notifies the data changes in the cloud. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Server

**Parameters**

| Name       | Type                      | Mandatory | Description                 |
| ---------- | ------------------------- | --------- | --------------------------- |
| accountId  | string                    | Yes       | ID of the logged-in cloud account. |
| bundleName | string                    | Yes       | Application bundle name.             |
| callback   | AsyncCallback&lt;void&gt; | Yes       | Callback used to return the result. If the data changes in the cloud are successfully notified, the value of **err** is **undefined**; otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let account: string = "test_id";
let bundleName: string = "test_bundleName";
try {
  cloudData.Config.notifyDataChange(account, bundleName, (err: BusinessError) => {
    if (err === undefined) {
      console.info('Succeeded in notifying the change of data');
    } else {
      console.error(`Failed to notify the change of data. Code: ${err.code}, message: ${err.message}`);
    }
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### notifyDataChange

static notifyDataChange(accountId: string, bundleName: string): Promise&lt;void&gt;

Notifies the data changes in the cloud. This API uses a promise to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Server

**Parameters**

| Name       | Type   | Mandatory | Description                          |
| ---------- | ------ | --------- | ------------------------------------ |
| accountId  | string | Yes       | ID of the logged-in cloud account.   |
| bundleName | string | Yes       | Application bundle name.            |

**Returns**

| Type                | Description                              |
| ------------------- | ---------------------------------------- |
| Promise&lt;void&gt; | Promise that returns no value.  |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let account: string = "test_id";
let bundleName: string = "test_bundleName";
try {
  cloudData.Config.notifyDataChange(account, bundleName).then(() => {
    console.info('Succeeded in notifying the change of data');
  }).catch((err: BusinessError) => {
    console.error(`Failed to notify the change of data. Code: ${err.code}, message: ${err.message}`);
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### notifyDataChange<sup>11+</sup>

static notifyDataChange(extInfo: ExtraData, callback: AsyncCallback&lt;void&gt;):void

Notifies the data changes in the cloud with the specified information, such as the database and table names (specified by the **extraData** field in **extInfo**). This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name     | Type                      | Mandatory | Description                                    |
| -------- | ------------------------- | --------- | ---------------------------------------------- |
| extInfo  | [ExtraData](#extradata11) | Yes       | Transparently transmitted data, including information about the application that has data changes. |
| callback | AsyncCallback&lt;void&gt; | Yes       | Callback used to return the result. If the operation is successful, **err** is **undefined**. Otherwise, **err** is an error object. |

**Error Codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, which is usually returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let eventId: string = "cloud_data_change";
let extraData: string = '{"data":"{"accountId":"aaa","bundleName":"com.bbb.xxx","containerName":"alias", "databaseScopes": ["private", "shared"],"recordTypes":"["xxx","yyy","zzz"]"}"}';
try {
  cloudData.Config.notifyDataChange({
    eventId: eventId, extraData: extraData
  }, (err: BusinessError) => {
    if (err === undefined) {
      console.info('Succeeded in notifying the change of data');
    } else {
      console.error(`Failed to notify the change of data. Code: ${err.code}, message: ${err.message}`);
    }
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### notifyDataChange<sup>11+</sup>

static notifyDataChange(extInfo: ExtraData, userId: number, callback: AsyncCallback&lt;void&gt;):void

Notifies the data changes of a user in the cloud. You can specify the database and tables with data changes in the **extraData** field in **extInfo**, and specify the user ID through **userId**. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name     | Type                      | Mandatory | Description                                            |
| -------- | ------------------------- | --------- | ------------------------------------------------------ |
| extInfo  | [ExtraData](#extradata11) | Yes       | Transparently transmitted data, including information about the application that has data changes. |
| userId   | number                    | Yes       | User ID, which corresponds to an existing user ID in the system. |
| callback | AsyncCallback&lt;void&gt; | Yes       | Callback used to return the result. If the operation is successful, **err** is **undefined**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, which is usually returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let eventId: string = "cloud_data_change";
let extraData: string = '{"data":"{"accountId":"aaa","bundleName":"com.bbb.xxx","containerName":"alias", "databaseScopes": ["private", "shared"],"recordTypes":"["xxx","yyy","zzz"]"}"}';
let userId: number = 100;
try {
  cloudData.Config.notifyDataChange({
    eventId: eventId, extraData: extraData
  }, userId, (err: BusinessError) => {
    if (err === undefined) {
      console.info('Succeeded in notifying the change of data');
    } else {
      console.error(`Failed to notify the change of data. Code: ${err.code}, message: ${err.message}`);
    }
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### notifyDataChange<sup>11+</sup>

static notifyDataChange(extInfo: ExtraData, userId?: number): Promise&lt;void&gt;

Notifies the data changes in the cloud. You can specify the database and tables with data changes in the **extraData** field in **extInfo**, and specify the user ID through **userId**. This API uses a promise to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name    | Type                      | Mandatory | Description                                                        |
| ------- | ------------------------- | --------- | ------------------------------------------------------------------ |
| extInfo | [ExtraData](#extradata11) | Yes       | Transparently transmitted data, including information about the application that has data changes. |
| userId  | number                    | No        | User ID. This parameter is optional. The default value is the current user ID. If this parameter is specified, the value must be an existing user ID in the system. |

**Returns**

| Type                | Description                          |
| ------------------- | ------------------------------------ |
| Promise&lt;void&gt; | Promise that returns no value.       |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, which is usually returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let eventId: string = "cloud_data_change";
let extraData: string = '{"data":"{"accountId":"aaa","bundleName":"com.bbb.xxx","containerName":"alias", "databaseScopes": ["private", "shared"],"recordTypes":"["xxx","yyy","zzz"]"}"}';
let userId: number = 100;
try {
  cloudData.Config.notifyDataChange({
    eventId: eventId, extraData: extraData
  }, userId).then(() => {
    console.info('Succeeded in notifying the change of data');
  }).catch((err: BusinessError) => {
    console.error(`Failed to notify the change of data. Code: ${err.code}, message: ${err.message}`);
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### queryStatistics<sup>12+</sup>

static queryStatistics(accountId: string, bundleName: string, storeId?: string): Promise&lt;Record&lt;string, Array&lt;StatisticInfo&gt;&gt;&gt;

Queries device-cloud data statistics, which include the data not synced, data synced and consistent, and data synced but inconsistent between the device and the cloud. This API uses a promise to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name  | Type      | Mandatory | Description                                |
| ------- |---------| ---- |-----------------------------------|
| accountId | string  | Yes   | ID of the logged-in cloud account.                       |
| bundleName | string  | Yes   | Application bundle name.                             |
| storeId  | string  | No   | Name of the RDB store. If this parameter is not specified, all local databases of this application are queried by default. |

**Returns**

| Type                                                                                   | Description                     |
|--------------------------------------------------------------------------------------| ------------------------ |
| Promise&lt;Record&lt;string, Array&lt;[StatisticInfo](#statisticinfo12)&gt;&gt;&gt; | Promise used to return the result set where the table name is the key and the statistics array is the value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

const accountId: string = "accountId";
const bundleName: string = "bundleName";
const storeId: string = "storeId";

cloudData.Config.queryStatistics(accountId, bundleName, storeId).then((result) => {
  console.info(`Succeeded in querying statistics. Info is ${JSON.stringify(result)}`);
}).catch((err: BusinessError) => {
  console.error(`Failed to query statistics. Error code is ${err.code}, message is ${err.message}`);
});
```

### queryLastSyncInfo<sup>12+</sup>

static queryLastSyncInfo(accountId: string, bundleName: string, storeId?: string): Promise&lt;Record<string, SyncInfo>>

Queries information about the last device-cloud sync. This API uses a promise to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name       | Type   | Mandatory | Description                                                         |
| ---------- | ------ | --------- | ------------------------------------------------------------ |
| accountId  | string | Yes       | ID of the logged-in cloud account.                                         |
| bundleName | string | Yes       | Application bundle name.                                                   |
| storeId    | string | No        | Name of the RDB store. The default value is an empty string. If the default value is used, this API queries the last device-cloud sync information of all databases of this application. |

**Returns**

| Type                                                         | Description                                         |
| ------------------------------------------------------------ | -------------------------------------------- |
| Promise&lt;Record&lt;string, [SyncInfo](#syncinfo12)&gt;&gt; | Result set of the database names and the last Device-Cloud synchronization information. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

const accountId: string = "accountId";
const bundleName: string = "bundleName";
const storeId: string = "storeId";
try {
  cloudData.Config.queryLastSyncInfo(accountId, bundleName, storeId).then((result) => {
    console.info(`Succeeded in querying last syncinfo. Info is ${JSON.stringify(result)}`);
  }).catch((err: BusinessError) => {
    console.error(`Failed to query last syncinfo. Error code is ${err.code}, message is ${err.message}`);
	});
} catch(e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### batchQueryLastSyncInfo

static batchQueryLastSyncInfo(accountId: string, bundleInfos: Array&lt;BundleInfo&gt;): Promise&lt;Record&lt;string, Record&lt;string, SyncInfo&gt;&gt;&gt;

Queries information about the last device-cloud sync in batches. This API uses a promise to return the result.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name     | Type   | Mandatory | Description                                                         |
| ---------- | ------ | ---- | ------------------------------------------------------------ |
| accountId  | string | Yes   | ID of the logged-in cloud account.                                         |
| bundleInfos | Array&lt;[BundleInfo](#bundleinfo)&gt; | Yes   | Array of application information to be queried in batches. Value range: The array length is [1, 30]. If the array length is out of range, error code 14800001 is returned. |

**Returns**

| Type                                                         | Description                                         |
| ------------------------------------------------------------ | -------------------------------------------- |
| Promise&lt;Record&lt;string, Record&lt;string, [SyncInfo](#syncinfo12)&gt;&gt;&gt; | Promise used to return the application bundle name and the result set of the last device-cloud sync for the database. The key of the outer record is the application bundle name, and the key of the inner record is the database name. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [RDB Store Error Codes](errorcode-data-rdb.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 801      | Capability not supported because the device does not support the device-cloud capability.|
| 14800001 | Invalid arguments. Possible causes: 1. the accountId is empty; 2. the bundlename is null; 3. the number of bundleInfos exceeds the upper limit or the number is 0.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

const accountId: string = "accountId";
const bundleInfos: Array<cloudData.BundleInfo> = [
  { bundleName: "bundleName1", storeId: "storeId1" },
  { bundleName: "bundleName2" }
];

try {
  cloudData.Config.batchQueryLastSyncInfo(accountId, bundleInfos).then((result) => {
    console.info(`Succeeded in querying last sync info. Result is ${JSON.stringify(result)}`);
  }).catch((err: BusinessError) => {
    console.error(`Failed to query last sync info. Error code is ${err.code}, message is ${err.message}`);
  });
} catch(e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### onSyncInfoChanged

static onSyncInfoChanged(bundleInfos: Array&lt;BundleInfo&gt;, progress: Callback&lt;Record&lt;string, Record&lt;string, SyncInfo&gt;&gt;&gt;): void

Subscribes to application sync information changes. This API uses an asynchronous callback to return the result.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name     | Type   | Mandatory | Description                                                         |
| ---------- | ------ | ---- | ------------------------------------------------------------ |
| bundleInfos | Array&lt;[BundleInfo](#bundleinfo)&gt; | Yes   | Array of application information to be subscribed to. Value range: The array length is [1, 30]. If the array length is out of range, error code 14800001 is returned. |
| progress | Callback&lt;Record&lt;string, Record&lt;string, [SyncInfo](#syncinfo12)&gt;&gt;&gt; | Yes   | Callback used to return the application bundle name and the sync result set of the database. The key of the outer record is the application bundle name, and the key of the inner record is the database name. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [RDB Store Error Codes](errorcode-data-rdb.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 801      | Capability not supported because the device does not support the device-cloud capability.|
| 14800001 | Invalid arguments. Possible causes: 1. bundlename is null; 2. the number of bundleInfos exceeds the upper limit or the number is 0.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

const bundleInfos: Array<cloudData.BundleInfo> = [
  { bundleName: "bundleName1", storeId: "storeId1" },
  { bundleName: "bundleName2" }
];

try {
  cloudData.Config.onSyncInfoChanged(bundleInfos, (result) => {
    console.info(`Sync info changed. Result is ${JSON.stringify(result)}`);
  });
} catch(e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### offSyncInfoChanged

static offSyncInfoChanged(bundleInfos: Array&lt;BundleInfo&gt;, progress?: Callback&lt;Record&lt;string, Record&lt;string, SyncInfo&gt;&gt;&gt;): void

Unsubscribes from application sync information changes. This API uses an asynchronous callback to return the result.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name     | Type   | Mandatory | Description                                                         |
| ---------- | ------ | ---- | ------------------------------------------------------------ |
| bundleInfos | Array&lt;[BundleInfo](#bundleinfo)&gt; | Yes   | Array of application information to be unsubscribed from. Value range: The array length is [1, 30]. If the array length is out of range, error code 14800001 is returned. The storeId of the application information during unsubscription must be the same as that during subscription. |
| progress | Callback&lt;Record&lt;string, Record&lt;string, [SyncInfo](#syncinfo12)&gt;&gt;&gt; | No   | Callback used to return the result. If this parameter is passed, the specified callback is unsubscribed. If this parameter is not passed, all callbacks of the application are unsubscribed. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [RDB Store Error Codes](errorcode-data-rdb.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 801      | Capability not supported because the device does not support the device-cloud capability.|
| 14800001 | Invalid arguments. Possible causes: 1. bundlename is null; 2. the number of bundleInfos exceeds the upper limit or the number is 0.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

const bundleInfos: Array<cloudData.BundleInfo> = [
  { bundleName: "bundleName1", storeId: "storeId1" },
  { bundleName: "bundleName2" }
];

const progressCallback = (result: Record<string, Record<string, cloudData.SyncInfo>>) => {
  console.info(`Sync info changed. Result is ${JSON.stringify(result)}`);
};

// Subscribe to synchronization information changes.
try {
  cloudData.Config.onSyncInfoChanged(bundleInfos, progressCallback);
} catch(e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}

// Unsubscribe from the specified callback.
try {
  cloudData.Config.offSyncInfoChanged(bundleInfos, progressCallback);
} catch(e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}

// Unsubscribe from all subscriptions.
try {
  cloudData.Config.offSyncInfoChanged(bundleInfos);
} catch(e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### setGlobalCloudStrategy<sup>12+</sup>

static setGlobalCloudStrategy(strategy: StrategyType, param?: Array&lt;commonType.ValueType&gt;): Promise&lt;void&gt;

Sets a global device-cloud sync strategy. This API uses a promise to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name     | Type                                                                     | Mandatory | Description                |
| ---------- |------------------------------------------------------------------------| ---- |-------------------|
| strategy  | [StrategyType](js-apis-data-cloudData.md#strategytype)    | Yes   | Type of the strategy to configure.          |
| param | Array&lt;[commonType.ValueType](js-apis-data-commonType.md#valuetype)&gt; | No   | Strategy parameters to set. If this parameter is not specified, the strategy configuration is deleted by default. |

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

cloudData.Config.setGlobalCloudStrategy(cloudData.StrategyType.NETWORK, [cloudData.NetWorkStrategy.WIFI]).then(() => {
  console.info('Succeeded in setting the global cloud strategy');
}).catch((err: BusinessError) => {
  console.error(`Failed to set global cloud strategy. Code: ${err.code}, message: ${err.message}`);
});
```

### cloudSync<sup>20+</sup>

static cloudSync(bundleName: string, storeId: string, mode: relationalStore.SyncMode, progress: Callback&lt;relationalStore.ProgressDetails&gt;): Promise&lt;void&gt;

Synchronizes data of a specified application on the device to the cloud. This API uses a promise to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name       | Type   | Mandatory | Description                  |
| ---------- |--------| ---- |-----------------------|
| bundleName | string | Yes   | Bundle name of the application to sync.|
| storeId    | string | Yes   | Name of the database to sync.  |
| mode       | [relationalStore.SyncMode](arkts-apis-data-relationalStore-e.md#syncmode) | Yes | Device-cloud sync mode.|
| progress | Callback&lt;[relationalStore.ProgressDetails](arkts-apis-data-relationalStore-i.md#progressdetails10)&gt; | Yes | Callback used to return the **ProgressDetails** instance. |

**Returns**

| Type                | Description                     |
| ------------------- | ----------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [RDB Store Error Codes](errorcode-data-rdb.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 801      | Capability not supported.|
| 14800001 | Invalid arguments. Possible causes: 1. Empty conditions; 2. Missing GROUP BY clause. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { relationalStore } from '@kit.ArkData';

try {
  cloudData.Config.cloudSync("bundleName", "storeId", relationalStore.SyncMode.SYNC_MODE_TIME_FIRST, (progress) => {
    console.info('Succeeded in getting progress details.');
  }).then(() => {
    console.info('Succeeded in syncing cloud data.');
  }).catch((err: BusinessError) => {
    console.error(`Failed to sync cloud data. Code: ${err.code}, message: ${err.message}`);
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`Failed to sync cloud data. Code: ${error.code}, message: ${error.message}`);
}
```

### clear

static clear(accountId: string, appActions: Record<string, ClearAction>, callback: AsyncCallback&lt;void&gt;): void

Clears the cloud data locally. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name      | Type                                              | Mandatory | Description                                                        |
| --------- | ------------------------------------------------- | --------- | ------------------------------------------------------------------ |
| accountId  | string                                            | Yes       | ID of the logged-in cloud account.                                 |
| appActions | Record<string, [ClearAction](#clearaction)>       | Yes       | Application information and clear rules for the data to be cleared. |
| callback   | AsyncCallback&lt;void&gt;                         | Yes       | Callback used to return the result. If the local cloud data is cleared successfully, **err** is **undefined**. Otherwise, **err** is an error object. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let account: string = "test_id";
type dataType = Record<string, cloudData.ClearAction>
let appActions: dataType = {
  'test_bundleName1': cloudData.ClearAction.CLEAR_CLOUD_INFO,
  'test_bundleName2': cloudData.ClearAction.CLEAR_CLOUD_DATA_AND_INFO
};
try {
  cloudData.Config.clear(account, appActions, (err: BusinessError) => {
    if (err === undefined) {
      console.info('Succeeded in clearing cloud data');
    } else {
      console.error(`Failed to clear cloud data. Code: ${err.code}, message: ${err.message}`);
    }
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### clear

static clear(accountId: string, appActions: Record<string, ClearAction>): Promise&lt;void&gt;

Clears the cloud data locally. This API uses a promise to return the result.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name       | Type                                                | Mandatory | Description                             |
| ---------- | --------------------------------------------------- | --------- | --------------------------------------- |
| accountId  | string                                              | Yes       | ID of the logged-in cloud account.      |
| appActions | Record<string, [ClearAction](#clearaction)>         | Yes       | Application information and clearing rules of the data to be cleared. |

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------------- |
| Promise&lt;void&gt; | Promise that returns no value.  |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let account: string = "test_id";
type dataType = Record<string, cloudData.ClearAction>;
let appActions: dataType = {
  'test_bundleName1': cloudData.ClearAction.CLEAR_CLOUD_INFO,
  'test_bundleName2': cloudData.ClearAction.CLEAR_CLOUD_DATA_AND_INFO
};
try {
  cloudData.Config.clear(account, appActions).then(() => {
    console.info('Succeeded in clearing cloud data');
  }).catch((err: BusinessError) => {
    console.error(`Failed to clear cloud data. Code: ${err.code}, message: ${err.message}`);
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### clear<sup>23+</sup>

static clear(accountId: string, appActions: Record<string, ClearAction>, config?: Record<string, ClearConfig>): Promise&lt;void&gt;

Clears the cloud data locally. This API uses a promise to return the result.

**Model restriction:** This API can be used only in the stage model.

**System API**: This is a system API.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name     | Type                                                | Mandatory | Description                             |
| ---------- | --------------------------------------------------- | ---- | -------------------------------- |
| accountId  | string                                              | Yes   | ID of the logged-in cloud account.             |
| appActions | Record<string, [ClearAction](#clearaction)>         | Yes   | Application information and clearing rule of the data to be cleared. |
| config | Record<string, [ClearConfig](#clearconfig23)>         | No   | Database-level clearing configuration for device-cloud collaboration. The key is the application bundle name, and the value is the database clearing rule of the application. Clearing rule priority: table level > database level > application level. If this parameter is not configured, the application-level data clearing method is used by default.|

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------- |
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken.|
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let account: string = "test_id";
let appActions: Record<string, cloudData.ClearAction> = {
  'test_bundleName1': cloudData.ClearAction.CLEAR_CLOUD_INFO,
  'test_bundleName2': cloudData.ClearAction.CLEAR_CLOUD_DATA_AND_INFO,
  'test_bundleName3': cloudData.ClearAction.CLEAR_CLOUD_NONE,
};
let config: Record<string, cloudData.ClearConfig> = {
  'test_bundleName': {
    dbInfo: {
      'test_storeName': {
        action: cloudData.ClearAction.CLEAR_CLOUD_INFO,
        tableInfo: {
          'test_tableName1': cloudData.ClearAction.CLEAR_CLOUD_INFO,
          'test_tableName2': cloudData.ClearAction.CLEAR_CLOUD_DATA_AND_INFO,
        }
      }
    }
  }
}
try {
  cloudData.Config.clear(account, appActions, config).then(() => {
    console.info('Succeeded in clearing cloud data');
  }).catch((err: BusinessError) => {
    console.error(`Failed to clear cloud data. Code: ${err.code}, message: ${err.message}`);
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### cloudSyncEx

static cloudSyncEx(bundleInfo: BundleInfo, config: relationalStore.CloudSyncConfig, progress: Callback&lt;relationalStore.ProgressDetails&gt;): Promise&lt;void&gt;

Synchronizes data of a specified application between the device and cloud based on the cloud sync configuration. When **downloadOnly** in [CloudSyncConfig](js-apis-data-relationalStore-sys.md#cloudsyncconfig) is set to **true**, only the data on the cloud is synchronized to the device. This API uses a promise to return the result.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System API**: This is a system API.

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name | Type | Mandatory | Description |
|--------|------|------|------|
| bundleInfo | [BundleInfo](#bundleinfo) | Yes | Application bundle information configuration, which is a **BundleInfo** instance. |
| config | [relationalStore.CloudSyncConfig](js-apis-data-relationalStore-sys.md#cloudsyncconfig) | Yes | Cloud sync configuration. |
| progress | Callback&lt;[relationalStore.ProgressDetails](arkts-apis-data-relationalStore-i.md#progressdetails10)&gt; | Yes | Callback used to return the **ProgressDetails** instance. |

**Returns**

| Type | Description |
|------|------|
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [RDB Store Error Codes](errorcode-data-rdb.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken. |
| 202      | Permission verification failed, application is not a system application. |
| 801      | Capability not supported because the device does not support the device-cloud capability. |
| 14800001 | Invalid arguments. Possible causes: 1. Empty conditions. |

**Example**

```ts
import { relationalStore } from '@kit.ArkData';
import { BusinessError } from '@kit.BasicServicesKit';

let bundleInfo: cloudData.BundleInfo = {
  bundleName: 'com.example.myapplication',
  // Other BundleInfo fields...
};

let config: relationalStore.CloudSyncConfig = {
  mode: relationalStore.SyncMode.SYNC_MODE_TIME_FIRST,
  enablePredicate: true
};

try {
  cloudData.Config.cloudSyncEx(bundleInfo, config, (progressDetails: relationalStore.ProgressDetails) => {
    console.info(`Cloud sync progress: ${progressDetails.schedule}, code: ${progressDetails.code}`);
  }).then(() => {
    console.info('Succeeded in cloud sync');
  }).catch((err: BusinessError) => {
    console.error(`Failed to cloud sync. Code: ${err.code}, message: ${err.message}`);
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

### stopCloudSync

static stopCloudSync(bundleInfos: Array&lt;BundleInfo&gt;): Promise&lt;void&gt;

Stops data syncing with the cloud. This API uses a promise to return the result.

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**Required permissions**: ohos.permission.CLOUDDATA_CONFIG

**System API**: This is a system API.

**System capability**: SystemCapability.DistributedDataManager.CloudSync.Config

**Parameters**

| Name | Type | Mandatory | Description |
|--------|------|------|------|
| bundleInfos | Array&lt;[BundleInfo](#bundleinfo)&gt; | Yes | Array of application bundle information configurations. Value range: The array length is [1, 30]. If the array length is out of range, error code 14800001 is returned. |

**Returns**

| Type | Description |
|------|------|
| Promise&lt;void&gt; | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [RDB Store Error Codes](errorcode-data-rdb.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 201      | Permission verification failed, usually the result returned by VerifyAccessToken. |
| 202      | if permission verification failed, application which is not a system application uses system API. |
| 801      | Capability not supported because the device does not support the device-cloud capability. |
| 14800001 | Invalid arguments. Possible causes: 1. bundlename is null; 2. the number of bundleInfos exceeds the upper limit or the number is 0. |

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let bundleInfos: Array<cloudData.BundleInfo> = [
  { bundleName: 'com.example.myapplication1' },
  { bundleName: 'com.example.myapplication2' }
];

try {
  cloudData.Config.stopCloudSync(bundleInfos).then(() => {
    console.info('Succeeded in stopping cloud sync');
  }).catch((err: BusinessError) => {
    console.error(`Failed to stop cloud sync. Code: ${err.code}, message: ${err.message}`);
  });
} catch (e) {
  let error = e as BusinessError;
  console.error(`An unexpected error occurred. Code: ${error.code}, message: ${error.message}`);
}
```

## sharing<sup>11+</sup>

Provides APIs for device-cloud data sharing, including initiating a share, canceling a share, exiting a share, changing the privilege on the shared data, finding participants, confirming an invitation, changing a confirmed invitation, and finding shared resources.

### Role<sup>11+</sup>

Enumerates the roles of the participants in a device-cloud share.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

| Name           | Value   | Description                               |
| --------------| ---- | ---------------------------------- |
| ROLE_INVITER  | 0    | Inviter, the one who shares data. Use the enum name rather than the enum value. |
| ROLE_INVITEE  | 1    | Invitee, the one who can use the shared data. Use the enum name rather than the enum value. |

### State<sup>11+</sup>

Enumerates the device-cloud sharing states.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

| Name           | Value   | Description                               |
| --------------| ---- | ---------------------------------- |
| STATE_UNKNOWN    | 0    | Unknown state. Use the enum name rather than the enum value.   |
| STATE_ACCEPTED   | 1    | The device-cloud sharing invitation is accepted. Use the enum name rather than the enum value. |
| STATE_REJECTED   | 2    | The device-cloud sharing invitation is rejected. Use the enum name rather than the enum value. |
| STATE_SUSPENDED  | 3    | The device-cloud sharing is suspended temporarily. Use the enum name rather than the enum value. |
| STATE_UNAVAILABLE<sup>12+</sup>   | 4    | The device-cloud sharing is unavailable. Use the enum name rather than the enum value. |

### SharingCode<sup>11+</sup>

Enumerates the error codes for device-cloud sharing.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

| Name           | Value   | Description                               |
| --------------| ---- | ---------------------------------- |
| SUCCESS                 | 0    | Operation successful. Use the enum name rather than the enum value.   |
| REPEATED_REQUEST        | 1    | Repeated invitation, which means the participant has been invited. Use the enum name rather than the enum value. |
| NOT_INVITER             | 2    | The participant is not the inviter of this share. Use the enum name rather than the enum value. |
| NOT_INVITER_OR_INVITEE  | 3    | Invalid participant, which means the participant is neither the inviter nor the invitee. Use the enum name rather than the enum value. |
| OVER_QUOTA              | 4    | The number of device-cloud sharing times has reached the limit for the current account. Use the enum name rather than the enum value.   |
| TOO_MANY_PARTICIPANTS   | 5    | The number of device-cloud sharing participants has reached the limit. Use the enum name rather than the enum value. |
| INVALID_ARGS            | 6    | Invalid parameter. Use the enum name rather than the enum value. |
| NETWORK_ERROR           | 7    | Network error. Use the enum name rather than the enum value. |
| CLOUD_DISABLED          | 8    | Cloud is disabled. Use the enum name rather than the enum value.   |
| SERVER_ERROR            | 9    | Server error. Use the enum name rather than the enum value. |
| INNER_ERROR             | 10   | System internal error. Use the enum name rather than the enum value. |
| INVALID_INVITATION      | 11   | Invalid invitation, which means the current invitation has expired or does not exist. Use the enum name rather than the enum value. |
| RATE_LIMIT              | 12   | The amount of data to be synced at a time has reached the limit. Use the enum name rather than the enum value.   |
| CUSTOM_ERROR            | 1000 | Customized error. Error codes smaller than **1000** are used to define internal error codes, and error codes greater than **1000** are used to customize error codes. Use the enum name rather than the enum value. |

### Result&lt;T&gt;<sup>11+</sup>

Defines the return value of the device-cloud sharing result.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

| Name        | Type                        | Read-Only | Optional | Description           |
| ----------- | --------------------------- | -------- | -------- | --------------------- |
| code        | number                      | No       | No       | Error code.           |
| description | string                      | No       | Yes      | Detailed description of the error code. The default value is **undefined**. |
| value       | T                           | No       | Yes      | Value of the returned result. The specific type is specified by the parameter **T**. The default value is **undefined**. |

### Privilege<sup>11+</sup>

Defines the privilege (permissions) on the shared data.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

| Name          | Type                          | Read-Only | Optional  | Description           |
| ----------- | --------------------------- | ---- | ---- | ------------ |
| writable    | boolean              | No   | Yes   | Whether the participant can modify the shared data. The value **true** means the participant can modify the data; the value **false** means the opposite. The default value is **false**.   |
| readable    | boolean              | No   | Yes   | Whether the participant can read the shared data. The value **true** means the participant can read the data; the value **false** means the opposite. The default value is **false**.   |
| creatable   | boolean              | No   | Yes   | Whether the participant can create data to share. The value **true** means the participant can create data; the value **false** means the opposite. The default value is **false**.  |
| deletable   | boolean              | No   | Yes   | Whether the participant can delete the shared data. The value **true** means the participant can delete the data; the value **false** means the opposite. The default value is **false**.  |
| shareable   | boolean              | No   | Yes   | Whether the participant can share the data to others. The value **true** means the participant can share the data; the value **false** means the opposite. The default value is **false**.  |

### Participant<sup>11+</sup>

Represents information about a participant of device-cloud sharing.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

| Name          | Type                          | Read-Only | Optional | Description           |
| ----------- | --------------------------- | ---- | ---- | ------------ |
| identity    | string                    | No   | No   | ID of the participant.              |
| role        | [Role](#role11)           | No   | Yes   | Role of the participant, inviter or invitee. The default value is **undefined**.  |
| state       | [State](#state11)         | No   | Yes   | State of the device-cloud sharing. The default value is **undefined**. |
| privilege   | [Privilege](#privilege11) | No   | Yes   | Permissions on the shared data. The [Privilege](#privilege11) defaults are used by default. |
| attachInfo  | string                    | No   | Yes   | Additional information, such as the verification code used for participant identity verification. The default value is an empty string. |

### allocResourceAndShare<sup>11+</sup>

allocResourceAndShare(storeId: string, predicates: relationalStore.RdbPredicates, participants: Array&lt;Participant&gt;, columns?: Array&lt;string&gt;): Promise&lt;relationalStore.ResultSet&gt;

Allocates a shared resource ID based on the data that matches the specified predicates. This API uses a promise to return the result set of the data to share, which also includes the column names if they are specified.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| storeId      | string                        | Yes   | Database name. |
| predicates   | [relationalStore.RdbPredicates](arkts-apis-data-relationalStore-RdbPredicates.md) | Yes   | Predicate conditions for querying the data of the sharing resource identifier. |
| participants | Array&lt;[Participant](#participant11)&gt; | Yes   | Represents information about a participant of device-cloud sharing. |
| columns      | Array&lt;string&gt;           | No   | Names of the columns to query. The default value is **undefined**, which means no column fields are returned. |

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------- |
| Promise&lt;[relationalStore.ResultSet](arkts-apis-data-relationalStore-ResultSet.md)&gt; | Promise used to return the result set of the data to share. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';
import { relationalStore } from '@kit.ArkData';

let participants = new Array<cloudData.sharing.Participant>();
participants.push({
  identity: '000000000',
  role: cloudData.sharing.Role.ROLE_INVITER,
  state: cloudData.sharing.State.STATE_UNKNOWN,
  privilege: {
    writable: true,
    readable: true,
    creatable: false,
    deletable: false,
    shareable: false
  },
  attachInfo: ''
})
let sharingResource: string;
let predicates = new relationalStore.RdbPredicates('test_table');
predicates.equalTo('data', 'data_test');
cloudData.sharing.allocResourceAndShare('storeName', predicates, participants, ['uuid', 'data']).then((resultSet) => {
  if (resultSet === undefined || resultSet === null) {
    console.error(`resultSet is null`);
    return;
  }
  if (!resultSet.goToFirstRow()) {
    console.error(`row error`);
    return;
  }
  const res = resultSet.getString(resultSet.getColumnIndex(relationalStore.Field.SHARING_RESOURCE_FIELD));
  console.info(`sharing resource: ${res}`);
  sharingResource = res;
}).catch((err: BusinessError) => {
  console.error(`alloc resource and share failed, code is ${err.code},message is ${err.message}`);
})
```

### allocResourceAndShare<sup>11+</sup>

allocResourceAndShare(storeId: string, predicates: relationalStore.RdbPredicates, participants: Array&lt;Participant&gt;, columns: Array&lt;string&gt;, callback: AsyncCallback&lt;relationalStore.ResultSet&gt;): void

Allocates a shared resource ID based on the data that matches the specified predicates. This API uses an asynchronous callback to return the result set of the data to share, which includes the shared resource ID and column names.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| storeId      | string                        | Yes   | Database name. |
| predicates   | [relationalStore.RdbPredicates](arkts-apis-data-relationalStore-RdbPredicates.md) | Yes   | Predicate conditions for querying the data of the sharing resource identifier. |
| participants | Array&lt;[Participant](#participant11)&gt; | Yes   | Participants of device-cloud sharing. |
| columns      | Array&lt;string&gt;           | Yes   | Columns to be searched for. |
| callback     | AsyncCallback&lt;[relationalStore.ResultSet](arkts-apis-data-relationalStore-ResultSet.md)&gt;  | Yes  | Callback used to return the result set of the data to share. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { relationalStore } from '@kit.ArkData';
import { BusinessError } from '@kit.BasicServicesKit';

let participants = new Array<cloudData.sharing.Participant>();
participants.push({
  identity: '000000000',
  role: cloudData.sharing.Role.ROLE_INVITER,
  state: cloudData.sharing.State.STATE_UNKNOWN,
  privilege: {
    writable: true,
    readable: true,
    creatable: false,
    deletable: false,
    shareable: false
  },
  attachInfo: ''
})
let sharingResource: string;
let predicates = new relationalStore.RdbPredicates('test_table');
predicates.equalTo('data', 'data_test');
cloudData.sharing.allocResourceAndShare('storeName', predicates, participants, ['uuid', 'data'], (err: BusinessError, resultSet: relationalStore.ResultSet) => {
  if (err) {
    console.error(`alloc resource and share failed, code is ${err.code},message is ${err.message}`);
    return;
  }
  if (resultSet === undefined || resultSet === null) {
    console.error(`resultSet is null`);
    return;
  }
  if (!resultSet.goToFirstRow()) {
    console.error(`row error`);
    return;
  }
  const res = resultSet.getString(resultSet.getColumnIndex(relationalStore.Field.SHARING_RESOURCE_FIELD));
  console.info(`sharing resource: ${res}`);
  sharingResource = res;
})
```

### allocResourceAndShare<sup>11+</sup>

allocResourceAndShare(storeId: string, predicates: relationalStore.RdbPredicates, participants: Array&lt;Participant&gt;, callback: AsyncCallback&lt;relationalStore.ResultSet&gt;): void

Allocates a shared resource ID based on the data that matches the specified predicates. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| storeId      | string                        | Yes   | Database name. |
| predicates   | [relationalStore.RdbPredicates](arkts-apis-data-relationalStore-RdbPredicates.md) | Yes   | Predicate conditions for querying the data of the sharing resource identifier. |
| participants | Array&lt;[Participant](#participant11)&gt; | Yes   | Represents information about a participant of device-cloud sharing. |
| callback     | AsyncCallback&lt;[relationalStore.ResultSet](arkts-apis-data-relationalStore-ResultSet.md)&gt;  | Yes   | Callback used to return the result set of the data to share. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { relationalStore } from '@kit.ArkData';
import { BusinessError } from '@kit.BasicServicesKit';

let participants = new Array<cloudData.sharing.Participant>();
participants.push({
  identity: '000000000',
  role: cloudData.sharing.Role.ROLE_INVITER,
  state: cloudData.sharing.State.STATE_UNKNOWN,
  privilege: {
    writable: true,
    readable: true,
    creatable: false,
    deletable: false,
    shareable: false
  },
  attachInfo: ''
})
let sharingResource: string;
let predicates = new relationalStore.RdbPredicates('test_table');
predicates.equalTo('data', 'data_test');
cloudData.sharing.allocResourceAndShare('storeName', predicates, participants, (err: BusinessError, resultSet: relationalStore.ResultSet) => {
  if (err) {
    console.error(`alloc resource and share failed, code is ${err.code},message is ${err.message}`);
    return;
  }
  if (resultSet === undefined || resultSet === null) {
    console.error(`resultSet is null`);
    return;
  }
  if (!resultSet.goToFirstRow()) {
    console.error(`row error`);
    return;
  }
  const res = resultSet.getString(resultSet.getColumnIndex(relationalStore.Field.SHARING_RESOURCE_FIELD));
  console.info(`sharing resource: ${res}`);
  sharingResource = res;
})
```

### share<sup>11+</sup>

share(sharingResource: string, participants: Array&lt;Participant&gt;): Promise&lt;Result&lt;Array&lt;Result&lt;Participant&gt;&gt;&gt;&gt;

Shares data based on the specified shared resource ID and participants. This API uses a promise to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| sharingResource   | string                                     | Yes   | Resource identifier of the device-cloud shared data. |
| participants      | Array&lt;[Participant](#participant11)&gt;   | Yes   | Represents information about a participant of device-cloud sharing. |

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------- |
| Promise&lt;[Result](#resultt11)&lt;Array&lt;[Result](#resultt11)&lt;[Participant](#participant11)&gt;&gt;&gt;&gt; | Promise used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let participants = new Array<cloudData.sharing.Participant>();
participants.push({
  identity: '000000000',
  role: cloudData.sharing.Role.ROLE_INVITER,
  state: cloudData.sharing.State.STATE_UNKNOWN,
  privilege: {
    writable: true,
    readable: true,
    creatable: false,
    deletable: false,
    shareable: false
  },
  attachInfo: ''
})
cloudData.sharing.share('sharing_resource_test', participants).then((result) => {
  console.info(`share success, result: ${result}`);
}).catch((err: BusinessError) => {
  console.error(`share failed, code is ${err.code},message is ${err.message}`);
})
```

### share<sup>11+</sup>

share(sharingResource: string, participants: Array&lt;Participant&gt;, callback: AsyncCallback&lt;Result&lt;Array&lt;Result&lt;Participant&gt;&gt;&gt;&gt;): void

Shares data based on the specified shared resource ID and participants. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| sharingResource  | string                                     | Yes   | Resource identifier of the device-cloud shared data. |
| participants     | Array&lt;[Participant](#participant11)&gt; | Yes   | Represents information about a participant of device-cloud sharing. |
| callback         | AsyncCallback&lt;[Result](#resultt11)&lt;Array&lt;[Result](#resultt11)&lt;[Participant](#participant11)&gt;&gt;&gt;&gt;  | Yes   | Callback used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let participants = new Array<cloudData.sharing.Participant>();
participants.push({
  identity: '000000000',
  role: cloudData.sharing.Role.ROLE_INVITER,
  state: cloudData.sharing.State.STATE_UNKNOWN,
  privilege: {
    writable: true,
    readable: true,
    creatable: false,
    deletable: false,
    shareable: false
  },
  attachInfo: ''
})
cloudData.sharing.share('sharing_resource_test', participants, ((err: BusinessError, result) => {
  if (err) {
    console.error(`share failed, code is ${err.code},message is ${err.message}`);
    return;
  }
  console.info(`share succeeded, result: ${result}`);
}))
```

### unshare<sup>11+</sup>

unshare(sharingResource: string, participants: Array&lt;Participant&gt;): Promise&lt;Result&lt;Array&lt;Result&lt;Participant&gt;&gt;&gt;&gt;

Unshares data based on the specified shared resource ID and participants. This API uses a promise to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| sharingResource   | string                                     | Yes   | Resource identifier of the device-cloud shared data. |
| participants      | Array&lt;[Participant](#participant11)&gt; | Yes   | Represents information about a participant of device-cloud sharing. |

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------- |
| Promise&lt;[Result](#resultt11)&lt;Array&lt;[Result](#resultt11)&lt;[Participant](#participant11)&gt;&gt;&gt;&gt; | Promise used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let participants = new Array<cloudData.sharing.Participant>();
participants.push({
  identity: '000000000',
  role: cloudData.sharing.Role.ROLE_INVITER,
  state: cloudData.sharing.State.STATE_UNKNOWN,
  privilege: {
    writable: true,
    readable: true,
    creatable: false,
    deletable: false,
    shareable: false
  },
  attachInfo: ''
})
cloudData.sharing.unshare('sharing_resource_test', participants).then((result) => {
  console.info(`unshare succeeded, result: ${result}`);
}).catch((err: BusinessError) => {
  console.error(`unshare failed, code is ${err.code},message is ${err.message}`);
})
```

### unshare<sup>11+</sup>

unshare(sharingResource: string, participants: Array&lt;Participant&gt;, callback: AsyncCallback&lt;Result&lt;Array&lt;Result&lt;Participant&gt;&gt;&gt;&gt;): void

Unshares data based on the specified shared resource ID and participants. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| sharingResource  | string                                     | Yes   | Resource identifier of the device-cloud shared data. |
| participants     | Array&lt;[Participant](#participant11)&gt; | Yes   | Participants of the device-cloud sharing. |
| callback         | AsyncCallback&lt;[Result](#resultt11)&lt;Array&lt;[Result](#resultt11)&lt;[Participant](#participant11)&gt;&gt;&gt;&gt;  | Yes   | Callback used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let participants = new Array<cloudData.sharing.Participant>();
participants.push({
  identity: '000000000',
  role: cloudData.sharing.Role.ROLE_INVITER,
  state: cloudData.sharing.State.STATE_UNKNOWN,
  privilege: {
    writable: true,
    readable: true,
    creatable: false,
    deletable: false,
    shareable: false
  },
  attachInfo: ''
})
cloudData.sharing.unshare('sharing_resource_test', participants, ((err: BusinessError, result) => {
  if (err) {
    console.error(`unshare failed, code is ${err.code},message is ${err.message}`);
    return;
  }
  console.info(`unshare succeeded, result: ${result}`);
}))
```

### exit<sup>11+</sup>

exit(sharingResource: string): Promise&lt;Result&lt;void&gt;&gt;

Exits the share of the specified shared resource. This API uses a promise to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| sharingResource   | string       | Yes   | Resource identifier of the device-cloud shared data. |

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------- |
| Promise&lt;[Result](#resultt11)&lt;void&gt;&gt; | Promise used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

cloudData.sharing.exit('sharing_resource_test').then((result) => {
  console.info(`exit share success, result: ${result}`);
}).catch((err: BusinessError) => {
  console.error(`exit share failed, code is ${err.code},message is ${err.message}`);
})
```

### exit<sup>11+</sup>

exit(sharingResource: string, callback: AsyncCallback&lt;Result&lt;void&gt;&gt;): void

Exits the share of the specified shared resource. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| sharingResource  | string                | Yes   | Resource identifier of the device-cloud shared data. |
| callback         | AsyncCallback&lt;[Result](#resultt11)&lt;void&gt;&gt;  | Yes   | Callback used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

cloudData.sharing.exit('sharing_resource_test', ((err: BusinessError, result) => {
  if (err) {
    console.error(`exit share failed, code is ${err.code},message is ${err.message}`);
    return;
  }
  console.info(`exit share succeeded, result: ${result}`);
}))
```

### changePrivilege<sup>11+</sup>

changePrivilege(sharingResource: string, participants: Array&lt;Participant&gt;): Promise&lt;Result&lt;Array&lt;Result&lt;Participant&gt;&gt;&gt;&gt;

Changes the privilege on the shared data. This API uses a promise to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| sharingResource   | string                                    | Yes   | Resource identifier of the device-cloud shared data. |
| participants      | Array&lt;[Participant](#participant11)&gt;  | Yes   | Represents information about a participant of device-cloud sharing. |

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------- |
| Promise&lt;[Result](#resultt11)&lt;Array&lt;[Result](#resultt11)&lt;[Participant](#participant11)&gt;&gt;&gt;&gt; | Promise used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let participants = new Array<cloudData.sharing.Participant>();
participants.push({
  identity: '000000000',
  role: cloudData.sharing.Role.ROLE_INVITER,
  state: cloudData.sharing.State.STATE_UNKNOWN,
  privilege: {
    writable: true,
    readable: true,
    creatable: false,
    deletable: false,
    shareable: false
  },
  attachInfo: ''
})

cloudData.sharing.changePrivilege('sharing_resource_test', participants).then((result) => {
  console.info(`change privilege succeeded, result: ${result}`);
}).catch((err: BusinessError) => {
  console.error(`change privilege failed, code is ${err.code},message is ${err.message}`);
})
```

### changePrivilege<sup>11+</sup>

changePrivilege(sharingResource: string, participants: Array&lt;Participant&gt;, callback: AsyncCallback&lt;Result&lt;Array&lt;Result&lt;Participant&gt;&gt;&gt;&gt;): void

Changes the privilege on the shared data. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| sharingResource  | string                | Yes   | Resource identifier of the device-cloud shared data. |
| participants     | Array&lt;[Participant](#participant11)&gt;  | Yes   | Represents information about a participant of device-cloud sharing. |
| callback         | AsyncCallback&lt;[Result](#resultt11)&lt;Array&lt;[Result](#resultt11)&lt;[Participant](#participant11)&gt;&gt;&gt;&gt;  | Yes   | Callback used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let participants = new Array<cloudData.sharing.Participant>();
participants.push({
  identity: '000000000',
  role: cloudData.sharing.Role.ROLE_INVITER,
  state: cloudData.sharing.State.STATE_UNKNOWN,
  privilege: {
    writable: true,
    readable: true,
    creatable: false,
    deletable: false,
    shareable: false
  },
  attachInfo: ''
})

cloudData.sharing.changePrivilege('sharing_resource_test', participants, ((err: BusinessError, result) => {
  if (err) {
    console.error(`change privilege failed, code is ${err.code},message is ${err.message}`);
    return;
  }
  console.info(`change privilege succeeded, result: ${result}`);
}))
```

### queryParticipants<sup>11+</sup>

queryParticipants(sharingResource: string): Promise&lt;Result&lt;Array&lt;Participant&gt;&gt;&gt;

Queries the participants of the specified shared data. This API uses a promise to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| sharingResource   | string                 | Yes   | Resource identifier of the device-cloud shared data. |

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------- |
| Promise&lt;[Result](#resultt11)&lt;Array&lt;[Participant](#participant11)&gt;&gt;&gt; | Promise used to return the participants obtained. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

cloudData.sharing.queryParticipants('sharing_resource_test').then((result) => {
  console.info(`query participants succeeded, result: ${result}`);
}).catch((err: BusinessError) => {
  console.error(`query participants failed, code is ${err.code},message is ${err.message}`);
})
```

### queryParticipants<sup>11+</sup>

queryParticipants(sharingResource: string, callback: AsyncCallback&lt;Result&lt;Array&lt;Participant&gt;&gt;&gt;): void

Queries the participants of the specified shared data. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| sharingResource  | string                | Yes   | Resource identifier of the device-cloud shared data. |
| callback         | AsyncCallback&lt;[Result](#resultt11)&lt;Array&lt;[Participant](#participant11)&gt;&gt;&gt;  | Yes   | Callback invoked to return the result of finding the sharing participants. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

cloudData.sharing.queryParticipants('sharing_resource_test', ((err: BusinessError, result) => {
  if (err) {
    console.error(`query participants failed, code is ${err.code},message is ${err.message}`);
    return;
  }
  console.info(`query participants succeeded, result: ${result}`);
}))
```

### queryParticipantsByInvitation<sup>11+</sup>

queryParticipantsByInvitation(invitationCode: string): Promise&lt;Result&lt;Array&lt;Participant&gt;&gt;&gt;

Queries the participants based on the sharing invitation code. This API uses a promise to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| invitationCode   | string                 | Yes   | Invitation code of the share. |

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------- |
| Promise&lt;[Result](#resultt11)&lt;Array&lt;[Participant](#participant11)&gt;&gt;&gt; | Promise used to return the participants obtained. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

cloudData.sharing.queryParticipantsByInvitation('sharing_invitation_code_test').then((result) => {
  console.info(`query participants by invitation succeeded, result: ${result}`);
}).catch((err: BusinessError) => {
  console.error(`query participants by invitation failed, code is ${err.code},message is ${err.message}`);
})
```

### queryParticipantsByInvitation<sup>11+</sup>

queryParticipantsByInvitation(invitationCode: string, callback: AsyncCallback&lt;Result&lt;Array&lt;Participant&gt;&gt;&gt;): void

Queries the participants based on the sharing invitation code. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| invitationCode  | string                | Yes   | Invitation code of the share. |
| callback        | AsyncCallback&lt;[Result](#resultt11)&lt;Array&lt;[Participant](#participant11)&gt;&gt;&gt; | Yes   | Callback invoked to return the result of querying the sharing participants. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

cloudData.sharing.queryParticipantsByInvitation('sharing_invitation_code_test', ((err: BusinessError, result) => {
  if (err) {
    console.error(`query participants by invitation failed, code is ${err.code},message is ${err.message}`);
    return;
  }
  console.info(`query participants by invitation succeeded, result: ${result}`);
}))
```

### confirmInvitation<sup>11+</sup>

confirmInvitation(invitationCode: string, state: State): Promise&lt;Result&lt;string&gt;&gt;

Confirms the invitation based on the sharing invitation code and obtains the shared resource ID. This API uses a promise to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| invitationCode   | string                 | Yes   | Invitation code of the share. |
| state            | [State](#state11)        | Yes   | Confirmation state. |

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------- |
| Promise&lt;[Result](#resultt11)&lt;string&gt;&gt; | Promise used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let shareResource: string | undefined;
cloudData.sharing.confirmInvitation('sharing_invitation_code_test', cloudData.sharing.State.STATE_ACCEPTED).then((result: cloudData.sharing.Result<string>) => {
  console.info(`confirm invitation succeeded, result: ${result}`);
  shareResource = result.value;
}).catch((err: BusinessError) => {
  console.error(`confirm invitation failed, code is ${err.code},message is ${err.message}`);
})
```

### confirmInvitation<sup>11+</sup>

confirmInvitation(invitationCode: string, state: State, callback: AsyncCallback&lt;Result&lt;string&gt;&gt;): void

Confirms the invitation based on the sharing invitation code and obtains the shared resource ID. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| invitationCode  | string                | Yes   | Invitation code of the share. |
| state           | [State](#state11)       | Yes   | Confirmation state. |
| callback        | AsyncCallback&lt;[Result](#resultt11)&lt;string&gt;&gt; | Yes   | Callback used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

let shareResource: string;
cloudData.sharing.confirmInvitation('sharing_invitation_code_test', cloudData.sharing.State.STATE_ACCEPTED, ((err: BusinessError, result) => {
  if (err) {
    console.error(`confirm invitation failed, code is ${err.code},message is ${err.message}`);
    return;
  }
  console.info(`confirm invitation succeeded, result: ${result}`);
  shareResource = result.value;
}))
```

### changeConfirmation<sup>11+</sup>

changeConfirmation(sharingResource: string, state: State): Promise&lt;Result&lt;void&gt;&gt;

Changes the invitation confirmation state based on the shared resource ID. This API uses a promise to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| sharingResource   | string                 | Yes   | Resource identifier of the device-cloud shared data. |
| state             | [State](#state11)        | Yes   | New confirmation state of the invitation. |

**Returns**

| Type                | Description                      |
| ------------------- | ------------------------- |
| Promise&lt;[Result](#resultt11)&lt;void&gt;&gt; |  Promise used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

cloudData.sharing.changeConfirmation('sharing_resource_test', cloudData.sharing.State.STATE_REJECTED).then((result) => {
  console.info(`change confirmation succeeded, result: ${result}`);
}).catch((err: BusinessError) => {
  console.error(`change confirmation failed, code is ${err.code},message is ${err.message}`);
})
```

### changeConfirmation<sup>11+</sup>

changeConfirmation(sharingResource: string, state: State, callback: AsyncCallback&lt;Result&lt;void&gt;&gt;): void

Changes the invitation confirmation state based on the shared resource ID. This API uses an asynchronous callback to return the result.

**System API**: This is a system API.

**System capability:** SystemCapability.DistributedDataManager.CloudSync.Client

**Parameters**

| Name    | Type                            | Mandatory | Description                         |
| --------- | ------------------------------- | ---- | ---------------------------- |
| sharingResource   | string                 | Yes   | Resource identifier of the device-cloud shared data. |
| state             | [State](#state11)        | Yes   | New confirmation state of the invitation. |
| callback          | AsyncCallback&lt;[Result](#resultt11)&lt;void&gt;&gt; | Yes   | Callback used to return the result. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md).

| ID | Error Message                                             |
| -------- | ---------------------------------------------------- |
| 202      | Permission verification failed, application which is not a system application uses system API.|
| 401      | Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed.|
| 801      | Capability not supported.|

**Example**

```ts
import { BusinessError } from '@kit.BasicServicesKit';

cloudData.sharing.changeConfirmation('sharing_resource_test', cloudData.sharing.State.STATE_REJECTED, ((err: BusinessError, result) => {
  if (err) {
    console.error(`change confirmation failed, code is ${err.code},message is ${err.message}`);
    return;
  }
  console.info(`change confirmation succeeded, result: ${result}`);
}))
```
<!--no_check-->
