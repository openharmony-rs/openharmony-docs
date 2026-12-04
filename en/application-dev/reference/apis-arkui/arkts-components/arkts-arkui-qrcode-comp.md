# QRCode

The **QRCode** component is used to display a single QR code. It supports customizing the QR code color, background color, and content opacity, and is suitable for scenarios where a QR code needs to be displayed for scanning to obtain string information.

> **NOTE:** 
> 
> - The pixel count of the **QRCode** component is related to its content. If the component size is too small, the content may not be displayed. In this case, adjust the component size appropriately.
> 

## Child Components

Not supported.

## QRCode

```TypeScript
QRCode(value: ResourceStr)
```

Creates a **QRCode** component. The displayed QR code can be scanned to obtain the encoded string information.

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-QRCodeInterface-(value: ResourceStr): QRCodeAttribute--><!--Device-QRCodeInterface-(value: ResourceStr): QRCodeAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | [ResourceStr](../arkts-apis/arkts-arkui-resourcestr-t.md) | Yes | QR code content string. It supports a maximum of 512 characters. If the limit is exceeded, only the first 512 characters are used. <br>Since API version 20, the Resource type is supported. <br>**Note:** <br>Setting it to null has the same effect as setting it to the string "null"; setting it to undefined has the same effect as setting it to the string "undefined"; passing an empty string generates an invalid QR code. |

## Summary

### Classes

| Name | Description |
| --- | --- |
| [QRCodeAttribute](arkts-arkui-qrcode-comp-attribute.md#qrcodeattribute) | In addition to the [universal attributes](arkts-arkui-common-comp.md), the following attributes are supported. |
