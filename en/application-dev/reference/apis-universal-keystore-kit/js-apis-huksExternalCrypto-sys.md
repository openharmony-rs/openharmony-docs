# @ohos.security.huksExternalCrypto (External Key Management) (System API)

<!--Kit: Universal Keystore Kit-->
<!--Subsystem: Security-->
<!--Owner: @wutiantian-gitee-->
<!--Designer: @HighLowWorld-->
<!--Tester: @wxy1234564846-->
<!--Adviser: @zengyawen-->
<!-- md-trans-meta sourceCommit=468ab5f7accdccdf343564eec4f81dc91e1f23aa translatedAt=2026-11-23T08:21:53.937Z pushedAt=2026-11-27T02:49:40.787Z nl=1 -->

Provides the capabilities such as registration and deregistration of external key management extension, PIN authentication, and acquisition of authentication state.

> **NOTE**
>
> This page contains only the system APIs of this module. For other public APIs, see [@ohos.security.huksExternalCrypto (External Key Management)](js-apis-huksExternalCrypto.md).
>
> The initial APIs of this module are supported since API version 22. Newly added APIs will be marked with a superscript to indicate their earliest API version.

## Modules to Import

```ts
import { huksExternalCrypto } from '@kit.UniversalKeystoreKit';
```

## huksExternalCrypto.authUkeyPin

authUkeyPin(resourceId: string, params: Array\<HuksExternalCryptoParam>): Promise\<void>

Authenticates a Ukey PIN. This API uses a promise to return the result.

**System API**: This is a system API.

**System capability**: SystemCapability.Security.Huks.CryptoExtension

**Parameters**

| Name  | Type| Mandatory| Description|
| -------- | -------- | ---- | -------|
| resourceId | string | Yes | Resource ID of a container in the UKey. It can be obtained through [openAuthorizeDialog](../apis-device-certificate-kit/js-apis-certManagerDialog.md#certificatemanagerdialogopenauthorizedialog22), and the result carries the resourceId. |
| params  | Array\<[HuksExternalCryptoParam](js-apis-huksExternalCrypto.md#huksexternalcryptoparam)> | Yes | Parameters to be passed in during the operation. Required TAG: [HUKS_EXT_CRYPTO_TAG_UKEY_PIN](js-apis-huksExternalCrypto.md#huksexternalcryptotag).<br>Since API version 26.0.1, an optional TAG [HUKS_EXT_CRYPTO_TAG_TIMEOUT](js-apis-huksExternalCrypto.md#huksexternalcryptotag) is added to customize the timeout of the asynchronous API. If it is not passed in, the default value of 60 seconds is used. |

**Return value**

| Type    | Description  |
| -------- | ---------- |
| Promise\<void> | Promise that returns no value.|

**Error codes**

For details about the error codes, see [Universal Error Codes](../errorcode-universal.md) and [HUKS Error Codes](errorcode-huks.md).

| ID| Error Message     |
| -------- | ------------- |
| 202 | The caller is not a system application and is not allowed to use system applications. |
| 801 | Capability not supported. Possible causes: 1. The hardware does not support the capability. 2. The chip does not support the capability. 3. A dependent service feature is not supported. |
| 12000005 | IPC communication failed. |
| 12000006 | the UKey driver operation failed. |
| 12000011 | queried entity does not exist. |
| 12000012 | Device environment or input parameter abnormal. This error may occur if the process function is not found, or due to other issues. |
| 12000014 | memory is insufficient. |
| 12000018 | the input parameter is invalid. |
| 12000020 | the provider operation failed. |
| 12000021 | the UKey PIN is locked. |
| 12000022 | the UKey PIN is incorrect. |
| 12000024 | the provider or UKey is busy. |

**Example**

```ts
import { huksExternalCrypto } from '@kit.UniversalKeystoreKit';

function stringToUint8Array(str: string) {
  let arr: number[] = [];
  for (let i = 0, j = str.length; i < j; ++i) {
    arr.push(str.charCodeAt(i));
  }
  return new Uint8Array(arr);
}

let uid: number = 3511;
const testResourceId = "{\"providerName\":\"testProviderName\", \"bundleName\":\"com.example.cryptoapplication\", \"abilityName\":\"CryptoExtension\",\"index\":{\"key\":\"testKey\"}}";
const pin = "123456"; // This is an example. Replace it with the actual user PIN in real services.
const extProperties: Array<huksExternalCrypto.HuksExternalCryptoParam> = [
  {
    tag: huksExternalCrypto.HuksExternalCryptoTag.HUKS_EXT_CRYPTO_TAG_UID,
    value: uid
  }, {
    tag: huksExternalCrypto.HuksExternalCryptoTag.HUKS_EXT_CRYPTO_TAG_UKEY_PIN,
    value: stringToUint8Array(pin)
  }
];
huksExternalCrypto.authUkeyPin(testResourceId, extProperties)
    .then(() => {
        console.info(`promise: authUkeyPin success`);
    });
```
