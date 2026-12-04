# Counter属性/事件

```TypeScript
declare class CounterAttribute extends CommonMethod<CounterAttribute>
```

除支持[通用属性](arkts-arkui-common-comp-commonmethod-c.md)外，还支持以下属性。

**继承/实现关系：** CounterAttribute extends CommonMethod&lt;CounterAttribute&gt;

**起始版本：** 7

<!--Device-unnamed-declare class CounterAttribute extends CommonMethod<CounterAttribute>--><!--Device-unnamed-declare class CounterAttribute extends CommonMethod<CounterAttribute>-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## enableDec

```TypeScript
enableDec(value: boolean)
```

设置“减少”按钮的禁用或使能。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-CounterAttribute-enableDec(value: boolean): CounterAttribute--><!--Device-CounterAttribute-enableDec(value: boolean): CounterAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | “减少”按钮禁用或使能。<br>默认值：true，true表示使能“减少”按钮，false表示禁用“减少”按钮。 |

## enableInc

```TypeScript
enableInc(value: boolean)
```

设置“增加”按钮的禁用或使能。

**起始版本：** 10

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

<!--Device-CounterAttribute-enableInc(value: boolean): CounterAttribute--><!--Device-CounterAttribute-enableInc(value: boolean): CounterAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| value | boolean | 是 | “增加”按钮禁用或使能。<br>默认值：true，true表示使能“增加”按钮，false表示禁用“增加”按钮。 |

## onDec

```TypeScript
onDec(event: VoidCallback)
```

监听数值减少事件。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CounterAttribute-onDec(event: VoidCallback): CounterAttribute--><!--Device-CounterAttribute-onDec(event: VoidCallback): CounterAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [function](../../apis-arkts/arkts-apis/arkts-arkts-taskpool-task-c.md) | 是 | Counter 数值减少的回调函数。<br>**适用版本：** 7 - 17 |
| event | [VoidCallback](../arkts-apis/arkts-arkui-voidcallback-t.md) | 是 | Counter 数值减少的回调函数。<br>**适用版本：** 18 |

## onInc

```TypeScript
onInc(event: VoidCallback)
```

监听数值增加事件。

**起始版本：** 7

**原子化服务API：** 从API版本11开始，该接口支持在原子化服务中使用。

**卡片能力：** 从API版本9开始，该接口支持在ArkTS卡片中使用。

<!--Device-CounterAttribute-onInc(event: VoidCallback): CounterAttribute--><!--Device-CounterAttribute-onInc(event: VoidCallback): CounterAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| event | [function](../../apis-arkts/arkts-apis/arkts-arkts-taskpool-task-c.md) | 是 | Counter 数值增加的回调函数。<br>**适用版本：** 7 - 17 |
| event | [VoidCallback](../arkts-apis/arkts-arkui-voidcallback-t.md) | 是 | Counter 数值增加的回调函数。<br>**适用版本：** 18 |
