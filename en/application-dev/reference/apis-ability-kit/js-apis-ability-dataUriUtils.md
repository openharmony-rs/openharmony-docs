# @ohos.ability.dataUriUtils (DataUriUtils Module)
<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @SKY2001-->
<!--Designer: @yzkp-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!--deprecated_code_no_check-->
<!-- md-trans-meta sourceCommit=87f3e57f3e60c95b6a351554a182b67501a8a0b8 translatedAt=2026-12-07T02:48:25.559Z pushedAt=2026-12-07T03:26:33.392Z nl=1 -->

The DataUriUtils module provides APIs to process URI objects. You can use the APIs to attach an ID to the end of a given URI and obtain, delete, or update the ID attached to the end of a given URI.

> **NOTE**
> 
> The APIs of this module are supported since API version 7 and deprecated since API version 9. You are advised to use [@ohos.app.ability.dataUriUtils](js-apis-app-ability-dataUriUtils.md) instead. Newly added APIs will be marked with a superscript to indicate their earliest API version.

## Modules to Import

```ts
import dataUriUtils from '@ohos.ability.dataUriUtils';
```

## dataUriUtils.getId

getId(uri: string): number

Obtains the ID attached to the end of a given URI.

> **NOTE**
>
> This API is supported since API version 7 and deprecated since API version 9. It is recommended to use [dataUriUtils.getId](js-apis-app-ability-dataUriUtils.md#datauriutilsgetid) in [@ohos.app.ability.dataUriUtils](js-apis-app-ability-dataUriUtils.md) to replace it.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Parameters**

| Name| Type  | Mandatory| Description                       |
| ---- | ------ | ---- | --------------------------- |
| uri  | string | Yes  | Target URI object.|

**Return value**

| Type  | Description                    |
| ------ | ------------------------ |
| number | ID obtained.|

**Example**

```ts
import dataUriUtils from '@ohos.ability.dataUriUtils';

let id = dataUriUtils.getId('com.example.dataUriUtils/1221');
```



## dataUriUtils.attachId

attachId(uri: string, id: number): string

Attaches an ID to the end of a given URI.

> **NOTE**
>
> This API is supported since API version 7 and deprecated since API version 9. It is recommended to use [dataUriUtils.attachId](js-apis-app-ability-dataUriUtils.md#datauriutilsattachid) in [@ohos.app.ability.dataUriUtils](js-apis-app-ability-dataUriUtils.md) to replace it.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Parameters**

| Name| Type  | Mandatory| Description                       |
| ---- | ------ | ---- | --------------------------- |
| uri  | string | Yes  | Target URI object.|
| id   | number | Yes  | ID to be attached.           |

**Return value**

| Type  | Description                 |
| ------ | --------------------- |
| string | URI object with the ID attached.|

**Example**

```ts
import dataUriUtils from '@ohos.ability.dataUriUtils';

let id = 1122;
let uri = dataUriUtils.attachId(
    'com.example.dataUriUtils',
    id,
);
```



## dataUriUtils.deleteId

deleteId(uri: string): string

Deletes the ID from the end of a given URI.

> **NOTE**
>
> This API is supported since API version 7 and deprecated since API version 9. It is recommended to use [dataUriUtils.deleteId](js-apis-app-ability-dataUriUtils.md#datauriutilsdeleteid) in [@ohos.app.ability.dataUriUtils](js-apis-app-ability-dataUriUtils.md) to replace it.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Parameters**

| Name| Type  | Mandatory| Description                       |
| ---- | ------ | ---- | --------------------------- |
| uri  | string | Yes  | URI object from which the ID is to be deleted.|

**Return value**

| Type  | Description               |
| ------ | ------------------- |
| string | URI object with the ID deleted.|

**Example**

```ts
import dataUriUtils from '@ohos.ability.dataUriUtils';

let uri = dataUriUtils.deleteId('com.example.dataUriUtils/1221');
```



## dataUriUtils.updateId

updateId(uri: string, id: number): string

Updates the ID in a given URI.

> **NOTE**
>
> This API is supported since API version 7 and deprecated since API version 9. It is recommended to use [dataUriUtils.updateId](js-apis-app-ability-dataUriUtils.md#datauriutilsupdateid) in [@ohos.app.ability.dataUriUtils](js-apis-app-ability-dataUriUtils.md) to replace it.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

**Parameters**

| Name| Type  | Mandatory| Description               |
| ---- | ------ | ---- | ------------------- |
| uri  | string | Yes  | Target URI object.|
| id   | number | Yes  | New ID.          |

**Return value**

| Type  | Description           |
| ------ | --------------- |
| string | URI object with the new ID.|

**Example**

```ts
import dataUriUtils from '@ohos.ability.dataUriUtils';

let id = 1122;
let uri = dataUriUtils.updateId(
    'com.example.dataUriUtils/1221',
    id
);
```

