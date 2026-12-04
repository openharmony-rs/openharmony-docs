# SwipeRefresherV2
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @ybhou1993-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=da592bfca4d7f6cca14fde552dddf38596520f69 translatedAt=2026-12-01T02:08:50.392Z pushedAt=2026-12-04T08:49:48.922Z nl=1 -->


The **SwipeRefresherV2** component is used for content loading, which refers to obtaining and loading content. It is commonly used to display pull-to-refresh content.

This component is implemented based on [state management V2](../../../ui/state-management/arkts-state-management-overview.md#state-management-v2). Compared with [state management V1](../../../ui/state-management/arkts-state-management-overview.md#state-management-v1), state management V2 delivers enhanced capabilities for deep observation and management of data objects, and is no longer limited to the component level. With state management V2, you can more flexibly control the data and state of content loading through this component, achieving more efficient UI refresh.

> **NOTE**
>
> - The APIs of this module can be used only in the stage model.
>
> - If [universal attributes](ts-component-general-attributes.md) or [universal events](ts-component-general-events.md) are set for **SwipeRefresherV2**, the compilation toolchain will generate an additional node **\_\_Common\_\_** and mount the universal attributes or universal events on **\_\_Common\_\_**, rather than directly applying them to **SwipeRefresherV2** itself. This may cause the set universal attributes or universal events to fail to take effect or behave unexpectedly. Therefore, it is not recommended to set universal attributes and universal events on **SwipeRefresherV2**.

**Since:** 26.0.0

## Modules to Import

```ts
import { SwipeRefresherV2 } from '@kit.ArkUI';
```

## Child Components

Not supported

## SwipeRefresherV2

SwipeRefresherV2({content?: ResourceStr, isLoading: boolean})

Implements the pull-to-refresh feature. When the user pulls down the page, a content loading operation is triggered, that is, new content is obtained from the data source and dynamically displayed on the UI.

**Since:** 26.0.0

**Decorator:** @ComponentV2

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.0.

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences:** The actual device types supported by this API (phone, PC/2-in-1 device, tablet, and TV) are fewer than those supported by its system capability (phone, PC/2-in-1 device, tablet, TV, and wearable). Due to hardware capability restrictions, calling this API on wearables results in a runtime exception indicating that the API is undefined.

| Name | Type | Mandatory | Decorator | Description |
| -------- | -------- | -------- | -------- |----------|
| content | [ResourceStr](ts-types.md#resourcestr) | No | \@Param | Text displayed when content is loading.<br/>Default value: an empty string.<br/>**Note:** If the text is wider than the column, it is truncated. |
| isLoading | boolean | Yes | @Require<br/>@Param | Whether the content is currently being loaded.<br> **true**: The content is being loaded.<br> **false**: The content is not being loaded. |

## Examples

The **SwipeRefresherV2** component is supported since API version 26.0.0. The following example demonstrates different loading effects when the **content** attribute is set to an empty string or a non-empty string, and **isLoading** is set to **true** or **false**.

```ts
import { SwipeRefresherV2 } from '@kit.ArkUI';

@Entry
@ComponentV2
struct Index {
  build(): void {
    Column() {
      SwipeRefresherV2({
        content: 'Loading...',
        isLoading: true
      })
      SwipeRefresherV2({
        content: '',
        isLoading: true
      })
      SwipeRefresherV2({
        content: 'Loading...',
        isLoading: false
      })
    }
  }
}
```

<!--Del--> <!--DelEnd-->