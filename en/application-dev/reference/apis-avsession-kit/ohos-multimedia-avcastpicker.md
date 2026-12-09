# @ohos.multimedia.avCastPicker (AVCastPicker)
<!--Kit: AVSession Kit-->
<!--Subsystem: Multimedia-->
<!--Owner: @gcw_7KSyM10J; @devil_red-->
<!--Designer: @gcw_7KSyM10J-->
<!--Tester: @chenmingxi1_huawei-->
<!--Adviser: @w_Machine_cc-->
<!-- md-trans-meta sourceCommit=bfa7b06f51711f609e34fec6399c10b909c2ba85 translatedAt=2026-12-03T10:48:31.673Z pushedAt=2026-12-04T02:11:19.059Z nl=1 -->

The module provides the **AVCastPicker** component, which offers a unified entry for device discovery and connection.

> **NOTE**
>
> - The initial APIs of this module are supported since API version 10. Newly added APIs will be marked with a superscript to indicate their earliest API version.
> - The Preview in DevEco Studio does not support actual casting. To see the real effect, test on a real device.<!--Del-->
> - This component can only be used from the device selection screen, which needs to be implemented by OEM vendors.<!--DelEnd-->
> - This module is available to wearables since API version 26.0.0.

## Modules to Import

```js
import { AVCastPicker } from '@kit.AVSessionKit';
```

## Properties

The [universal properties](../apis-arkui/arkui-ts/ts-component-general-attributes.md) are supported.

## AVCastPicker

```ts
AVCastPicker({
  normalColor?: Color | number | string;
  activeColor?: Color | number | string;
  pickerStyle?: AVCastPickerStyle;
  colorMode?: AVCastPickerColorMode;
  sessionType?: string;
  customPicker?: CustomBuilder;
  onStateChange?: (state: AVCastPickerState) => void;
  isIndependent?: boolean;
})
```

Implements an **AVCastPicker** component, which can be used to cast audio and video onto other devices.

This component is a custom component. Some basic knowledge of [@Component](../../ui/state-management/arkts-create-custom-components.md#component) will be helpful in using the component.

**Decorator**: [@Component](../../ui/state-management/arkts-create-custom-components.md)

**System capability**: SystemCapability.Multimedia.AVSession.AVCast

| Name| Type| Mandatory| Decorator| Description|
| -------- | -------- | -------- | -------- | -------- |
| normalColor<sup>11+</sup> | Color \| number \| string | No | @Prop | Color of the cast component in the normal state.<br>If this parameter is not set, the color configured for **colorMode** is used. <br>**Atomic service API:** Since API version 12, this API is supported in atomic services. |
| activeColor<sup>11+</sup> | Color \| number \| string | No | @Prop | Color of the cast component when the device is successfully connected.<br>If **activeColor** is not set and **normalColor** is set, the color of **normalColor** is used; if neither of them is set, the color configured for **colorMode** is used. <br>**Atomic service API:** Since API version 12, this API is supported in atomic services. |
| pickerStyle<sup>12+</sup> | [AVCastPickerStyle](js-apis-avCastPickerParam.md#avcastpickerstyle12) | No | @Prop | Cast style.<br>- **STYLE_PANEL**: displays the cast component in panel style.<br>- **STYLE_MENU**: displays the cast component in menu style.<br>- When **sessionType** is **audio** or **video**, the default value is **STYLE_PANEL**.<br>- When **sessionType** is **voice_call** or **video_call**, the default value is **STYLE_MENU**, and it cannot be changed to **STYLE_PANEL**.<br>**Atomic service API:** Since API version 12, this API is supported in atomic services. |
| colorMode<sup>12+</sup> | [AVCastPickerColorMode](js-apis-avCastPickerParam.md#avcastpickercolormode12) | No |  @Prop | Display mode. The default value is **AUTO**.<br>- When **colorMode** is set to **AUTO**, the default color value of the system dark/light mode is used.<br>- When **colorMode** is set to **DARK** or **LIGHT**, the system preset color value of the corresponding mode is used.<br>**Atomic service API:** Since API version 12, this API is supported in atomic services. |
| sessionType<sup>12+</sup> | string | No| @Prop | Session type. For valid values, see [AVSessionType](arkts-apis-avsession-t.md#avsessiontype10). The default value is the **AVSessionType** created by the current application.<br>**Atomic service API:** Since API version 12, this API is supported in atomic services. |
| customPicker<sup>12+</sup> | [CustomBuilder](../apis-arkui/arkui-ts/ts-types.md#custombuilder8) | No | @Prop | Custom style. You are advised to use a custom component style, which can effectively improve the component display speed.<br>**Atomic service API:** Since API version 12, this API is supported in atomic services. |
| onStateChange<sup>11+</sup> | (state: [AVCastPickerState](js-apis-avCastPickerParam.md#avcastpickerstate)) => void | No | - | Callback for the cast state change. It is triggered when the state of the cast component changes. When **state** is **STATE_APPEARING**, the component starts to display; when **state** is **STATE_DISAPPEARING**, the component finishes display.<br>**Atomic service API:** Since API version 12, this API is supported in atomic services. |
| isIndependent | boolean | No | @Prop | Whether the cast component runs in an independent process. The default value is **true**, which means that if this attribute is not set, each **AVCastPicker** component on the page runs in its own independent process; when this parameter is set to **false**, multiple components share a process. <br>**Since:** 26.1.0 <br>**Atomic service API:** Since API version 26.1.0, this API is supported in atomic services.<br>**Model restriction:** This API can be used only in the stage model. |
## Events

The [universal events](../apis-arkui/arkui-ts/ts-component-general-events.md) are supported.

## Example

The following is an example of using **AVCastPicker**:
<!--RP1--><!--RP1End-->

```ts
import { AVCastPickerState, AVCastPicker } from '@kit.AVSessionKit';

@Entry
@Component
struct Index {

  @State pickerImage: ResourceStr = $r('app.media.castPicker'); // Custom resources.

  private onStateChange(state: AVCastPickerState) {
    if (state == AVCastPickerState.STATE_APPEARING) {
      console.info('The picker starts showing.');
    } else if (state == AVCastPickerState.STATE_DISAPPEARING) {
      console.info('The picker finishes presenting.');
    }
  }

  @Builder
  customPickerBuilder() {
    Image(this.pickerImage)
      .width('100%')
      .height('100%')
      .fillColor(Color.Black)
  }

  build() {
    Row() {
      Column() {
        AVCastPicker({
          normalColor: Color.Red,
          customPicker: () => this.customPickerBuilder(),
          onStateChange: this.onStateChange
        })
          .width('40vp')
          .height('40vp')
          .border({ width: 1, color: Color.Red })
      }.height('50%')
    }.width('50%')
  }
}
```
