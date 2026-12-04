# ListItemGroup属性/事件

```TypeScript
declare class ListItemGroupAttribute extends CommonMethod<ListItemGroupAttribute>
```

除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性：

**继承/实现关系：** ListItemGroupAttribute extends CommonMethod&lt;ListItemGroupAttribute&gt;

**起始版本：** 9

<!--Device-unnamed-declare class ListItemGroupAttribute extends CommonMethod<ListItemGroupAttribute>--><!--Device-unnamed-declare class ListItemGroupAttribute extends CommonMethod<ListItemGroupAttribute>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## childrenMainSize

```TypeScript
childrenMainSize(value: ChildrenMainSize)
```

设置ListItemGroup组件的子组件在主轴方向的大小信息。

> **说明：** 
> 
> - 当List组件的子组件包含ListItemGroup时，必须同时给List组件和每个ListItemGroup组件设置childrenMainSize属性。ListItemGroup通过该属性提供其子组件在主轴方向的大小信息，用于配合List组件的childrenMainSize属性正常生效。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-ListItemGroupAttribute-childrenMainSize(value: ChildrenMainSize): ListItemGroupAttribute--><!--Device-ListItemGroupAttribute-childrenMainSize(value: ChildrenMainSize): ListItemGroupAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | [ChildrenMainSize](arkts-arkui-common-comp-childrenmainsize-c.md) | 是 | 该对象用来维护子组件在主轴方向的大小信息。 |

## divider

```TypeScript
divider(
    value: ListDividerOptions | null,
  )
```

设置ListItem分割线样式，默认无分割线。

strokeWidth，startMargin和endMargin不支持设置百分比。

ListItem设置[多态样式](arkts-arkui-common-comp-commonmethod-c.md)时，被按压的子组件上下的分割线不绘制。

**起始版本：** 9

**模型约束：** 此接口可在Stage模型和FA模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-ListItemGroupAttribute-divider(    value: ListDividerOptions | null,  ): ListItemGroupAttribute--><!--Device-ListItemGroupAttribute-divider(    value: ListDividerOptions | null,  ): ListItemGroupAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | {strokeWidth: Length; color?: ResourceColor; startMargin?: Length; endMargin?: Length;} &#124; null | 是 | <br>**适用版本：** 9 - 17 |
| value | [ListDividerOptions](arkts-arkui-list-comp-listdivideroptions-i.md) &#124; null | 是 | ListItem分割线样式。<br> 默认值：null<br>**适用版本：** 18 |
