# PageTransitionEnter

Defines PageTransitionEnter Component.

## PageTransitionEnter

```TypeScript
PageTransitionEnter(value: PageTransitionOptions)
```

Sets the page entrance animation.

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-PageTransitionEnterInterface-(value: PageTransitionOptions): PageTransitionEnterInterface--><!--Device-PageTransitionEnterInterface-(value: PageTransitionOptions): PageTransitionEnterInterface-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [PageTransitionOptions](arkts-arkui-pagetransitionenter-comp-pagetransitionoptions-i.md) | Yes | pageTransition options |

## PageTransitionEnter

```TypeScript
PageTransitionEnter(event: PageTransitionCallback)
```

Invoked on a per-frame basis until the entrance animation is complete, with the **progress** parameter changing from 0 to 1.

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

<!--Device-PageTransitionEnterInterface-onEnter(event: PageTransitionCallback): PageTransitionEnterInterface--><!--Device-PageTransitionEnterInterface-onEnter(event: PageTransitionCallback): PageTransitionEnterInterface-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| event | [PageTransitionCallback](arkts-arkui-pagetransitionenter-comp-pagetransitioncallback-t.md) | Yes | Callback invoked on a per-frame basis until the entrance animation is complete, with the **progress** parameter changing from 0 to 1. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [CommonTransition](arkts-arkui-pagetransitionenter-comp-commontransition-c.md) | Defines the common transition animation for page transitions, which is inherited and used by [PageTransitionEnter](#pagetransitionenter) and [PageTransitionExit](arkts-arkui-pagetransitionenter-comp-con.md#pagetransitionexit). It must be configured in the **pageTransition()** function. Both **slide** and **translate** involve position movement: **slide** is suitable for scenarios that require sliding in and out along a preset direction (left/right/up /down/**START**\/**END)** and is simple to use; **translate** is suitable for scenarios that require a custom translation distance and offers higher flexibility. When **slide** and **translate** are set simultaneously, **slide** takes effect by default. **scale** and **opacity** set the scale and opacity effects respectively, and can be combined with the effects above. |

### Interfaces

| Name | Description |
| --- | --- |
| [PageTransitionExitInterface](arkts-arkui-pagetransitionenter-comp-pagetransitionexitinterface-i.md) | Provide an interface to set transition style when a page exits. |
| [PageTransitionOptions](arkts-arkui-pagetransitionenter-comp-pagetransitionoptions-i.md) | Defines the parameters of the exit/entrance animation. |

### Types

| Name | Description |
| --- | --- |
| [PageTransitionCallback](arkts-arkui-pagetransitionenter-comp-pagetransitioncallback-t.md) | Represents the callback for page transition events. |

### Enums

| Name | Description |
| --- | --- |
| [RouteType](arkts-arkui-pagetransitionenter-comp-routetype-e.md) | Sets the type of page transition. |
| [SlideEffect](arkts-arkui-pagetransitionenter-comp-slideeffect-e.md) | Defines the slide-in and slide-out effects for page transitions. |
