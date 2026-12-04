# ProxyInputStartCallback

```TypeScript
export type ProxyInputStartCallback = (inputClient: ProxyTextInputClient, keyboardController: ProxyKeyboardController) => void
```

为代理输入法提供“inputStart”的回调。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-inputMethodEngine-export type ProxyInputStartCallback = (inputClient: ProxyTextInputClient, keyboardController: ProxyKeyboardController) => void--><!--Device-inputMethodEngine-export type ProxyInputStartCallback = (inputClient: ProxyTextInputClient, keyboardController: ProxyKeyboardController) => void-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| inputClient | [ProxyTextInputClient](arkts-ime-inputmethodengine-proxytextinputclient-i.md) | 是 | 代理文本输入客户端。 |
| keyboardController | [ProxyKeyboardController](arkts-ime-inputmethodengine-proxykeyboardcontroller-i.md) | 是 | 代理键盘控制器。 |
