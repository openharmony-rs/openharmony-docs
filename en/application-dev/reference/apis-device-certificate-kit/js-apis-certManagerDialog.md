# @ohos.security.certManagerDialog (Certificate Management Dialog Box)

<!--Kit: Device Certificate Kit-->
<!--Subsystem: Security-->
<!--Owner: @chaceli-->
<!--Designer: @chande-->
<!--Tester: @zhangzhi1995-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=7fd65c0ad9eaae904d6e617db1870fc2a86d5e8a translatedAt=2026-12-03T11:46:11.850Z pushedAt=2026-12-08T10:52:26.560Z nl=1 -->

The **certManagerDialog** module provides APIs for opening the certificate management pages, on which the certificates are installed, uninstalled, and authorized.

> **NOTE**
>
> The initial APIs of this module are supported since API version 13. Newly added APIs will be marked with a superscript to indicate their earliest API version.

## Modules to Import

```ts
import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
```

## CertificateDialogPageType

Enumerates the page types of the certificate management dialog box.

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

| Name      | Value|  Description     |
| ---------- | ------ | --------- |
| PAGE_MAIN | 1      | Main page of the Certificate Manager application.|
| PAGE_CA_CERTIFICATE | 2      | CA certificate list page.|
| PAGE_CREDENTIAL | 3      | Credential list page.|
| PAGE_INSTALL_CERTIFICATE | 4      | Certificate installation page.|

## CertificateType<sup>14+</sup>

Enumerates the types of the certificate to be installed.

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

| Name      | Value|  Description     |
| ---------- | ------ | --------- |
| CA_CERT | 1      | CA certificate.|
| CREDENTIAL_USER<sup>22+</sup> | 2      | User public credential.|
| CREDENTIAL_APP<sup>22+</sup> | 3      | Private credential of an application.|
| CREDENTIAL_UKEY<sup>22+</sup> | 4      | USB Key certificate credential.|
| CREDENTIAL_SYSTEM<sup>23+</sup> | 5      | System credential.|

## CertificateScope<sup>14+</sup>

Defines the usage scope of the certificate to be installed.

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

| Name      | Value|  Description     |
| ---------- | ------ | --------- |
| NOT_SPECIFIED<sup>18+</sup>  | 0      | The usage scope is not specified.|
| CURRENT_USER | 1      | Current user. The certificate is available only to the current login user.|
| GLOBAL_USER<sup>18+</sup> | 2      | All users The certificate is available to all users.|


## CertificateDialogErrorCode

Enumerates the error codes reported when the certificate management dialog box APIs are called.

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

| Name      | Value|  Description     |
| ---------- | ------ | --------- |
| ERROR_GENERIC  | 29700001      | An internal error occurs when the API is called,<br>such as IPC failure, memory operation failure, and file operation failure.|
| ERROR_OPERATION_CANCELED<sup>14+</sup>  | 29700002      | The user cancels the operation in the certificate management dialog box.|
| ERROR_OPERATION_FAILED<sup>14+</sup>  | 29700003      | The user operation in the certificate management dialog box fails.<br>For example, the certificate fails to be installed.|
| ERROR_DEVICE_NOT_SUPPORTED<sup>14+</sup>  | 29700004      | This API is not supported on wearables.|
| ERROR_NOT_COMPLY_SECURITY_POLICY<sup>18+</sup>  | 29700005      | The operation does not comply with the device security policy.<br>For example, the CA certificate of **GLOBAL_USER** is not allowed on the device.|
| ERROR_PARAMETER_VALIDATION_FAILED<sup>22+</sup>  | 29700006      | The input parameter validation fails.<br>For example, the parameter format is incorrect or the value range is invalid.|
| ERROR_NO_AVAILABLE_CERTIFICATE<sup>22+</sup>  | 29700007      | No certificate is available.|
| ERROR_PASSWORD_IS_INCORRECT  | 29700008      | The password is incorrect.<br>**Since:** 26.1.0 |
| ERROR_OPERATION_TIMEOUT  | 29700009      | The certificate management dialog box operation times out.<br>**Since:** 26.0.1 |
| ERROR_NOT_CONCURRENT_SUPPORT  | 29700010      | The API does not support concurrent calls.<br>**Since:** 26.0.1 |

## CertificateDialogProperty<sup>18+</sup>

Defines the property of the certificate management dialog box.

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

| Name             | Type   | Read-Only| Optional| Description                        |
| ----------------- | ------- | ---- | ---- | ---------------------------- |
| showInstallButton | boolean | No  | No  | Whether to display the button for installing the certificate. The value **true** means to display the button; the value **false** means the opposite.|

## CertReference<sup>22+</sup>

Represents the reference information of the credential.

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

| Name             | Type   | Read-Only| Optional| Description                        |
| ----------------- | ------- | ---- | ---- | ---------------------------- |
| certType | [CertificateType](#certificatetype14)   | No  | No  | Certificate type.|
| keyUri | string   | No  | No  | Unique identifier of the credential. The value contains up to 256 bytes.|

## UkeyAuthRequest<sup>22+</sup>

Requests the USB Key PIN authentication.

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

| Name             | Type   | Read-Only| Optional| Description                        |
| ----------------- | ------- | ---- | ---- | ---------------------------- |
| keyUri | string   | No  | No  | Unique identifier of the USB Key certificate credential. The value contains up to 256 bytes. The value can be obtained using [openAuthorizeDialog](#certificatemanagerdialogopenauthorizedialog22). The result contains **CertReference**.|
| customData | Uint8Array   | No   | Yes   | Custom data passed to the Ukey authentication dialog box, with a maximum length of 2048 bytes. Generally, this field needs to be provided only when calling the [openAuthDialogForUkeyProvider](#certificatemanagerdialogopenauthdialogforukeyprovider) API.<br>**Since:** 26.0.1 |
| timeoutDuration | number   | No   | Yes   | Operation timeout of the Ukey authentication dialog box, in seconds. The value is an integer in the range [180, 600], and the default value is **300**.<br>**Since:** 26.0.1 |

## AuthorizeRequest<sup>22+</sup>

Represents the authorization request information of the credential.

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

| Name             | Type   | Read-Only| Optional| Description                        |
| ----------------- | ------- | ---- | ---- | ---------------------------- |
| certTypes | Array<[CertificateType](#certificatetype14)>   | No  | No  | List of certificate types.|
| certPurpose | [certificateManager.CertificatePurpose](js-apis-certManager.md#certificatepurpose22)    | No  | Yes  | Certificate usage.<br>If the **certTypes** parameter contains the **CertificateType.CREDENTIAL_UKEY** type, the **certPurpose** parameter takes effect, indicating that the USB Key certificate credential is filtered based on the specified certificate usage.|
| keyAlgIDs |  Array\<string>  | No  | Yes  | Public key algorithm type of a certificate, which is used to filter the certificate list in the credential authorization dialog box. Only the matched certificates are displayed. The value can be **RSA**, **EC**, or **ECDSA** and is case-sensitive. If this parameter is not passed, certificates are not filtered by algorithm type.<br>If **keyAlgIDs** contains unsupported algorithms, the filter is invalid.<br>The array can contain a maximum of 20 items.<br>**Since**: 26.0.0|
| issuers |  Array\<Uint8Array>  | No  | Yes  | Certificate issuer in DER format, which is used to filter the certificate list in the credential authorization dialog box. Only the matched certificates are displayed.<br>If the issuers array contains an element whose length is 0, the issuers filter does not take effect.<br>The array can contain a maximum of 20 items.<br>**Since**: 26.0.0|
| uri | string  | No  | Yes  | URI displayed in the authorization dialog box, which provides more context about the request for authorization to use the certificate credential.<br>**Since**: 26.0.0|

## AbilityType

Enumerates the ability types of the UKey authentication dialog box.

**Since:** 26.0.1

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

| Name       | Value |  Description      |
| ---------- | ------ | --------- |
| UKEY_AUTH_EXTENSION_ABILITY | 1      | Ability of the [UkeyAuthExtensionAbility](./js-apis-UkeyAuthExtensionAbility.md) type. |

## UkeyAuthDialogInfo

Indicates the information about the Ukey authentication dialog box to be opened.

**Since:** 26.0.1

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

| Name              | Type    | Read-Only | Optional | Description                         |
| ----------------- | ------- | ---- | ---- | ---------------------------- |
| abilityType | [AbilityType](#abilitytype)   | No   | No   | Ability type of the Ukey authentication dialog box. |
| abilityName | string   | No   | No   | Ability name of the Ukey authentication dialog box. The maximum length is 256 bytes, and it cannot be empty. |

## InstallCertificateRequest

Defines the request parameters of the certificate installation dialog box.

**Since:** 26.1.0

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

| Name | Type | Read-Only | Optional | Description |
| ----------------- | ------- | ---- | ---- | ---------------------------- |
| certType | [CertificateType](#certificatetype14) | No | No | Type of certificate to install. Currently supported types are **CA_CERT**, **CREDENTIAL_USER**, and **CREDENTIAL_SYSTEM**. |
| certScope | [CertificateScope](#certificatescope14)   | No   | No   | Usage scope of the certificate to install. Only **CURRENT_USER** and **NOT_SPECIFIED** are currently supported. |
| cert | Uint8Array | No | No |Certificate data, with a size not exceeding 8 KB.<br>When **certType** is **CA_CERT**, the certificate data must be in PEM or DER encoding format.<br>When **certType** is **CREDENTIAL_USER** or **CREDENTIAL_SYSTEM**, the certificate data must be certificate credential data in P12 encoding format. |
| keystorePwd | string   | No   | Yes   | Password of the keystore file. The maximum length is 32 bytes.<br>This parameter is valid only when the value of **certType** is **CREDENTIAL_USER** or **CREDENTIAL_SYSTEM**. If this parameter is specified, no user password input is required in the dialog box. |

## certificateManagerDialog.openCertificateManagerDialog

openCertificateManagerDialog(context: common.Context, pageType: CertificateDialogPageType): Promise\<void>

The **certificateManagerDialog** module provides APIs for opening the certificate management pages, on which the certificates are viewed, installed, and uninstalled. This API uses a promise to return the result.

**Required permissions**: ohos.permission.ACCESS_CERT_MANAGER

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name  | Type                                             | Mandatory| Description                      |
| -------- | ------------------------------------------------- | ---- | -------------------------- |
| context | [common.Context](../apis-ability-kit/js-apis-app-ability-common.md#context)                   | Yes  | Context of the application.|
| pageType | [CertificateDialogPageType](#certificatedialogpagetype)                   | Yes  | Type of the page to display.|

**Return value**

| Type                                       | Description                |
| ------------------------------------------- | -------------------- |
| Promise\<void> | Promise that returns no value.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Certificate Management Dialog Box Error Codes](errorcode-certManagerDialog.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API.     |
| 401      | [Sync] Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. Please try again.    |

**Example**
```ts
import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import { UIContext } from '@kit.ArkUI';

/* context is application context information, which is obtained by the caller. The context here is only an example. */
let context: common.Context = new UIContext().getHostContext() as common.Context;
/* pageType specifies the type of the page to display. In this example, pageType is PAGE_MAIN, which indicates the main page of the Certificate Management application. */
let pageType: certificateManagerDialog.CertificateDialogPageType =
  certificateManagerDialog.CertificateDialogPageType.PAGE_MAIN;
try {
  certificateManagerDialog.openCertificateManagerDialog(context, pageType).then(() => {
    console.info('Succeeded in opening certificate manager dialog.');
  }).catch((error: Error) => {
    let err = error as BusinessError;
    console.error(`Failed to open certificate manager dialog. Code: ${err.code}, message: ${err.message}`);
  });
} catch (error) {
  console.error(`Failed to open certificate manager dialog. Code: ${error.code}, message: ${error.message}`);
}
```
## certificateManagerDialog.openInstallCertificateDialog<sup>14+</sup>

openInstallCertificateDialog(context: common.Context, certType: CertificateType, certScope: CertificateScope, cert: Uint8Array): Promise\<string>

Opens the certificate management installation certificate dialog box. After the certificate is installed successfully, the unique identifier of the certificate is returned, and the application can use this identifier to use the certificate. This API uses a promise to return the result.

**Required permissions**: ohos.permission.ACCESS_CERT_MANAGER

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Device behavior differences**:
1. When the input parameter **certType** is set to **CA_CERT**, this API can be normally called on PCs and 2-in-1 devices, and error code 29700004 is returned on other devices. Since API version 26.0.0, you can use [supportsCACertDialog](#certificatemanagerdialogsupportscacertdialog) to determine whether the device supports opening the CA certificate installation dialog box.
2. When the input parameter **certType** is set to **CREDENTIAL_USER** or **CREDENTIAL_SYSTEM**, this API can be called on PCs, 2-in-1 devices, phones, and tablets.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name  | Type                                             | Mandatory| Description                      |
| -------- | ------------------------------------------------- | ---- | -------------------------- |
| context | [common.Context](../apis-ability-kit/js-apis-app-ability-common.md#context)                   | Yes   | Context of the application. |
| certType | [CertificateType](#certificatetype14)                   | Yes   | Type of the certificate to install. Currently supported: CA_CERT, CREDENTIAL_USER, and CREDENTIAL_SYSTEM. |
| certScope | [CertificateScope](#certificatescope14)                   | Yes   | Scope of use of the certificate to install. Currently supported: CURRENT_USER and NOT_SPECIFIED. |
| cert | Uint8Array                  | Yes   | Certificate data, with a maximum size of 8 KB.<br>When **certType** is **CA_CERT**, the certificate data must be in PEM or DER encoding format.<br>When **certType** is **CREDENTIAL_USER** or **CREDENTIAL_SYSTEM**, the certificate data must be certificate credential data in P12 encoding format. |

**Return value**

| Type                                       | Description                |
| ------------------------------------------- | -------------------- |
| Promise\<string> | Promise used to return the result of the certificate URI. The value contains a maximum of 256 bytes. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Certificate Management Dialog Box Error Codes](errorcode-certManagerDialog.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API.     |
| 401      | [Sync] Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 801      | Capability not supported because the certificate management application hap is not preinstalled in the system.<br>Applicable versions: 26.0.0+ |
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. Please try again.     |
| 29700002 | The user cancels the installation operation.     |
| 29700003 | The user install certificate failed in the certificate manager dialog, such as the certificate is in an invalid format.     |
| 29700004 | For security purposes, the current device does not support this API. You can use the [supportsCACertDialog](#certificatemanagerdialogsupportscacertdialog) to determine whether the device supports opening the dialog box for installing a CA certificate with certType set to CA. |
| 29700005 | The operation does not comply with the device security policy, such as the device does not allow users to manage the CA certificate of the global user.<br>Applicable versions: 18+ |

**Example**
```ts
import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import { UIContext } from '@kit.ArkUI';

/* context is application context information, which is obtained by the caller. The context here is only an example. */
let context: common.Context = new UIContext().getHostContext() as common.Context;
/* certificateType specifies the certificate type. The value CA_CERT here indicates a CA certificate. */
let certificateType: certificateManagerDialog.CertificateType = certificateManagerDialog.CertificateType.CA_CERT;
/* certificateScope specifies the usage scope of the certificate. The value CURRENT_USER here means the certificate can be used by the current user. */
let certificateScope: certificateManagerDialog.CertificateScope =
  certificateManagerDialog.CertificateScope.CURRENT_USER;
/* The CA certificate data must be assigned by the service. In this example, the data is not CA certificate data. */
let caCert: Uint8Array = new Uint8Array([
  0x30, 0x82, 0x0b, 0xc1, 0x02, 0x01
]);
try {
  certificateManagerDialog.openInstallCertificateDialog(context, certificateType, certificateScope, caCert)
    .then((uri: string) => {
      console.info('Succeeded in opening install certificate');
    }).catch((error: Error) => {
      let err = error as BusinessError;
      console.error(`Failed to open install certificate dialog. Code: ${err.code}, message: ${err.message}`);
    });
} catch (error) {
  console.error(`Failed to open install certificate dialog. Code: ${error.code}, message: ${error.message}`);
}
```

## certificateManagerDialog.openInstallCertificateDialog

openInstallCertificateDialog(context: common.Context, request: InstallCertificateRequest): Promise\<string>

Opens the certificate installation dialog box of certificate management. After the certificate is installed successfully, the unique identifier of the certificate is returned, and the application can use this identifier to use the certificate. This API uses a promise to return the result.

**Since:** 26.1.0

**Required permissions**: ohos.permission.ACCESS_CERT_MANAGER

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

**Device behavior differences**:
1. When the input parameter **request.certType** is **CA_CERT**, this API can be normally called on PCs/2-in-1 devices, and error code 29700004 is returned on other devices. You can call [supportsCACertDialog](#certificatemanagerdialogsupportscacertdialog) to check whether the device supports opening the CA certificate installation dialog box.
2. When the input parameter **request.certType** is **CREDENTIAL_USER** or **CREDENTIAL_SYSTEM**, this API can be normally called on PCs/2-in-1, phones, and tablets.

**Parameters**

| Name   | Type                                              | Mandatory | Description                       |
| -------- | ------------------------------------------------- | ---- | -------------------------- |
| context | [common.Context](../apis-ability-kit/js-apis-app-ability-common.md#context)                   | Yes   | Context of the application. |
| request | [InstallCertificateRequest](#installcertificaterequest)                   | Yes   | Request parameters of the certificate installation dialog box. |

**Return value**

| Type                                        | Description                 |
| ------------------------------------------- | -------------------- |
| Promise\<string> | Promise used to return the certificate URI, with a value of up to 256 bytes. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Certificate Management Dialog Box Error Codes](errorcode-certManagerDialog.md).

| ID | Error Message                                                     |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API.     |
| 801      | Capability not supported because the certificate management application hap is not preinstalled in the system.     |
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. Please try again.     |
| 29700002 | The user cancels the installation operation.     |
| 29700003 | The user install certificate failed in the certificate manager dialog, such as the certificate is in an invalid format.     |
| 29700004 | For security purposes, the current device does not support this API. You can use the [supportsCACertDialog](#certificatemanagerdialogsupportscacertdialog) to determine whether the device supports opening the dialog box for installing a CA certificate with certType set to CA. |
| 29700005 | The operation does not comply with the device security policy, such as the device does not allow users to manage the CA certificate of the global user.     |
| 29700006 | Indicates that the input parameters validation failed. For example, the parameter format is incorrect or the value range is invalid. |
| 29700008 | The keystore file password is incorrect.     |

**Example**
```ts
import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import { UIContext } from '@kit.ArkUI';

/* context is the application context, which is obtained by the caller. This is only an example. */
let context: common.Context = new UIContext().getHostContext() as common.Context;
/* certificateType is the certificate type. Here it is set to CREDENTIAL_USER, which means installing a user certificate credential. */
let certificateType: certificateManagerDialog.CertificateType =
  certificateManagerDialog.CertificateType.CREDENTIAL_USER;
/* certificateScope is the certificate usage scope. Here it is set to CURRENT_USER, which means it is available to the current user. */
let certificateScope: certificateManagerDialog.CertificateScope =
  certificateManagerDialog.CertificateScope.CURRENT_USER;
/* The P12 data of the user certificate credential to be installed must be assigned by the service. The data in this example is not P12 data. */
let credential: Uint8Array = new Uint8Array([
  0x30, 0x82, 0x0b, 0xc1, 0x02, 0x01
]);
/* keystorePwd is the password of the keystore file. After this parameter is specified, the user does not need to enter the password in the dialog box. */
let keystorePwd: string = '123456';
let request: certificateManagerDialog.InstallCertificateRequest = {
  certType: certificateType,
  certScope: certificateScope,
  cert: credential,
  keystorePwd: keystorePwd
};
try {
  certificateManagerDialog.openInstallCertificateDialog(context, request)
    .then((uri: string) => {
      console.info('Succeeded in opening install certificate');
    }).catch((error: Error) => {
      let err = error as BusinessError;
      console.error(`Failed to open install certificate dialog. Code: ${err.code}, message: ${err.message}`);
    });
} catch (error) {
  console.error(`Failed to open install certificate dialog. Code: ${error.code}, message: ${error.message}`);
}
```

## certificateManagerDialog.openUninstallCertificateDialog<sup>18+</sup>

openUninstallCertificateDialog(context: common.Context, certType: CertificateType, certUri: string): Promise\<void>

Opens a dialog box for uninstalling a certificate. This API uses a promise to return the result.

**Required permissions**: ohos.permission.ACCESS_CERT_MANAGER

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Device behavior differences:** This API can be normally called on PCs/2-in-1 devices, and error code 29700004 is returned on other devices. Starting from API version 26.0.0, you can call [supportsCACertDialog](#certificatemanagerdialogsupportscacertdialog) to check whether the device supports opening the CA certificate uninstallation dialog box.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name  | Type                                             | Mandatory| Description                      |
| -------- | ------------------------------------------------- | ---- | -------------------------- |
| context | [common.Context](../apis-ability-kit/js-apis-app-ability-common.md#context)                   | Yes  | Context of the application.|
| certType | [CertificateType](#certificatetype14)                   | Yes  | Type of the certificate to uninstall. Only **CA_CERT** is currently supported.|
| certUri | string | Yes | Unique identifier of the certificate to be uninstalled, which can be obtained through the CA certificate installation API or the CA certificate list query API. |

**Return value**

| Type                                       | Description                |
| ------------------------------------------- | -------------------- |
| Promise\<void> | Promise that returns no value.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Certificate Management Dialog Box Error Codes](errorcode-certManagerDialog.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API.     |
| 401      | [Sync] Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. Please try again.     |
| 29700002 | The user cancels the uninstallation operation.     |
| 29700003 | The user uninstall certificate failed in the certificate manager dialog, such as the certificate uri is not exist.     |
| 29700004 | For security purposes, the current device does not support this API. You can use the [supportsCACertDialog](#certificatemanagerdialogsupportscacertdialog) to determine whether the device can open the dialog box for deleting a CA certificate with certType set to CA.     |
| 29700005 | The operation does not comply with the device security policy, such as the device does not allow users to manage the CA certificate of the global user.     |

**Example**
```ts
import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import { UIContext } from '@kit.ArkUI';

/* context is application context information, which is obtained by the caller. The context here is only an example. */
let context: common.Context = new UIContext().getHostContext() as common.Context;
/* certificateType specifies the certificate type. The value CA_CERT indicates a CA certificate is deleted. */
let certificateType: certificateManagerDialog.CertificateType = certificateManagerDialog.CertificateType.CA_CERT;
/* certUri is the unique identifier of the certificate installed. The value here is only an example. */
let certUri: string = 'test';
try {
  certificateManagerDialog.openUninstallCertificateDialog(context, certificateType, certUri).then(() => {
    console.info('Succeeded in opening uninstall certificate');
  }).catch((error: Error) => {
    let err = error as BusinessError;
    console.error(`Failed to open uninstall certificate dialog. Code: ${err.code}, message: ${err.message}`);
  });
} catch (error) {
  console.error(`Failed to open uninstall certificate dialog. Code: ${error.code}, message: ${error.message}`);
}
```

## certificateManagerDialog.openCertificateDetailDialog<sup>18+</sup>

openCertificateDetailDialog(context: common.Context, cert: Uint8Array, property: CertificateDialogProperty): Promise\<void>

Opens the certificate management dialog box and displays the certificate details, such as the basic information, validity period, issuer, and user of the certificate. This API uses a promise to return the result.

**Required permissions**: ohos.permission.ACCESS_CERT_MANAGER

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Device behavior differences:** This API can be normally called on PCs/2-in-1 devices, and error code 29700004 is returned on other devices. Starting from API version 26.0.0, you can call [supportsCACertDialog](#certificatemanagerdialogsupportscacertdialog) to check whether the device supports opening the CA certificate details dialog.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name  | Type                                             | Mandatory| Description                      |
| -------- | ------------------------------------------------- | ---- | -------------------------- |
| context | [common.Context](../apis-ability-kit/js-apis-app-ability-common.md#context)                   | Yes  | Context of the application. |
| cert     | Uint8Array                                                   | Yes   | Certificate data.             |
| property | [CertificateDialogProperty](#certificatedialogproperty18) | Yes  | Property of the certificate management dialog box. |

**Return value**

| Type                                       | Description                |
| ------------------------------------------- | -------------------- |
| Promise\<void> | Promise that returns no value.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Certificate Management Dialog Box Error Codes](errorcode-certManagerDialog.md).

| ID| Error Message                                                    |
| -------- | ------------------------------------------------------------ |
| 201      | Permission verification failed. The application does not have the permission required to call the API. |
| 401      | [Sync] Parameter error. Possible causes: 1. Mandatory parameters are left unspecified; 2. Incorrect parameter types; 3. Parameter verification failed. |
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. Please try again.                |
| 29700003 | Show the certificate detail dialog failed, such as the certificate is in an invalid format. |
| 29700004 | The API is not supported on this device.                     |

**Example**
```ts
import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import { UIContext } from '@kit.ArkUI';

/* context is application context information, which is obtained by the caller. The context here is only an example. */
let context: common.Context = new UIContext().getHostContext() as common.Context;
/* The CA certificate data must be assigned by the service. In this example, the data is not CA certificate data. */
let caCert: Uint8Array = new Uint8Array([
  0x30, 0x82, 0x0b, 0xc1, 0x02, 0x01
]);
let property: certificateManagerDialog.CertificateDialogProperty = {
  showInstallButton: false /* Do not display the button for installing the certificate.*/
};
try {
  certificateManagerDialog.openCertificateDetailDialog(context, caCert, property).then(() => {
    console.info('Succeeded opening certificate detail dialog.');
  }).catch((error: Error) => {
    let err = error as BusinessError;
    console.error(`Failed to open certificate detail dialog. Code: ${err.code}, message: ${err.message}`);
  });
} catch (error) {
  console.error(`Failed to open certificate detail dialog. Code: ${error.code}, message: ${error.message}`);
}
```

## certificateManagerDialog.openAuthorizeDialog<sup>20+</sup>

openAuthorizeDialog(context: common.Context): Promise\<string>

Opens the certificate credential authorization page of the certificate management dialog box to grant a certificate credential to the application. After the API is successfully called, the application can perform signing, signature verification, and details query based on the URI of the authorized certificate credential returned by the API. This API uses a promise to return the result.

**Required permissions**: ohos.permission.ACCESS_CERT_MANAGER

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name    | Type                                                                | Mandatory| Description         |
|---------|--------------------------------------------------------------------|----|-------------|
| context | [common.Context](../apis-ability-kit/js-apis-app-ability-common.md#context) | Yes | Context of the application.|

**Return value**

| Type              | Description                                  |
|------------------|--------------------------------------|
| Promise\<string> | Promise used to return the URI of the certificate authorized. The value contains up to 256 bytes.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Certificate Management Dialog Box Error Codes](errorcode-certManagerDialog.md).

| ID   | Error Message                                                                                                                                           |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| 201      | Permission verification failed. The application does not have the permission required to call the API.                                          |
| 401      | [Sync] Parameter error. Possible causes: 1. A mandatory parameter is left unspecified; 2. Incorrect parameter type; 3. Parameter verification failed. |
| 801      | Capability not supported because the certificate management application hap is not preinstalled in the system.<br>Applicable versions: 26.0.0+ |
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. Please try again.        |
| 29700002 | The user cancels the authorization.                                                                                                             |

**Example**
```ts
import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import { UIContext } from '@kit.ArkUI';

/* context is application context information, which is obtained by the caller. The context here is only an example. */
let context: common.Context = new UIContext().getHostContext() as common.Context;
try {
  /* Open the certificate credential authorization page of the certificate management dialog. */
  certificateManagerDialog.openAuthorizeDialog(context).then((uri: string) => {
    console.info(`Succeeded in authorizing certificate, uri: ${uri}`);
  }).catch((error: Error) => {
    let err = error as BusinessError;
    console.error(`Failed to authorize certificate. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to authorize certificate. Code: ${error.code}, message: ${error.message}`);
}
```
## certificateManagerDialog.openAuthorizeDialog<sup>22+</sup>

openAuthorizeDialog(context: common.Context, authorizeRequest: AuthorizeRequest): Promise\<CertReference>

Opens the certificate credential authorization page of the certificate management dialog box to grant a certificate credential to the application. After the API is successfully called, the application can perform signing, signature verification, and details query based on the URI of the authorized certificate credential returned by the API. The certificate types that can be authorized include the application certificate credential, user certificate credential, and USB Key certificate credential. This API uses a promise to return the result.

**Required permissions**: ohos.permission.ACCESS_CERT_MANAGER

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Device behavior differences**:
- Since API version 26.0.0, this API has no behavior difference on any device.
- In API versions 22 to 24, if the **authorizeRequest.certTypes** array contains only the **CREDENTIAL_UKEY** value, this API can be called on PCs and 2-in-1 devices. On other device types, error code 801 is returned. If the **authorizeRequest.certTypes** array contains the **CREDENTIAL_UKEY** value and other credential types, this API can be called on PCs and 2-in-1 devices. On other device types, the **CREDENTIAL_UKEY** credential is ignored.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name    | Type                                                                | Mandatory| Description         |
|---------|--------------------------------------------------------------------|----|-------------|
| context | [common.Context](../apis-ability-kit/js-apis-app-ability-common.md#context) | Yes | Context of the application.|
| authorizeRequest | [AuthorizeRequest](#authorizerequest22) | Yes | Authorization request information.|

**Return value**

| Type              | Description                                  |
|------------------|--------------------------------------|
| Promise\<[CertReference](#certreference22)> | Promise used to return the result of the authorization certificate reference.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Certificate Management Dialog Box Error Codes](errorcode-certManagerDialog.md).

| ID   | Error Message                                                                                                                                           |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| 201      | Permission verification failed. The application does not have the permission required to call the API.                                          |
| 801      | Capability not supported because the certificate management application hap is not preinstalled in the system.  |
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error; 4. Call other service failed. Please try again.                 |
| 29700002 | The user cancels the authorization.                                                                                                             |
| 29700006 | Indicates that the input parameters validation failed. for example, the parameter format is incorrect or the value range is invalid.            |
| 29700007 | No available certificate for authorization. Possible causes: 1. No certificate matches the filter criteria; 2. All certificates have been deleted.            |

**Example**
```ts
import { certificateManagerDialog, certificateManager } from '@kit.DeviceCertificateKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import { UIContext } from '@kit.ArkUI';

/* context is application context information, which is obtained by the caller. The context here is only an example. */
let context: common.Context = new UIContext().getHostContext() as common.Context;
let certTypes: Array<certificateManagerDialog.CertificateType> = [
  certificateManagerDialog.CertificateType.CREDENTIAL_USER,
  certificateManagerDialog.CertificateType.CREDENTIAL_APP,
  certificateManagerDialog.CertificateType.CREDENTIAL_UKEY
];
let certPurpose: certificateManager.CertificatePurpose = certificateManager.CertificatePurpose.PURPOSE_DEFAULT;
let authorizeRequest: certificateManagerDialog.AuthorizeRequest = { certTypes: certTypes, certPurpose: certPurpose };
try {
  certificateManagerDialog.openAuthorizeDialog(context, authorizeRequest)
    .then((certReference: certificateManagerDialog.CertReference) => {
    let reference = certReference;
    console.info(`Succeeded in opening authorize dialog.`);
  }).catch((error: Error) => {
    let err = error as BusinessError;
    console.error(`Failed to open authorize dialog. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to open authorize dialog. Code: ${error.code}, message: ${error.message}`);
}
```
## certificateManagerDialog.openUkeyAuthDialog<sup>22+</sup>

openUkeyAuthDialog(context: common.Context, ukeyAuthRequest: UkeyAuthRequest): Promise\<void>

Opens the PIN credential authentication page of the USB Key certificate management dialog box. On the displayed page, the user can enter the PIN to authorize the USB Key certificate credential. After the API is successfully called, the USB Key certificate credential is unlocked, and the application can use the credential for operations such as signing and encryption. This API uses a promise to return the result.

**Required permissions**: ohos.permission.ACCESS_CERT_MANAGER

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Device behavior differences**:
- Since API version 26.0.0, this API has no behavior difference on any device.
- In API versions 22 to 24, this API can be properly called on PCs and 2-in-1 devices. If it is called on other device types, error code 801 is returned.

**Model restriction**: This API can be used only in the stage model.

**Parameters**

| Name    | Type                                                                | Mandatory| Description         |
|---------|--------------------------------------------------------------------|----|-------------|
| context | [common.Context](../apis-ability-kit/js-apis-app-ability-common.md#context) | Yes | Context of the application.|
| ukeyAuthRequest | [UkeyAuthRequest](#ukeyauthrequest22) | Yes | Authorization request information of the USB Key certificate credential.|

**Return value**

| Type              | Description                                  |
|------------------|--------------------------------------|
| Promise\<void> | Promise that returns no value.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Certificate Management Dialog Box Error Codes](errorcode-certManagerDialog.md).

| ID   | Error Message                                                                                                                                           |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| 201      | Permission verification failed. The application does not have the permission required to call the API.                                          |
| 801      | Capability not supported because the certificate management application hap is not preinstalled in the system.                                 |
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. Please try again.           |
| 29700002 | The user cancels the authentication operation or operation timed out.                                                                             |
| 29700003 | The authentication operation failed, such as: The USB key certificate does not exist. The USB key status is abnormal. Please ask the user to check the status of the Ukey. The Ukey authentication dialog box cannot be opened concurrently. Please try again later. |
| 29700006 | Indicates that the input parameters validation failed. For example, the parameter format is incorrect or the value range is invalid.            |

**Example**
```ts
import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import { UIContext } from '@kit.ArkUI';

/* context is application context information, which is obtained by the caller. The context here is only an example. */
let context: common.Context = new UIContext().getHostContext() as common.Context;
/* keyUri is the unique identifier of the credential. The invoker obtains the value by itself. The value here is only an example. */
let keyUri: string = 'test';
let ukeyAuthRequest: certificateManagerDialog.UkeyAuthRequest = { keyUri: keyUri };
try {
  certificateManagerDialog.openUkeyAuthDialog(context, ukeyAuthRequest).then(() => {
    console.info(`Succeeded in opening ukey authorization dialog`);
  }).catch((error: Error) => {
    let err = error as BusinessError;
    console.error(`Failed to open ukey authorization dialog. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to open ukey authorization dialog. Code: ${error.code}, message: ${error.message}`);
}
```

## certificateManagerDialog.supportsCACertDialog

supportsCACertDialog(): boolean

Checks whether the CA certificate management dialog box can be opened on the device, including the [openInstallCertificateDialog](#certificatemanagerdialogopeninstallcertificatedialog14), [openUninstallCertificateDialog](#certificatemanagerdialogopenuninstallcertificatedialog18), and [openCertificateDetailDialog](#certificatemanagerdialogopencertificatedetaildialog18) APIs.

**Since**: 26.0.0

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

**Return value**

| Type              | Description                                  |
|------------------|--------------------------------------|
| boolean | Whether the CA certificate management dialog box can be opened. **true**: supported; **false**: not supported|

**Error codes**

For details about the error codes, see [Certificate Management Dialog Box Error Codes](errorcode-certManagerDialog.md).

| ID   | Error Message                                                                                                                                           |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| 29700001 | Internal error. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. Please try again.           |

**Example**
```ts
import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
import { BusinessError } from '@kit.BasicServicesKit';

try {
  /* Check whether the device supports opening the CA certificate management dialog box. */
  let isSupport: boolean = certificateManagerDialog.supportsCACertDialog();
  console.info(`Succeeded in checking whether the device supports CA dialog.`);
} catch (err) {
  let error = err as BusinessError;
  console.error(
    `Failed to check whether the device supports CA dialog. Code: ${error.code}, message: ${error.message}`);
}
```

## certificateManagerDialog.openAuthDialogForUkeyProvider

openAuthDialogForUkeyProvider(dialogInfo: UkeyAuthDialogInfo, ukeyAuthRequest: UkeyAuthRequest): Promise\<void>

Opens the UKey authentication dialog box for the USB key certificate credential to implement custom dialog functions in scenarios such as payment and certificate update. This API is only for use by UKey driver applications. The UKey authentication dialog box must be implemented by the UKey driver application through [UkeyAuthExtensionAbility](js-apis-UkeyAuthExtensionAbility.md). This API uses a promise to return the result.

**Since:** 26.0.1

**Required permissions:** ohos.permission.CRYPTO_EXTENSION_REGISTER

**System capability**: SystemCapability.Security.CertificateManagerDialog

**Model restriction**: This API can be used only in the stage model.

**Device behavior differences**: This API is available on PCs/2-in-1 devices. For other devices, error code 29700005 is returned.

**Parameters**

| Name     | Type                                                                 | Mandatory | Description          |
|---------|--------------------------------------------------------------------|----|-------------|
| dialogInfo | [UkeyAuthDialogInfo](#ukeyauthdialoginfo) | Yes  | Information about the UKey authentication dialog to open. |
| ukeyAuthRequest | [UkeyAuthRequest](#ukeyauthrequest22) | Yes  | Authentication request information of the USB Key certificate credential. |

**Return value**

| Type               | Description                                   |
|------------------|--------------------------------------|
| Promise\<void> | Promise that returns no value. |

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [Certificate Management Dialog Box Error Codes](errorcode-certManagerDialog.md).

| ID    | Error Message                                                                                                                                            |
|----------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| 201      | Permission verification failed. The application does not have the permission required to call the API.                                          |
| 801      | Capability not supported because the certificate management application hap is not preinstalled in the system.                                 |
| 29700001 | The certificate manager service processing failed. Possible causes: 1. IPC communication failed; 2. Memory operation error; 3. File operation error. Please try again. |
| 29700002 | The user cancels the authentication operation.                                                                                                   |
| 29700003 | The authentication operation failed, such as: The USB key certificate does not exist. The USB key status is abnormal. Please ask the user to check the status of the Ukey. |
| 29700005 | The operation does not comply with the device security policy. Only the PC/2in1 device can open the dialog box of the UkeyAuthExtensionAbility type.  |
| 29700006 | Indicates that the input parameters validation failed. For example, the parameter format is incorrect or the value range is invalid.            |
| 29700009 | The operation in the Ukey authentication dialog box timed out.                                                                                  |
| 29700010 | The Ukey authentication dialog box cannot be opened concurrently. Please try again later.                                                        |

**Example**
```ts
import { certificateManagerDialog } from '@kit.DeviceCertificateKit';
import { BusinessError } from '@kit.BasicServicesKit';

/* abilityType is the Ability type of the UKey authentication dialog box. Here it is set to UKEY_AUTH_EXTENSION_ABILITY. */
let abilityType: certificateManagerDialog.AbilityType =
  certificateManagerDialog.AbilityType.UKEY_AUTH_EXTENSION_ABILITY;
/* abilityName is the name of the UkeyAuthExtensionAbility implemented by the UKey driver application. This is only an example. */
let abilityName: string = 'com.example.ukeydriver.UkeyAuthExtensionAbility';
let dialogInfo: certificateManagerDialog.UkeyAuthDialogInfo = {
  abilityType: abilityType,
  abilityName: abilityName
};
/* keyUri is the unique identifier of the USB Key certificate credential, which is obtained by the caller. This is only an example. */
let keyUri: string = 'test';
/* Custom data passed to the UKey authentication dialog box. This is only an example. */
let customData: Uint8Array = new Uint8Array([0x01, 0x02, 0x03]);
let ukeyAuthRequest: certificateManagerDialog.UkeyAuthRequest = {
  keyUri: keyUri,
  customData: customData,
  /* Operation timeout of the UKey authentication dialog box, in seconds. The value is an integer in the range [180, 600]. */
  timeoutDuration: 300
};
try {
  certificateManagerDialog.openAuthDialogForUkeyProvider(dialogInfo, ukeyAuthRequest).then(() => {
    console.info(`Succeeded in opening ukey auth dialog`);
  }).catch((error: Error) => {
    let err = error as BusinessError;
    console.error(`Failed to open ukey auth dialog. Code: ${err.code}, message: ${err.message}`);
  });
} catch (err) {
  let error = err as BusinessError;
  console.error(`Failed to open ukey auth dialog. Code: ${error.code}, message: ${error.message}`);
}
```