# getProxyKeyboardDelegate

## 导入模块

```TypeScript
import { inputMethodEngine } from '@kit.IMEKit';
```

## getProxyKeyboardDelegate

```TypeScript
function getProxyKeyboardDelegate(): ProxyKeyboardDelegate | null
```

获取一个[ProxyKeyboardDelegate](arkts-ime-inputmethodengine-proxykeyboarddelegate-i.md)实例。调用者不能是输入法扩展；<br> <br>作为代理输入法的调用者可以使用实例订阅一个物理键盘事件，文本选择改变事件，以及更多。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-inputMethodEngine-function getProxyKeyboardDelegate(): ProxyKeyboardDelegate | null--><!--Device-inputMethodEngine-function getProxyKeyboardDelegate(): ProxyKeyboardDelegate | null-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**返回值：**

| 类型 | 说明 |
| --- | --- |
| [ProxyKeyboardDelegate](arkts-ime-inputmethodengine-proxykeyboarddelegate-i.md) &#124; null | **ProxyKeyboardDelegate**实例。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [12800028](../errorcode-inputmethod-framework.md#12800028-输入法extension不允许调用) | The input method extension is not allowed. |
