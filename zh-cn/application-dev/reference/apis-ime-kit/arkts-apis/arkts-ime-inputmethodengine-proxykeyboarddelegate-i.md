# ProxyKeyboardDelegate

```TypeScript
interface ProxyKeyboardDelegate
```

在以下API示例中，您必须首先使用[getProxyKeyboardDelegate](arkts-ime-inputmethodengine-getproxykeyboarddelegate-f.md)获取一个**ProxyKeyboardDelegate**实例，然后使用获取到的实例调用接口。

**起始版本：** 26.1.0

<!--Device-inputMethodEngine-interface ProxyKeyboardDelegate--><!--Device-inputMethodEngine-interface ProxyKeyboardDelegate-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

## 导入模块

```TypeScript
import { inputMethodEngine } from '@kit.IMEKit';
```

## offCursorContextChange

```TypeScript
offCursorContextChange(callback?: CursorContextChangeCallback): void
```

取消订阅游标上下文更改。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyKeyboardDelegate-offCursorContextChange(callback?: CursorContextChangeCallback): void--><!--Device-ProxyKeyboardDelegate-offCursorContextChange(callback?: CursorContextChangeCallback): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [CursorContextChangeCallback](arkts-ime-inputmethodengine-cursorcontextchangecallback-t.md) | 否 | 可选，当游标信息时调用的回调改变。 |

## offEditorAttributeChanged

```TypeScript
offEditorAttributeChanged(callback?: Callback<EditorAttribute>): void
```

取消订阅输入文本属性更改。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyKeyboardDelegate-offEditorAttributeChanged(callback?: Callback<EditorAttribute>): void--><!--Device-ProxyKeyboardDelegate-offEditorAttributeChanged(callback?: Callback<EditorAttribute>): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[EditorAttribute](arkts-ime-inputmethodengine-editorattribute-i.md)&gt; | 否 | 可选，当编辑器的属性更改时调用的回调。 |

## offKeyEvent

```TypeScript
offKeyEvent(callback?: InputKeyEventCallback): void
```

取消订阅关键事件。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyKeyboardDelegate-offKeyEvent(callback?: InputKeyEventCallback): void--><!--Device-ProxyKeyboardDelegate-offKeyEvent(callback?: InputKeyEventCallback): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [InputKeyEventCallback](arkts-ime-inputmethodengine-inputkeyeventcallback-t.md) | 否 | 可选，当关键事件发生时调用的回调。 |

## offSelectionChange

```TypeScript
offSelectionChange(callback?: SelectionChangeCallback): void
```

取消订阅选择更改。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyKeyboardDelegate-offSelectionChange(callback?: SelectionChangeCallback): void--><!--Device-ProxyKeyboardDelegate-offSelectionChange(callback?: SelectionChangeCallback): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [SelectionChangeCallback](arkts-ime-inputmethodengine-selectionchangecallback-t.md) | 否 | 可选，当文本选择更改时调用的回调。 |

## offTextChange

```TypeScript
offTextChange(callback?: Callback<string>): void
```

取消订阅文本更改。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyKeyboardDelegate-offTextChange(callback?: Callback<string>): void--><!--Device-ProxyKeyboardDelegate-offTextChange(callback?: Callback<string>): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;string&gt; | 否 | 可选，当文本更改时调用的回调。 |

## onCursorContextChange

```TypeScript
onCursorContextChange(callback: CursorContextChangeCallback): void
```

订阅游标上下文更改。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyKeyboardDelegate-onCursorContextChange(callback: CursorContextChangeCallback): void--><!--Device-ProxyKeyboardDelegate-onCursorContextChange(callback: CursorContextChangeCallback): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [CursorContextChangeCallback](arkts-ime-inputmethodengine-cursorcontextchangecallback-t.md) | 是 | 当游标信息发生变化时调用的回调。 |

## onEditorAttributeChanged

```TypeScript
onEditorAttributeChanged(callback: Callback<EditorAttribute>): void
```

订阅输入文本属性更改。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyKeyboardDelegate-onEditorAttributeChanged(callback: Callback<EditorAttribute>): void--><!--Device-ProxyKeyboardDelegate-onEditorAttributeChanged(callback: Callback<EditorAttribute>): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;[EditorAttribute](arkts-ime-inputmethodengine-editorattribute-i.md)&gt; | 是 | 编辑器属性更改时调用的回调。 |

## onKeyEvent

```TypeScript
onKeyEvent(callback: InputKeyEventCallback): void
```

订阅关键事件。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyKeyboardDelegate-onKeyEvent(callback: InputKeyEventCallback): void--><!--Device-ProxyKeyboardDelegate-onKeyEvent(callback: InputKeyEventCallback): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [InputKeyEventCallback](arkts-ime-inputmethodengine-inputkeyeventcallback-t.md) | 是 | 当关键事件发生时调用的回调。如果key是事件订阅者处理的，那么回调应该是return true，否则返回false。 |

## onSelectionChange

```TypeScript
onSelectionChange(callback: SelectionChangeCallback): void
```

订阅选择更改。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyKeyboardDelegate-onSelectionChange(callback: SelectionChangeCallback): void--><!--Device-ProxyKeyboardDelegate-onSelectionChange(callback: SelectionChangeCallback): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [SelectionChangeCallback](arkts-ime-inputmethodengine-selectionchangecallback-t.md) | 是 | 文本选择更改时调用的回调。 |

## onTextChange

```TypeScript
onTextChange(callback: Callback<string>): void
```

订阅文本更改。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyKeyboardDelegate-onTextChange(callback: Callback<string>): void--><!--Device-ProxyKeyboardDelegate-onTextChange(callback: Callback<string>): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;string&gt; | 是 | 文本更改时调用的回调。 |
