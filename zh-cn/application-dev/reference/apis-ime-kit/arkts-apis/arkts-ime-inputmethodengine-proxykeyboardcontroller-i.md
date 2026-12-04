# ProxyKeyboardController

```TypeScript
interface ProxyKeyboardController
```

您必须首先使用[onInputStart](arkts-ime-inputmethodengine-proxyinputmethodability-i.md#oninputstart)获取一个**ProxyKeyboardController**实例，然后使用该实例调用以下接口。

**起始版本：** 26.1.0

<!--Device-inputMethodEngine-interface ProxyKeyboardController--><!--Device-inputMethodEngine-interface ProxyKeyboardController-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

## 导入模块

```TypeScript
import { inputMethodEngine } from '@kit.IMEKit';
```

## hideSelf

```TypeScript
hideSelf(): Promise<void>
```

通知框架自定义键盘已被隐藏。当用户点击上的隐藏按钮时自定义键盘时，应用程序调用此接口通知编辑框自定义键盘已隐藏。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-ProxyKeyboardController-hideSelf(): Promise<void>--><!--Device-ProxyKeyboardController-hideSelf(): Promise<void>-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | 不返回任何值的Promise。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [12800003](../errorcode-inputmethod-framework.md#12800003-客户端应用异常) | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to the proxy input method. 3.ipc failed due to the large amount of data transferred or other reasons. |
