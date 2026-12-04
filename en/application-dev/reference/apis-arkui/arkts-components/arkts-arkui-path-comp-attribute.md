# Path properties/events

```TypeScript
declare class PathAttribute extends CommonShapeMethod<PathAttribute>
```

The [universal attributes](arkts-arkui-common-comp-commonmethod-c.md) and [universal drawing attributes](arkts-arkui-common-comp-commonmethod-c.md) are supported.

**Inheritance/Implementation:** PathAttribute extends CommonShapeMethod&lt;PathAttribute&gt;

**Since:** 7

<!--Device-unnamed-declare class PathAttribute extends CommonShapeMethod<PathAttribute>--><!--Device-unnamed-declare class PathAttribute extends CommonShapeMethod<PathAttribute>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## commands

```TypeScript
commands(value: ResourceStr)
```

Sets the command string that complies with the [SVG Path Syntax](arkts-arkui-path-comp.md), in px. The command string determines the drawing shape and trajectory of the path. This attribute can be dynamically set using [attributeModifier](arkts-arkui-common-comp-commonmethod-c.md#attributemodifier). For details about the pixel unit conversion method, see [Pixel Units](arkts-arkui-common-comp-commonmethod-c.md).

**Since:** 7

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 9.

<!--Device-PathAttribute-commands(value: ResourceStr): PathAttribute--><!--Device-PathAttribute-commands(value: ResourceStr): PathAttribute-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**Parameters:**

| Name | Type | Mandatory | Description |
| --- | --- | --- | --- |
| value | string | Yes | Command string for path drawing. It must comply with the [SVG Path Syntax](arkts-arkui-path-comp.md), in px. <br>Default value: empty string <br>Abnormal values **undefined** and **null** are processed as the default value.<br>**Since:** 7 - 19 |
| value | [ResourceStr](../arkts-apis/arkts-arkui-resourcestr-t.md) | Yes | Command string for path drawing. It must comply with the [SVG Path Syntax](arkts-arkui-path-comp.md), in px. <br>Default value: empty string <br>Abnormal values **undefined** and **null** are processed as the default value.<br>**Since:** 20 |
