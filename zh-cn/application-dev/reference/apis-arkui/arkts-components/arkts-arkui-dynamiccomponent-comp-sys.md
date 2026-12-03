# DynamicComponent(System API) (System API)

**DynamicComponent**用于支持在本页面内嵌入显示独立Abc（.abc文件）提供的UI，展示的内容在Worker线程中运行。

通常用于动态加载Abc页面的模块化开发场景。通过Worker线程隔离运行Abc UI，避免阻塞主线程，提升应用流畅度。

## 子组件

无

## DynamicComponent

```TypeScript
DynamicComponent(options: DynamicOptions)
```

创建DynamicComponent组件，用于显示Worker线程中运行的Abc UI。

**起始版本：** 26.0.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-DynamicComponentInterface-(options: DynamicOptions): DynamicComponentAttribute--><!--Device-DynamicComponentInterface-(options: DynamicOptions): DynamicComponentAttribute-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**系统接口：** 此接口为系统接口。

**参数:**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| options | [DynamicOptions](arkts-arkui-dynamiccomponent-comp-dynamicoptions-i-sys.md) | 是 | DynamicComponent的构造配置参数，用于配置要加载的Abc页面入口、运行Worker及显示选项。 |

## 汇总

<!--Del-->
### 类（系统接口）

| 名称 | 说明 |
| --- | --- |
| [DynamicComponentAttribute](arkts-arkui-dynamiccomponent-comp-attribute.md#dynamiccomponentattribute系统接口) | 支持[通用属性](arkts-arkui-common-comp.md)。 |
<!--DelEnd-->

<!--Del-->
### 接口（系统接口）

| 名称 | 说明 |
| --- | --- |
| [DynamicOptions](arkts-arkui-dynamiccomponent-comp-dynamicoptions-i-sys.md) | 用于在DynamicComponent构造时传递参数。 |
<!--DelEnd-->

<!--Del-->
### 类型（系统接口）

| 名称 | 说明 |
| --- | --- |
| [ErrorCallback](arkts-arkui-dynamiccomponent-comp-errorcallback-t-sys.md) | 错误回调类型，用于接收异常信息。 |
| [Worker](arkts-arkui-dynamiccomponent-comp-worker-t-sys.md) | 用于运行Abc的Worker线程对象。需通过worker.ThreadWorker创建。 |
<!--DelEnd-->
