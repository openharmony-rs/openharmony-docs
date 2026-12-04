# injectTextWithWindowId

## 导入模块

```TypeScript
import { inputMethod } from '@kit.IMEKit';
```

## injectTextWithWindowId

```TypeScript
function injectTextWithWindowId(windowId: number, text: string): Promise<void>
```

将文本注入到指定窗口所属应用程序的当前焦点编辑框中。使用promise异步回调。<br> <br>  
> **注意** <br>
> <br>
> 此接口仅在PC设备上支持。<br>
> <br>
> 当目标窗口所在应用进程存在多个窗口时，若目标窗口为焦点窗口且该应用已与输入法绑定，仍可成功注入。

**起始版本：** 26.1.0

**需要权限：** ohos.permission.OPERATE_TEXT_ACROSS_APPLICATION or ohos.permission.CONTROL_DEVICE

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-inputMethod-function injectTextWithWindowId(windowId: int, text: string): Promise<void>--><!--Device-inputMethod-function injectTextWithWindowId(windowId: int, text: string): Promise<void>-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| windowId | number | 是 | 被注入文本的目标窗口id。取值范围为大于等于0的整数。<br>窗口ID不合法时，返回错误码401。<br>窗口ID合法但窗口不存在时，返回错误码12800030. <br>窗口ID合法且存在，但所在应用进程存在多个窗口时，返回错误码12800031. |
| text | string | 是 | 要注入的文本。UTF-8编码后长度范围为[0,512]字节。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt;&gt; | Promise对象，无返回结果。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [201](../../errorcode-universal.md#201-api权限校验失败) | permission verification failed. The application does not have the permission required to call the API. |
| [801](../../errorcode-universal.md#801-api功能在部分设备不支持) | Capability not supported. Possible causes: <br>1.The hardware does not support the capability. <br>2.The chip does not support the capability. <br>3.A dependent service feature is not supported. |
| [12800003](../errorcode-inputmethod-framework.md#12800003-客户端应用异常) | input method client error. Possible causes: 1.the edit box is not focused. 2.no edit box is bound to current input method application. 3.ipc failed due to the large amount of data transferred or other reasons. |
| [12800008](../errorcode-inputmethod-framework.md#12800008-输入法管理服务异常) | input method manager service error. Possible cause: a system error, such as null pointer, IPC exception. |
| [12800016](../errorcode-inputmethod-framework.md#12800016-输入法客户端未处于编辑状态) | input method client is not editable. |
| 12800030 | the specified window does not exist. |
| 12800031 | the specified window does not support this operation. Possible cause: Multiple windows exist in the same application process. |
