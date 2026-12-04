# RegisterOptions

```TypeScript
interface RegisterOptions
```

定义代理输入法注册选项。

**起始版本：** 26.1.0

<!--Device-inputMethodEngine-interface RegisterOptions--><!--Device-inputMethodEngine-interface RegisterOptions-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

## 导入模块

```TypeScript
import { inputMethodEngine } from '@kit.IMEKit';
```

## inputPatternTypes

```TypeScript
inputPatternTypes?: Array<number>
```

要代理的编辑框模式范围。每个元素必须是 PATTERN_* 常量之一，例如 [PATTERN_TEXT](arkts-ime-inputmethodengine-con.md#pattern_text) 或[PATTERN_NUMBER](arkts-ime-inputmethodengine-con.md#pattern_number)。如果未指定此参数，则所有编辑框模式都会被代理。此参数不能为空数组。如果任何元素不是有效的PATTERN_* 常量，将抛出 401 参数错误。默认值：缺省行为：代理所有类型的编辑框。

**类型：** Array&lt;number&gt;

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-RegisterOptions-inputPatternTypes?: Array<int>--><!--Device-RegisterOptions-inputPatternTypes?: Array<int>-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework
