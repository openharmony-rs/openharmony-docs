# @ohos.arkui.advanced.ExceptionPromptV2

The **ExceptionPromptV2** component is used when an exception occurs and the exception content needs to be prompted.

This component is implemented based on
 [state management V2](../../../ui/state-management/arkts-state-management-overview.md#state-management-v2).
 Compared with
 [state management V1](../../../ui/state-management/arkts-state-management-overview.md#state-management-v1),
 state management V2 delivers enhanced capabilities for deep observation and management of data objects,
 and is no longer limited to the component level. With state management V2, you can more flexibly control
 the data and state of the exception prompt through this component, achieving more efficient UI refresh.

> **NOTE**
 >
 > - If [universal attributes](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) and [universal events](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) are set for **ExceptionPromptV2**,
 > the compilation toolchain will generate an additional node \_\_Common\_\_ and mount the universal attributes or
 > universal events on \_\_Common\_\_, rather than directly applying them to **ExceptionPromptV2** itself.
 > This may cause the set universal attributes or universal events to not take effect or behave unexpectedly.
 > Therefore, it is not recommended to set universal attributes and universal events on **ExceptionPromptV2**.

## Child Components

Not supported

## Modules to Import

```TypeScript
import { MarginTypeV2, PromptOptionsV2, PromptOptionsV2Config, ExceptionPromptV2 } from '@kit.ArkUI';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [PromptOptionsV2](arkts-arkui-arkui-advanced-exceptionpromptv2-promptoptionsv2-c.md) | Defines the configuration information of the exception prompt component. |

### Structs

| Name | Description |
| --- | --- |
| [ExceptionPromptV2](arkts-arkui-arkui-advanced-exceptionpromptv2-exceptionpromptv2-s.md) | Defines an exception prompt component, which is used when there is an exception that needs to be prompted. |

### Interfaces

| Name | Description |
| --- | --- |
| [PromptOptionsV2Config](arkts-arkui-arkui-advanced-exceptionpromptv2-promptoptionsv2config-i.md) | Defines the configuration information API for constructing a **PromptOptionsV2** object. |

### Types

| Name | Description |
| --- | --- |
| [OnActionTextClickCallback](arkts-arkui-onactiontextclickcallback-t.md) | Defines the callback function type for tapping the icon button on the right. |
| [OnTipClickCallback](arkts-arkui-ontipclickcallback-t.md) | Defines the callback function type for tapping the left-side tip text. |

### Enums

| Name | Description |
| --- | --- |
| [MarginTypeV2](arkts-arkui-arkui-advanced-exceptionpromptv2-margintypev2-e.md) | Defines the margin type of the exception prompt. |
