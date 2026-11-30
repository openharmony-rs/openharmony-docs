# Persisting Temporary Permissions
<!--Kit: Core File Kit-->
<!--Subsystem: FileManagement-->
<!--Owner: @lvzhenjie; @hongjin-li_admin-->
<!--Designer: @chenxi0605; @JerryH1011-->
<!--Tester: @leiyuqian; @zsyztt; @yue-ye2-->
<!--Adviser: @jinqiuheng-->
<!-- md-trans-meta sourceCommit=486e4c13b8e8779ccf0434916e16f6d42c8a925f translatedAt=2026-11-28T06:09:29.961Z nl=1 -->

## When to Use

An app can obtain temporary authorization through Picker by [selecting a file](select-user-file.md) or [saving a file](save-user-file.md). The temporary authorization is cleared after the app exits or the device restarts. If the app needs to directly access previously accessed files after restarting or after a device restart, persistent authorization is required for the files.

## Persisting a Temporary Permission Granted by Picker

When you select a file or folder through Picker for temporary authorization, the URI obtained has only **temporary read/write permission**. The app can subsequently persist the authorization through the file sharing API ([ohos.fileshare](../reference/apis-core-file-kit/js-apis-fileShare.md)) as needed.

1. When an app only temporarily needs to access data in a public directory, for example, a communication app needs to send a user file or image, the app calls the Picker's [select()](../reference/apis-core-file-kit/js-apis-file-picker.md#select-3) API to select the file or image to send. In this case, the app obtains temporary access permission to the file. After the app restarts or the device restarts, the app must use Picker again to select the file for access.

2. If an app needs long-term access to a file or directory, it can use a Picker to select the file or directory and obtain temporary access, and then call persistPermission ([ohos.fileshare.persistPermission](../reference/apis-core-file-kit/js-apis-fileShare.md#filesharepersistpermission11)) to persist the permission, provided that the grantor allows the permission to be persisted. For example, when a file is selected using a Picker, the Picker grants the permission to the current app, allowing the app to persist the permission. This is useful for scenarios such as a document editing app that needs to reopen a previously edited file directly from the history list without invoking the Picker again for authorization.

    You can use **canIUse()** to check whether the device supports the following system capability: SystemCapability.FileManagement.AppFileService.FolderAuthorization.

    ```ts
    if (!canIUse('SystemCapability.FileManagement.AppFileService.FolderAuthorization')) {
        console.error('this api is not supported on this device');
        return;
    }
    ```

    **Required Permissions**<br>
    ohos.permission.FILE_ACCESS_PERSIST. For details about how to request the permission, see [Workflow for Requesting Permissions](../security/AccessToken/determine-application-mode.md).

    **Example**

    <!-- @[persist_permission_example](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/CoreFile/PersistPermission/entry/src/main/ets/persistpermission/PersistPermission.ets) -->  
    
    ``` TypeScript
    import { BusinessError } from '@kit.BasicServicesKit';
    import { picker, fileShare } from '@kit.CoreFileKit';
    import { common } from '@kit.AbilityKit';
    import { preferences } from '@kit.ArkData';
    
    export async function persistPermissionExample(context: common.UIAbilityContext): Promise<void> {
      try {
        // ...
        let store = await preferences.getPreferences(context, { name: 'persist_permission' });
        let documentSelectOptions = new picker.DocumentSelectOptions();
        let documentPicker = new picker.DocumentViewPicker();
        let uris = await documentPicker.select(documentSelectOptions);
        if (uris.length === 0) {
          console.info('No URI selected');
          return;
        }
        // You can combine multiple permissions. For example, for read and write permissions, use fileShare.OperationMode.READ_MODE | fileShare.OperationMode.WRITE_MODE.
        // Note: You can perform persistent authorization only on the obtained temporary permission. Otherwise, an error is reported.
        let policyInfo: fileShare.PolicyInfo = {
          uri: uris[0],
          operationMode: fileShare.OperationMode.READ_MODE,
        };
        let policies: fileShare.PolicyInfo[] = [policyInfo];
        await fileShare.persistPermission(policies);
        // Save the most recently persisted URI for activation and revocation.
        await store.put('uri', uris[0]);
        await store.flush();
        console.info('persistPermission successfully');
      } catch (error) {
        let err = error as BusinessError<Array<fileShare.PolicyErrorResult>>;
        console.error(`persistPermission failed with err, Error code: ${err.code}, message: ${err.message}`);
        if (err.code === 13900001 && err.data) {
          for (let i = 0; i < err.data.length; i++) {
            console.error('error code : ' + JSON.stringify(err.data[i].code));
            console.error('error uri : ' + JSON.stringify(err.data[i].uri));
            console.error('error reason : ' + JSON.stringify(err.data[i].message));
          }
        }
      }
    }
    ```

    > **NOTE**
    >
    > 1. It is recommended that you store the persistent authorization file information locally in the app for later activation of the persistent files as needed.
    > 2. The persistent authorization data is stored in the system database. After the app or device restarts, you need to activate the persisted authorization before you can use it normally. For details, see [Activating a Persistent Permission for Accessing a File or Folder](#activating-a-persistent-permission-for-accessing-a-file-or-folder).
    > 3. For the persistent permission API, you can use **canIUse()** to check whether the capability is available, and you need to request the corresponding permission.
    > 4. When the app is uninstalled, all previous authorization data is cleared. After the app is reinstalled, you need to request authorization again.
    > 5. You can only persist a temporary permission that has already been obtained. Otherwise, an error is reported.

    For details about how to persist a temporary permission using C/C++ APIs, see [OH_FileShare_PersistPermission](native-fileshare-guidelines.md).

3. You can use [ohos.fileshare.revokePermission](../reference/apis-core-file-kit/js-apis-fileShare.md#filesharerevokepermission11) to revoke the persistent permission from a file, and update the data stored in the application to remove the corresponding recent access record.

    **Required Permissions**<br>
    ohos.permission.FILE_ACCESS_PERSIST. For details about how to request the permission, see [Workflow for Requesting Permissions](../security/AccessToken/determine-application-mode.md).

    **Example**

    <!-- @[revoke_permission_example](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/CoreFile/PersistPermission/entry/src/main/ets/persistpermission/PersistPermission.ets) -->  
    
    ``` TypeScript
    import { BusinessError } from '@kit.BasicServicesKit';
    import { picker, fileShare } from '@kit.CoreFileKit';
    import { common } from '@kit.AbilityKit';
    import { preferences } from '@kit.ArkData';
    
    // ...
    export async function revokePermissionExample(context: common.UIAbilityContext): Promise<void> {
      try {
        let store = await preferences.getPreferences(context, { name: 'persist_permission' });
        // Use a URI obtained through Picker and successfully persisted, rather than constructing one manually.
        let uri = await store.get('uri', '') as string;
        if (uri.length === 0) {
          console.info('Persist a URI before using this operation');
          return;
        }
        // You can combine multiple permissions to cancel, for example, read/write permissions can use fileShare.OperationMode.READ_MODE | fileShare.OperationMode.WRITE_MODE.
        // Note: You can only cancel persistent authorization for persistent permissions that have been obtained; otherwise, an error is reported.
        let policyInfo: fileShare.PolicyInfo = {
          uri: uri,
          operationMode: fileShare.OperationMode.READ_MODE,
        };
        let policies: fileShare.PolicyInfo[] = [policyInfo];
        await fileShare.revokePermission(policies);
        await store.delete('uri');
        await store.flush();
        console.info('revokePermission successfully');
      } catch (error) {
        let err = error as BusinessError<Array<fileShare.PolicyErrorResult>>;
        console.error(`revokePermission failed with err, Error code: ${err.code}, message: ${err.message}`);
        if (err.code === 13900001 && err.data) {
          for (let i = 0; i < err.data.length; i++) {
            console.error('error code : ' + JSON.stringify(err.data[i].code));
            console.error('error uri : ' + JSON.stringify(err.data[i].uri));
            console.error('error reason : ' + JSON.stringify(err.data[i].message));
          }
        }
      }
    }
    ```

    > **NOTE**
    >
    > 1. The URI in the example comes from the persistent data stored by the app.
    > 2. You can only revoke a persistent permission that has already been obtained. It is recommended that you revoke the corresponding persistent permission based on your usage requirements.
    > 3. For the persistent permission API, you can use **canIUse()** to check whether the capability is available, and you need to request the corresponding permission.

    **Note:** For details about how to revoke a persistent permission using C/C++ APIs, see [OH_FileShare_RevokePermission](native-fileshare-guidelines.md).

## Activating a Persistent Permission for Accessing a File or Folder

Each time an application is started, its persistent permissions have not been loaded to the memory. To make a persistent permission still valid after the application is restarted, use [ohos.fileshare.activatePermission](../reference/apis-core-file-kit/js-apis-fileShare.md#fileshareactivatepermission11) to activate the permission.

**Required Permissions**<br>
ohos.permission.FILE_ACCESS_PERSIST. For details about how to request the permission, see [Workflow for Requesting Permissions](../security/AccessToken/determine-application-mode.md).

**Example**

<!-- @[activate_permission_example](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/CoreFile/PersistPermission/entry/src/main/ets/persistpermission/PersistPermission.ets) -->  

``` TypeScript
import { BusinessError } from '@kit.BasicServicesKit';
import { picker, fileShare } from '@kit.CoreFileKit';
import { common } from '@kit.AbilityKit';
import { preferences } from '@kit.ArkData';

// ...
export async function activatePermissionExample(context: common.UIAbilityContext): Promise<void> {
  try {
    let store = await preferences.getPreferences(context, { name: 'persist_permission' });
    // Use a URI obtained through Picker and successfully persisted, rather than constructing one manually.
    let uri = await store.get('uri', '') as string;
    if (uri.length === 0) {
      console.info('Persist a URI before using this operation');
      return;
    }
    // Multiple permissions can be activated in combination. For example, for read and write permissions, use fileShare.OperationMode.READ_MODE | fileShare.OperationMode.WRITE_MODE.
    // Note: Activation of persistent authorization can only be performed on permissions that have already been persisted. Otherwise, an error will be reported.
    let policyInfo: fileShare.PolicyInfo = {
      uri: uri,
      operationMode: fileShare.OperationMode.READ_MODE,
    };
    let policies: fileShare.PolicyInfo[] = [policyInfo];
    await fileShare.activatePermission(policies);
    console.info('activatePermission successfully');
  } catch (error) {
    let err = error as BusinessError<Array<fileShare.PolicyErrorResult>>;
    console.error(`activatePermission failed with err, Error code: ${err.code}, message: ${err.message}`);
    if (err.code === 13900001 && err.data) {
      for (let i = 0; i < err.data.length; i++) {
        console.error('error code : ' + JSON.stringify(err.data[i].code));
        console.error('error uri : ' + JSON.stringify(err.data[i].uri));
        console.error('error reason : ' + JSON.stringify(err.data[i].message));
      }
    }
  }
}
```

> **NOTE**
>
> 1. The URI in the example comes from the persistent data stored by the app.
> 2. It is recommended that you activate the corresponding persistent permissions based on your usage requirements. Do not blindly activate all of them.
> 3. If activation fails and indicates that the permission is not persisted, you can persist it by following the example.
> 4. For the persistent permission API, you can use **canIUse()** to check whether the capability is available, and you need to request the corresponding permission.

For details about how to activate a persistent permission using C/C++ APIs, see [OH_FileShare_ActivatePermission](native-fileshare-guidelines.md).

## Persistent Permission Retention Configuration

Starting from API version 24, the system supports the persistent permission retention capability. When the app is uninstalled, the persistent permissions are retained based on the **ohos.fileshare.supportPreservePersistentPermission** tag. When the app is reinstalled, the previously retained persistent permissions are restored.

### Configuration Method

You can configure the ohos.fileshare.supportPreservePersistentPermission tag in the metadata under the module tag in the app module-level configuration file [src/main/module.json5](../quick-start/module-configuration-file.md) to enable the persistent permission retention capability.

**metadata Tag Configuration Example**

``` JSON5
{
  "module": {
    // ...
    "metadata": [
      {
        "name": "ohos.fileshare.supportPreservePersistentPermission"
      }
    ],
    // ...
  }
}
```
**Description of the ohos.fileshare.supportPreservePersistentPermission Tag**

| Name | Description | Type | Mandatory |
| -------- | -------- | -------- | -------- |
| name | Identifies the metadata name. The value is fixed as **ohos.fileshare.supportPreservePersistentPermission**. | String | Yes |

## Permission Retention for External Storage Media

Starting from API version 26.0.1, permission retention for external storage media is supported.

When external storage media, such as a USB flash drive or TF card, is removed, the system clears all temporary permissions for that medium and retains all permission records that have been persisted. When the same medium is reinserted, the system automatically restores the retained persistent permissions to a usable state, without requiring the user to grant permission again.

Persistent permission records are retained for **30 days**. If an external storage medium is not reinserted for more than 30 days, its persistent permission records are automatically cleared when any external storage medium is inserted.

> **NOTE**
>
> The 30-day retention period for permission records is calculated based on the system time. If the system time is adjusted, expiration is determined using the adjusted time. This may cause permission records to be cleared early or retained for longer.
