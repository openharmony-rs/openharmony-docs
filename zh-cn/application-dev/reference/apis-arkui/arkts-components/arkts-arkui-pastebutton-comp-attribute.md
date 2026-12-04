# PasteButton属性/事件

```TypeScript
declare class PasteButtonAttribute extends SecurityComponentMethod<PasteButtonAttribute>
```

不支持通用属性，仅继承[安全控件通用属性](../arkts-apis/arkts-arkui-securitycomponentmethod-c.md)。

不支持通用事件，仅支持以下事件。

**继承/实现关系：** PasteButtonAttribute extends SecurityComponentMethod&lt;PasteButtonAttribute&gt;

**起始版本：** 10

<!--Device-unnamed-declare class PasteButtonAttribute extends SecurityComponentMethod<PasteButtonAttribute>--><!--Device-unnamed-declare class PasteButtonAttribute extends SecurityComponentMethod<PasteButtonAttribute>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## onClick

```TypeScript
onClick(event: PasteButtonCallback)
```

点击粘贴控件触发该回调，回调返回授权结果。授权成功后应用可临时获取读取剪贴板权限。

> **说明：** 
> 
> 为避免因控件样式不合法而导致授权失败，请开发者先了解安全控件样式的[约束与限制](../../../security/AccessToken/security-component-overview.md#约束与限制)。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-PasteButtonAttribute-onClick(event: PasteButtonCallback): PasteButtonAttribute--><!--Device-PasteButtonAttribute-onClick(event: PasteButtonCallback): PasteButtonAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [function](../../apis-arkts/arkts-apis/arkts-arkts-taskpool-task-c.md) | 是 | 点击事件的回调函数，用于处理粘贴控件点击后的授权结果。<br>从API version 10-17时, 参数类型为 (event: [ClickEvent](arkts-arkui-common-comp-clickevent-i.md), result: [PasteButtonOnClickResult](arkts-arkui-pastebutton-comp-pastebuttononclickresult-e.md)) =&gt; void.<br>**适用版本：** 10 - 17 |
| event | [PasteButtonCallback](arkts-arkui-pastebutton-comp-pastebuttoncallback-t.md) | 是 | 点击事件的回调函数，用于处理粘贴控件点击后的授权结果。<br>从API version 18开始，统一使用[PasteButtonCallback](arkts-arkui-pastebutton-comp-pastebuttoncallback-t.md)，可额外获取error信息。<br>**适用版本：** 18 |
