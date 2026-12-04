# registerInAppProxyIme

## 导入模块

```TypeScript
import { inputMethodEngine } from '@kit.IMEKit';
```

## registerInAppProxyIme

```TypeScript
function registerInAppProxyIme(options?: RegisterOptions): Promise<void>
```

注册代理输入法。当同进程内的编辑框获焦、触发输入法绑定，且匹配**RegisterOptions**中指定的选项时，该代理输入法激活。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-inputMethodEngine-function registerInAppProxyIme(options?: RegisterOptions): Promise<void>--><!--Device-inputMethodEngine-function registerInAppProxyIme(options?: RegisterOptions): Promise<void>-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [RegisterOptions](arkts-ime-inputmethodengine-registeroptions-i.md) | 否 | 注册代理输入方法的选项。如果未指定，则代理所有编辑框模式。如果再次调用并传入不同的选项，新选项将生效（后设置的覆盖先设置的）。<br>默认值：缺省行为：代理所有编辑框。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | 返回无值的 Promise |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [12800027](../errorcode-inputmethod-framework.md#12800027-调用者不是获焦应用) | The caller is not a focused application. |
| [12800028](../errorcode-inputmethod-framework.md#12800028-输入法extension不允许调用) | The input method extension is not allowed. |
