# unregisterInAppProxyIme

## 导入模块

```TypeScript
import { inputMethodEngine } from '@kit.IMEKit';
```

## unregisterInAppProxyIme

```TypeScript
function unregisterInAppProxyIme(): Promise<void>
```

取消由 [registerInAppProxyIme](arkts-ime-inputmethodengine-registerinappproxyime-f.md) 注册的代理输入法。此 API 具有幂等性：即使未注册任何代理，它也会返回成功。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-inputMethodEngine-function unregisterInAppProxyIme(): Promise<void>--><!--Device-inputMethodEngine-function unregisterInAppProxyIme(): Promise<void>-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**返回值：**

| 类型 | 说明 |
| --- | --- |
| Promise&lt;void&gt; | 返回无值的 Promise。 |
