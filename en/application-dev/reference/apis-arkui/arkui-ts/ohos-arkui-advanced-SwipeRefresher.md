# SwipeRefresher
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @song-song-song-->
<!--Designer: @fenglinbailu-->
<!--Tester: @ybhou1993-->
<!--Adviser: @Brilliantry_Rui-->
<!-- md-trans-meta sourceCommit=da592bfca4d7f6cca14fde552dddf38596520f69 translatedAt=2026-12-01T02:06:11.724Z pushedAt=2026-12-04T08:49:48.921Z nl=1 -->


The swipe refresher is a component used to obtain and load content, typically with a pull-down gesture.

> **NOTE**
>
> - This component and its child components are supported since API version 10. In later versions, new content is marked with a superscript to indicate the version in which it was initially introduced.
>
> - The interfaces of this module can be used only in the stage model.
>
> - If **SwipeRefresher** sets [common attributes](ts-component-general-attributes.md) or [common events](ts-component-general-events.md), the compilation toolchain additionally generates a node named \_\_Common\_\_ and mounts the common attributes or common events on \_\_Common\_\_ instead of directly applying them to **SwipeRefresher** itself. This may cause the common attributes or common events set by the developer to fail to take effect or behave unexpectedly. Therefore, it is not recommended to set common attributes and common events for **SwipeRefresher**.


## Modules to Import

```ts
import { SwipeRefresher } from '@kit.ArkUI';
```

## Child Components

Not supported

## SwipeRefresher

SwipeRefresher({content?: ResourceStr, isLoading: boolean})

Implements the pull-down refresh function. When a user pulls down the page, it triggers a content loading operation, fetching new content from the data source and dynamically displaying it on the page.

**Decorator**: @Component

**Atomic service API**: This API can be used in atomic services since API version 11.

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Device behavior differences**: On wearables, calling this API results in a runtime exception indicating that the API is undefined. On other devices, the API works correctly.

| Name| Type| Mandatory| Decorator| Description                                                                |
| -------- | -------- | -------- | -------- |--------------------------------------------------------------------|
| content | [ResourceStr](ts-types.md#resourcestr) | No| @Prop | Text displayed when the content is loaded.<br>The default value is an empty string.<br>**NOTE**<br>If the text length exceeds the column width, it will be truncated. The Resource type is supported since API version 20.  |
| isLoading | boolean | Yes | \@Prop | Whether the component is currently loading.<br> **true**: loading.<br> **false**: not loading. |

## Example
This example demonstrates how setting the **content** parameter to empty or non-empty strings and toggling the **isLoading** parameter between **true** and **false** affects the loading effect.
```ts
import { SwipeRefresher } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  build() {
    Column() {
      SwipeRefresher({
        content: 'Loading',
        isLoading: true
      })
      SwipeRefresher({
        content: '',
        isLoading: true
      })
      SwipeRefresher({
        content: 'Loading',
        isLoading: false
      })
    }
  }
}
```

![Snipaste_2023-07-24_11-35-40](figures/Snipaste_2023-07-24_11-35-40.gif)
