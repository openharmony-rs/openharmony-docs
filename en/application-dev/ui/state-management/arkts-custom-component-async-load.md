# Asynchronous Loading of Custom Components
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @shiyu_huang_plus-->
<!--Designer: @shiyu_huang_plus-->
<!--Tester: @TerryTsao-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=de1a0971cbecdc716d4753b29ada3da9d90518f6 translatedAt=2026-11-28T07:00:21.693Z pushedAt=2026-11-30T08:38:42.832Z nl=1 -->

In frame-rate-sensitive scenarios such as page transitions and first-frame rendering, the synchronous build of a custom component with long build time (execution of the [build function](./arkts-create-custom-components.md#build)) occupies the main thread's time within a frame, causing frame drops and stuttering. Asynchronous loading of custom components ([enableAsyncLoad](../../reference/apis-arkui/js-apis-stateManagement.md#enableasyncload)) defers the build of the component's actual content from the first render frame to the subsequent idle period, so that the rest of the page renders normally and the transition is smoother. Before loading completes, a placeholder component can be displayed; if loading is not completed within the timeout, the framework provides a fallback through forced loading.

Before reading this document, it is recommended that you first read [Creating a Custom Component](./arkts-create-custom-components.md) and [Custom Component Lifecycle (Recommended)](./arkts-custom-components-new-lifecycle.md). When configuring a placeholder component, you must first understand [\@ohos.arkui.placeholderRegister (scroll placeholder registration)](../../reference/apis-arkui/arkts-apis-placeholderregister.md).

>**NOTE**
>
> The asynchronous loading of custom components is supported since API version 26.1.0.
>
> Since API version 26.1.0, it is supported in atomic services.

## Overview

Custom components are loaded synchronously by default: after a component is created, its [build function](./arkts-create-custom-components.md#build) is executed in the first render frame, and the actual content is built and presented in the same frame as the rest of the page. When the build function takes a long time (for example, due to deep nesting or a large number of child components), it consumes the render budget within a frame, causing frame drops in scenarios such as page transitions.

After asynchronous loading is enabled, the build of the component's actual content is deferred, and it works as follows:

- **Not built in the first frame**: The build function of this component is not executed in the first render frame, and the rest of the page renders normally. The component position displays a placeholder component (when one is configured and can be found) or displays no content.
- **Idle chunked build**: The actual content is built in the idle period (IDLE) of subsequent frames, executed in chunks with the remaining time of a frame as the budget, without occupying the render budget within a frame. When the page remains idle, the framework automatically schedules subsequent idle periods until the build completes.
- **Timeout forced fallback**: When the build is still not completed after the timeout threshold (1000 ms by default), the framework forcibly loads the component in subsequent frames (the number of components forcibly loaded in a single frame is capped), ensuring that the component is eventually presented.
- **Automatic replacement**: After loading completes, the placeholder component is automatically replaced with the actual content, and the framework automatically triggers a render update without developer intervention.

## Basic Concepts

**Asynchronous loading**: A loading mode in which the build of the component's actual content is deferred until the idle period after the first render frame. After it is enabled, the timing of the component lifecycle callbacks is deferred accordingly (see [Constraints](#constraints)).

**Placeholder component**: A temporary component displayed during asynchronous loading, configured through [PlaceholderOptions](../../reference/apis-arkui/arkts-apis-placeholderregister.md#placeholderoptions): `id` points to a placeholder template registered through [getPlaceholderRegister()](../../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getplaceholderregister), and `size` is the recommended layout size (the numeric unit is vp; the closer it is to the actual content size, the smaller the visual jump when replaced). When no placeholder is configured, no content is displayed at the component position before loading completes.

**Timeout forced loading**: A fallback mechanism in which components that are still not loaded after the timeout threshold expires are forcibly loaded by the framework in subsequent frames. When `timeout` is a positive number (1000 ms by default), the framework waits for idle to complete within the threshold and forcibly loads after expiration; `0` means no waiting; a negative number (including positive/negative infinity) means it never times out. For the value semantics, see [CustomComponentAsyncLoadOptions](../../reference/apis-arkui/js-apis-stateManagement.md#customcomponentasyncloadoptions).

## Available APIs

| API | Description |
| ---- | ---- |
| [enableAsyncLoad](../../reference/apis-arkui/js-apis-stateManagement.md#enableasyncload)(options?: [CustomComponentAsyncLoadOptions](../../reference/apis-arkui/js-apis-stateManagement.md#customcomponentasyncloadoptions)): void | Sets the current custom component to asynchronous loading. When `options` is not passed, no placeholder component is displayed before loading completes, and the timeout threshold takes the default value of 1000 ms. |

The value semantics of the configuration items **placeholder** (placeholder component) and **timeout** (timeout threshold) are declared in [CustomComponentAsyncLoadOptions](../../reference/apis-arkui/js-apis-stateManagement.md#customcomponentasyncloadoptions).

## Constraints

- **Call timing and scope**: The call takes effect only during the component construction phase, that is, within the function decorated by [\@ComponentInit](../../reference/apis-arkui/arkui-ts/ts-custom-component-new-lifecycle.md#componentinit) (executed at the end of the component constructor). It takes effect only on the current custom component instance; components that do not call `enableAsyncLoad` retain the existing synchronous loading behavior.
- **Invalid when called outside the construction phase**: When called at other timings (including [aboutToAppear](../../reference/apis-arkui/arkui-ts/ts-custom-component-new-lifecycle.md#abouttoappear), during `build` execution, and after the component is displayed), there is no asynchronous effect: the call returns normally, does not throw an exception, and produces no observable failure signal such as an error log; the component finishes loading and is displayed in the existing synchronous mode.
- **Takes effect only the first time**: Repeated calls to `enableAsyncLoad` on the same component are invalid; only the first call takes effect. Repeated calls record a maintenance warning log (observable in hilog).
- **Nesting rules**: For child components created during the asynchronous build of an ancestor custom component, the `enableAsyncLoad` call does not take effect — the child components are built synchronously with the parent component, and the parent component's asynchronous loading budget and timeout fallback already cover their build.
- **Placeholder template requirements**: The placeholder template must first be registered through [getPlaceholderRegister()](../../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getplaceholderregister), and the builder must be a global, parameterless, read-only static rendering [\@Builder](./arkts-builder.md)({ isPlaceholder: true }) function (it must not access reactive state or register gestures/animations/callbacks; animation components such as LoadingProgress cannot be used in a placeholder template). For the restricted Builder requirements, see [\@ohos.arkui.placeholderRegister (scroll placeholder registration)](../../reference/apis-arkui/arkts-apis-placeholderregister.md). The placeholder template registry is isolated by UI instance, and the registration result is not visible to other UI instances.
- **Lifecycle timing changes**: After asynchronous loading is enabled, aboutToAppear/[\@ComponentAppear](../../reference/apis-arkui/arkui-ts/ts-custom-component-new-lifecycle.md#componentappear) is not triggered in the first render frame but is deferred to the frame where the actual content is built (triggered before the content build within that frame). The trigger timing and order of [\@ComponentBuilt](../../reference/apis-arkui/arkui-ts/ts-custom-component-new-lifecycle.md#componentbuilt), [onDidBuild](../../reference/apis-arkui/arkui-ts/ts-custom-component-new-lifecycle.md#ondidbuild), and [onWillApplyTheme](../../reference/apis-arkui/arkui-ts/ts-custom-component-lifecycle.md#onwillapplytheme12) are: onWillApplyTheme → \@ComponentBuilt → onDidBuild (onWillApplyTheme is triggered before the content build, and the latter two are triggered in sequence after the build completes, consistent with the synchronous loading scenario). Each callback is still triggered exactly once.
- **Measurement callbacks**: [onMeasureSize](../../reference/apis-arkui/arkui-ts/ts-custom-component-layout.md#onmeasuresize10)/[onPlaceChildren](../../reference/apis-arkui/arkui-ts/ts-custom-component-layout.md#onplacechildren10) are triggered for the first time after loading completes, and are not triggered during the placeholder period. The placeholder subtree is not exposed as a LayoutChild.
- **Failure handling**: The current version does not handle asynchronous loading failure scenarios, which are covered by the timeout forced loading mechanism.

## Use Cases

### Avoiding Heavy Components Blocking the First Frame During Page Transitions

After asynchronous loading is enabled for a custom component with long build time, the first render frame of the page builds only the rest of the page, and the component content is completed in the subsequent idle period, so the transition does not drop frames.

<!-- @[AsyncLoadBasic](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/AsyncLoad/entry/src/main/ets/pages/AsyncLoadBasic.ets) -->

```ts
import { UIUtils, ComponentInit } from '@kit.ArkUI';

// Custom component with long build time
@ComponentV2
struct HeavyComponent {
  @ComponentInit
  init() {
    // The call takes effect only during the construction phase: the component enters asynchronous loading, and the actual content is not built in the first render frame.
    UIUtils.getCustomComponentContext(this).enableAsyncLoad();
  }

  build() {
    // build is deferred to the subsequent idle period and executed in chunks.
    Column() {
      Text('Actual content')
        .fontSize(24)
      // ...more time-consuming content to build
    }
  }
}

@Entry
@ComponentV2
struct Index {
  build() {
    Column() {
      Text('The rest of the page content is presented normally in the first render frame')
      HeavyComponent()
    }
  }
}
```

### Configuring a Placeholder Component to Reduce Visual Blank Before Loading Completes

When no placeholder is configured, no content is displayed at the component position before asynchronous loading completes. After a placeholder component is configured, a placeholder (such as static rendering content like a loading indicator or skeleton style) is displayed during loading, and it is automatically replaced with the actual content after loading completes.

<!-- @[AsyncLoadPlaceholder](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/AsyncLoad/entry/src/main/ets/pages/AsyncLoadPlaceholder.ets) -->

```ts
import { UIUtils, ComponentInit } from '@kit.ArkUI';

// The placeholder template must be a global, parameterless, read-only static rendering restricted Builder:
// It can contain only static rendering content, and must not access reactive state or register gestures/animations/callbacks.
// Animation components (such as LoadingProgress) are unavailable, and templates that violate the constraints cannot be registered successfully.
@Builder({ isPlaceholder: true })
function HeavyPlaceholder() {
  Column() {
    Text('Loading...')
      .fontSize(14)
      .fontColor(0x999999)
  }
  .width('100%')
  .height(120)
  .justifyContent(FlexAlign.Center)
}

@ComponentV2
struct HeavyComponent {
  @ComponentInit
  init() {
    // The placeholder id must be consistent with the registered template id; size is the recommended placeholder size, and the numeric unit is vp.
    // The closer it is to the actual content size, the smaller the visual jump when the placeholder is replaced with the actual content.
    UIUtils.getCustomComponentContext(this).enableAsyncLoad({
      placeholder: {
        id: 'heavyPlaceholder',
        size: { height: 120 }
      }
    });
  }

  build() {
    Column() {
      Text('Actual content')
        .fontSize(24)
    }
    .width('100%')
    .height(120)
    .justifyContent(FlexAlign.Center)
  }
}

@Entry
@ComponentV2
struct Index {
  aboutToAppear() {
    // Register the placeholder template first (the registry is obtained through getPlaceholderRegister and is isolated by UI instance).
    this.getUIContext().getPlaceholderRegister()
      .register('heavyPlaceholder', wrapBuilder(HeavyPlaceholder));
  }

  aboutToDisappear() {
    this.getUIContext().getPlaceholderRegister().unregister('heavyPlaceholder');
  }

  build() {
    Column() {
      Text('The rest of the page content is presented normally in the first render frame')
      HeavyComponent()
    }
  }
}
```

### Choosing a Timeout Strategy Based on Content Characteristics

The timeout threshold determines the balance between "waiting for idle" and "forced completion", and should be chosen based on the component content characteristics. The timeout timing starts from when asynchronous loading takes effect (the component registers asynchronous loading in the first render frame) and ends when the actual content build completes:

- **Default 1000 ms**: Suitable for most scenarios, balancing transition smoothness and presentation timeliness.
- **Smaller positive value**: For components with light content that need to be presented stably as soon as possible, the value can be reduced appropriately.
- **0**: Do not wait for idle; the component is forcibly loaded in subsequent frames — suitable for scenarios where the content is light but the presentation timing is sensitive. In this case, the main benefit of asynchronous loading is avoiding the first render frame.
- **Negative number (including positive/negative infinity)**: Never times out, continuously waiting for idle to complete — suitable for time-consuming content that is presented over a long loading period (such as a skeleton screen) together with a placeholder component. The waiting continues until loading completes or the component is destroyed (for example, when the user leaves the page): if it is still not completed at the time of destruction, the framework cancels the subsequent build and cleans up the state, and no longer continues loading, leaving no residual display.

<!-- @[AsyncLoadTimeout](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/AsyncLoad/entry/src/main/ets/pages/AsyncLoadTimeout.ets) -->

```ts
import { UIUtils, ComponentInit } from '@kit.ArkUI';

@ComponentV2
struct HeavyComponent {
  @ComponentInit
  init() {
    // 3-second fallback: wait for idle chunked build within 3 seconds, and forcibly load after expiration.
    UIUtils.getCustomComponentContext(this).enableAsyncLoad({ timeout: 3000 });
    // No waiting: the component is forcibly loaded in subsequent frames.
    // UIUtils.getCustomComponentContext(this).enableAsyncLoad({ timeout: 0 });
    // Never times out: continuously wait for idle to complete, presented together with the placeholder component.
    // UIUtils.getCustomComponentContext(this).enableAsyncLoad({ timeout: -1 });
  }

  build() {
    Text('Actual content')
  }
}

@Entry
@ComponentV2
struct Index {
  build() {
    Column() {
      HeavyComponent()
    }
  }
}
```

<!--no_check-->