# ProxyInputMethodAbility

```TypeScript
interface ProxyInputMethodAbility
```

在以下API示例中，您必须首先使用[getProxyInputMethodAbility](arkts-ime-inputmethodengine-getproxyinputmethodability-f.md)来获取一个**ProxyInputMethodAbility**实例，然后使用获取到的实例调用接口。

**起始版本：** 26.1.0

<!--Device-inputMethodEngine-interface ProxyInputMethodAbility--><!--Device-inputMethodEngine-interface ProxyInputMethodAbility-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

## 导入模块

```TypeScript
import { inputMethodEngine } from '@kit.IMEKit';
```

## offInputStart

```TypeScript
offInputStart(callback?: ProxyInputStartCallback): void
```

取消订阅“inputStart”事件。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyInputMethodAbility-offInputStart(callback?: ProxyInputStartCallback): void--><!--Device-ProxyInputMethodAbility-offInputStart(callback?: ProxyInputStartCallback): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [ProxyInputStartCallback](arkts-ime-inputmethodengine-proxyinputstartcallback-t.md) | 否 | 可选，当编辑框请求代理输入法。 |

## offKeyboardHide

```TypeScript
offKeyboardHide(callback?: Callback<void>): void
```

取消订阅“键盘隐藏”事件。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyInputMethodAbility-offKeyboardHide(callback?: Callback<void>): void--><!--Device-ProxyInputMethodAbility-offKeyboardHide(callback?: Callback<void>): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;void&gt; | 否 | 可选，当代理键盘隐藏时调用的回调。 |

## offKeyboardShow

```TypeScript
offKeyboardShow(callback?: Callback<void>): void
```

取消订阅'键盘显示'事件。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyInputMethodAbility-offKeyboardShow(callback?: Callback<void>): void--><!--Device-ProxyInputMethodAbility-offKeyboardShow(callback?: Callback<void>): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;void&gt; | 否 | 可选，当显示代理键盘时调用的回调。 |

## offUnregister

```TypeScript
offUnregister(callback?: Callback<void>): void
```

取消订阅“unregister”事件。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyInputMethodAbility-offUnregister(callback?: Callback<void>): void--><!--Device-ProxyInputMethodAbility-offUnregister(callback?: Callback<void>): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;void&gt; | 否 | 可选，代理输入法被动注销时调用的回调。 |

## onInputStart

```TypeScript
onInputStart(callback: ProxyInputStartCallback): void
```

订阅“inputStart”事件。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyInputMethodAbility-onInputStart(callback: ProxyInputStartCallback): void--><!--Device-ProxyInputMethodAbility-onInputStart(callback: ProxyInputStartCallback): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [ProxyInputStartCallback](arkts-ime-inputmethodengine-proxyinputstartcallback-t.md) | 是 | 当编辑框请求代理输入时调用的回调方法。 |

## onKeyboardHide

```TypeScript
onKeyboardHide(callback: Callback<void>): void
```

订阅“键盘隐藏”事件。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyInputMethodAbility-onKeyboardHide(callback: Callback<void>): void--><!--Device-ProxyInputMethodAbility-onKeyboardHide(callback: Callback<void>): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;void&gt; | 是 | 隐藏代理键盘时调用的回调。 |

## onKeyboardShow

```TypeScript
onKeyboardShow(callback: Callback<void>): void
```

订阅'键盘显示'事件。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyInputMethodAbility-onKeyboardShow(callback: Callback<void>): void--><!--Device-ProxyInputMethodAbility-onKeyboardShow(callback: Callback<void>): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;void&gt; | 是 | 显示代理键盘时调用的回调。 |

## onUnregister

```TypeScript
onUnregister(callback: Callback<void>): void
```

订阅“unregister”事件。当框架被动地取消注册代理输入法（例如，当超过注册限制时）。收到此回调后，如果应用当前处于焦点状态，需要继续使用代理输入法，它应该立即再次调用registerInAppProxyIme；如果没有聚焦，它应该在重新获得聚焦时重新注册。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyInputMethodAbility-onUnregister(callback: Callback<void>): void--><!--Device-ProxyInputMethodAbility-onUnregister(callback: Callback<void>): void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| callback | [Callback](../../apis-basic-services-kit/arkts-apis/arkts-basicservices-base-callback-i.md)&lt;void&gt; | 是 | 代理输入法被动注销时调用的回调。 |
