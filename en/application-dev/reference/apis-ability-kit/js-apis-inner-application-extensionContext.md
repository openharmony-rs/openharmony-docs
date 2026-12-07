# ExtensionContext
<!--Kit: Ability Kit-->
<!--Subsystem: Ability-->
<!--Owner: @xialiangwei-->
<!--Designer: @jsjzju-->
<!--Tester: @liangchengguang-->
<!--Adviser: @HelloCrease-->
<!-- md-trans-meta sourceCommit=78b37dc80cedb621e1e10520010742ca19e07207 translatedAt=2026-12-07T04:32:33.886Z pushedAt=2026-12-07T08:13:26.692Z nl=1 -->

ExtensionContext provides the context environment for an [ExtensionAbility](js-apis-app-ability-extensionAbility.md). It inherits from [Context](js-apis-inner-application-context.md#context).

This module provides APIs for accessing resources of a specific [ExtensionAbility](js-apis-app-ability-extensionAbility.md).

> **NOTE**
>
>  - The initial APIs of this module are supported since API version 9. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>  - The APIs of this module can be used only in the stage model.

## Modules to Import

```ts
import { common } from '@kit.AbilityKit';
```

## Attributes

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.Ability.AbilityRuntime.Core

| Name| Type| Read-Only| Optional| Description| 
| -------- | -------- | -------- | -------- | -------- |
| currentHapModuleInfo | [HapModuleInfo](js-apis-bundleManager-hapModuleInfo.md) | No| No| Information about the HAP file.|
| config   | [Configuration](js-apis-app-ability-configuration.md) | No| No| Module configuration information.|
| extensionAbilityInfo | [ExtensionAbilityInfo](js-apis-bundleManager-extensionAbilityInfo.md) | No| No| [ExtensionAbility](js-apis-app-ability-extensionAbility.md) information.|

## When to Use
ExtensionContext is mainly used to query the information of the ExtensionAbility it belongs to, the configuration information of the module, and the information of the HAP module. Developers can use the corresponding information based on their own business requirements.

**Example**

Obtain the context in the extended [FormExtensionAbility](../apis-form-kit/js-apis-app-form-formExtensionAbility.md), and query the information such as the HAP module to which the FormExtensionAbility of the extension belongs.

```ts
import { FormExtensionAbility, formBindingData } from '@kit.FormKit';
import { Want } from '@kit.AbilityKit';

export default class MyFormExtensionAbility extends FormExtensionAbility {
  onAddForm(want: Want) {
    console.info(`FormExtensionAbility onAddForm, want: ${want.abilityName}`);
    let extensionContext = this.context;
    let hapInfo = extensionContext.currentHapModuleInfo;
    console.info(`HAP name is: ${hapInfo.name}`);
    let dataObj1: Record<string, string> = {
      'temperature': '11c',
      'time': '11:00'
    };
    let obj1: formBindingData.FormBindingData = formBindingData.createFormBindingData(dataObj1);
    return obj1;
  }
};
```
