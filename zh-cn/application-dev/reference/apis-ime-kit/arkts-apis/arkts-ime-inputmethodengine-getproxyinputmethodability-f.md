# getProxyInputMethodAbility

## 导入模块

```TypeScript
import { inputMethodEngine } from '@kit.IMEKit';
```

## getProxyInputMethodAbility

```TypeScript
function getProxyInputMethodAbility(): ProxyInputMethodAbility | null
```

获取一个[ProxyInputMethodAbility](arkts-ime-inputmethodengine-proxyinputmethodability-i.md)实例。调用者不能是输入法扩展；<br> <br>作为代理输入法的调用者可以使用获得的实例订阅输入开始事件等。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-inputMethodEngine-function getProxyInputMethodAbility(): ProxyInputMethodAbility | null--><!--Device-inputMethodEngine-function getProxyInputMethodAbility(): ProxyInputMethodAbility | null-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ProxyInputMethodAbility](arkts-ime-inputmethodengine-proxyinputmethodability-i.md) &#124; null | **ProxyInputMethodAbility**实例。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [12800028](../errorcode-inputmethod-framework.md#12800028-输入法extension不允许调用) | The input method extension is not allowed. |
