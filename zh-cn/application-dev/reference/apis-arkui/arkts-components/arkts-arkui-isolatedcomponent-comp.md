# IsolatedComponent(System API)

IsolatedComponent用于支持在本页面内嵌入显示独立Abc（方舟字节码，abc文件）提供的UI，展示的内容在受限Worker线程中运行。

通常用于有Abc热更新（可动态替换IsolatedComponent加载的Abc文件，无需通过重新安装应用的方式实现内容更新）诉求的模块化开发场景。

> **说明：** 
> 
> - 使用前需确保Abc已通过verifyAbc校验，且已在module.json5中配置ohos.permission.RUN_DYN_CODE权限。
> - 不支持构造参数更新，仅首次传入有效。
> - 不支持IsolatedComponent组件嵌套场景。

## 汇总

<!--Del-->
### 类（系统接口）

| 名称 | 说明 |
| --- | --- |
| [IsolatedComponentAttribute](arkts-arkui-isolatedcomponent-comp-attribute.md#isolatedcomponentattribute系统接口) | 仅支持[width](arkts-arkui-common-comp-commonmethod-c.md#width-1)、[height](arkts-arkui-common-comp-commonmethod-c.md#height-1)和[backgroundColor](arkts-arkui-common-comp-commonmethod-c.md#backgroundcolor-1)通用属性。 |
<!--DelEnd-->

<!--Del-->
### 接口（系统接口）

| 名称 | 说明 |
| --- | --- |
| [IsolatedOptions](arkts-arkui-isolatedcomponent-comp-isolatedoptions-i-sys.md) | 用于在IsolatedComponent构造时传递构造参数。 |
<!--DelEnd-->

<!--Del-->
### 类型（系统接口）

| 名称 | 说明 |
| --- | --- |
| [ErrorCallback](arkts-arkui-isolatedcomponent-comp-errorcallback-t-sys.md) | 错误回调类型，用于接收异常信息。 |
| [IsolatedComponentInterface](arkts-arkui-isolatedcomponent-comp-isolatedcomponentinterface-t-sys.md) | 创建IsolatedComponent组件，用于显示受限Worker运行的Abc。 |
| [RestrictedWorker](arkts-arkui-isolatedcomponent-comp-restrictedworker-t-sys.md) | 用于运行Abc的受限Worker。 |
| [Want](arkts-arkui-isolatedcomponent-comp-want-t-sys.md) | 表示Want。 |
<!--DelEnd-->
