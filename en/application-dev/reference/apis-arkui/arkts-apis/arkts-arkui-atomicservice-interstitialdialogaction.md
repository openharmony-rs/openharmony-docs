# @ohos.atomicservice.InterstitialDialogAction(This section describes the interfaces used by InterstitialDialogAction)

## Child Components

Not supported

## Attributes

The [universal attributes](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) are not supported.

## Events

The [universal events](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md) are not supported.

## Modules to Import

```TypeScript
import { InterstitialDialogAction, IconStyle, TitlePosition, BottomOffset } from '@kit.ArkUI';
```

## Summary

### Classes

| Name | Description |
| --- | --- |
| [InterstitialDialogAction](arkts-arkui-atomicservice-interstitialdialogaction-interstitialdialogaction-c.md) | The **InterstitialDialogAction** component is a dialog box used in atomic services to temporarily display information that requires user attention or actions to be taken while maintaining the current context. Users can trigger corresponding actions by clicking different areas of the dialog box. |

### Interfaces

| Name | Description |
| --- | --- |
| [DialogOptions](arkts-arkui-atomicservice-interstitialdialogaction-dialogoptions-i.md) | Defines the attributes specific to the dialog box and custom click actions for the user. |

### Enums

| Name | Description |
| --- | --- |
| [BottomOffset](arkts-arkui-atomicservice-interstitialdialogaction-bottomoffset-e.md) | Defines the distance between the popup and the bottom in different scenario modes, based on the presence or absence of a menu bar, with the default being the distance when there is no menu bar. |
| [IconStyle](arkts-arkui-atomicservice-interstitialdialogaction-iconstyle-e.md) | Sets the color style of the close button. By default, the close button is set to light color. |
| [TitlePosition](arkts-arkui-atomicservice-interstitialdialogaction-titleposition-e.md) | Defines the vertical position of the title relative to the subtitle in the dialog box. By default, the title is above the subtitle. |
