# WithEnv(定义WithEnv组件，允许为子组件设置环境属性。)

WithEnv组件用于为子组件树设置局部环境变量作用域。开发者可以通过该组件为后代组件提供自定义环境变量，或设置系统环境变量。

> **说明：** 

> - 此接口仅可在Stage模型下使用。
> 
> - 可通过[customEnv](arkts-arkui-withenv-comp-attribute.md#customenv)设置自定义环境变量。
> 
> - 支持通过[env](arkts-arkui-withenv-comp-attribute.md#env)设置的系统环境变量键，系统环境变量键存于[WritableEnvKey](arkts-arkui-common-comp-writableenvkey-c.md)。
> 
> - WithEnv嵌套时，同名环境变量按最近作用域生效。

## 子组件

支持单个子组件。

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [WithEnvAttribute](arkts-arkui-withenv-comp-attribute.md) | 定义WithEnv组件的属性功能。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [WithEnvInterface](arkts-arkui-withenv-comp-withenvinterface-t.md) | 定义WithEnv组件的类型。 |
