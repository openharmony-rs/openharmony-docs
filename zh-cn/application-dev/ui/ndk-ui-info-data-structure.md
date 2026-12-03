# UI信息数据格式说明

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->

## 概述

从API版本26.1.0开始，ArkUI提供[OH_ArkUI_NativeModule_UIJsonWrapper](../reference/apis-arkui/capi-arkui-nativemodule-oh-arkui-nativemodule-uijsonwrapper.md)对象（下文简称JSONWrapper）传递UI信息采集和交互注入的业务JSON数据。本文介绍业务JSON字符串的构造格式，以及JSONWrapper对象的创建、读取、解析和销毁方法。

JSONWrapper保存UTF-8编码的JSON文本，应用通过接口访问数据。JSONWrapper不是具有固定节点字段的结构体，其中的字段由具体采集或命令协议定义。

## 约束与限制

- JSONWrapper对象不会被自动共享，也不做引用计数。将同一对象的指针传给多个模块时，应明确唯一所有者，由其销毁对象；指针副本不产生新的所有者，也不会延长有效期，其他模块只能在对象销毁前使用。
- JSONWrapper的创建、读取和销毁接口不会调用应用回调，也不提供异步完成或取消操作。
- 不同对象可独立操作。创建和销毁需要申请或释放内存，耗时会随系统状态波动，无法保证执行时长。

## 接口说明

创建、读取和销毁JSONWrapper的关键接口如下表所示。具体API说明详见[ui_json_wrapper.h](../reference/apis-arkui/capi-ui-json-wrapper-h.md)。

| 接口名                                                                                                                                    | 描述                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| [OH_ArkUI_NativeModule_UIJsonWrapperCreate](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappercreate)   | 根据调用方提供的JSON字符串创建JSONWrapper对象。 |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata) | 获取对象保存的JSON字符串。                        |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetSize](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetsize) | 获取JSON字符串的字节长度。                           |
| [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) | 销毁调用方拥有的JSONWrapper对象并释放其内部持有的资源。         |

## JSONWrapper对象格式

使用JSONWrapper承载数据时，需先按对应业务场景的格式要求构造UTF-8编码的JSON字符串，再调用[OH_ArkUI_NativeModule_UIJsonWrapperCreate](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappercreate)接口将该字符串封装为JSONWrapper对象。JSONWrapper没有独立的字段设置接口，创建后如需修改内容，应重新构造新的JSON字符串并再次调用该接口创建新的对象。

输入应为语法合法、可解析为有效JSON对象的字符串；其内容字段由具体场景的协议定义，字段名称、必填性与取值随场景而异，详细结构见对应的业务开发指南。

- 命令相关：[注入控件命令](ndk-ui-command-injection.md#控件命令格式)、[注入交互命令](ndk-ui-event-injection.md#交互命令说明)
- 采集结果：[采集控件树信息](ndk-ui-info-collect-tree.md)、[采集图文信息](ndk-ui-info-collect-text-image.md#页面文本采集接口)
- 监听数据：[监听全局手势](ndk-sense-gestures-and-events.md#交互事件说明)、[监听页面变化事件](ndk-ui-content-change-event.md#事件详情json格式)

构造与解析遵循相同的公共逻辑：构造命令时按场景协议组织业务字段；解析采集结果或监听数据时先校验schemaVersion取值，再按场景协议解析剩余业务字段。下面提供注入控件命令的一个典型示例，完整工程见[UI信息采集和交互注入示例工程](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection)。

```json
{
  "schemaVersion": 1,
  "cmd": {
    "type": "setText",
    "action_info": {
      "value": "示例文本"
    }
  }
}
```

示例中各字段的含义：

| 字段 | 含义 |
|---|---|
| schemaVersion | 协议版本，当前取值为1。解析数据前应先校验该字段取值，识别并拒绝不支持的协议版本，以隔离不同协议版本的解析逻辑。 |
| cmd | 命令对象，承载命令类型和参数。 |
| cmd.type |  命令类型字符串，取值为支持的命令名，本例为setText。 |
| cmd.action_info |  命令参数对象；即使命令不需要额外参数，也需保留空对象。 |
| cmd.action_info.value |  本例中要写入目标组件的文本内容，取值要求见[setText](ndk-ui-appendix.md#settext)。 |

> **说明：**
>
> 有效JSON对象需同时满足以下条件：
>
> - 文本语法合法，可被解析为JSON；空字符串无效，JSON文本中不得包含未转义的空字节（U+0000需使用JSON转义表示）。如果传入未转义的空字节，则由于空字节及其后内容不参与解析与校验，会导致OH_ArkUI_NativeModule_UIJsonWrapperGetData返回字符串的实际长度与OH_ArkUI_NativeModule_UIJsonWrapperGetSize返回的完整字节数可能存在差异。
> - 顶层为JSON对象，即以`{`和`}`包裹的键值结构；顶层为数组、字符串、数字等其他JSON类型时不满足要求。

## 创建JSONWrapper对象

以下提供一个示例介绍如何创建JSONWrapper对象，主要步骤为：

1. ArkTS侧准备完整的JSON字符串，Native侧通过Node-API接口[napi_get_value_string_utf8](../napi/use-napi-about-string.md#napi_get_value_string_utf8)将ArkTS string类型数据转为UTF-8编码的C字符串，读取时需要先探测长度，再按长度分配缓冲区拷贝。由于创建接口按data指针和字节数定位并复制输入内容，因此需要保存得到的字节缓冲区和字节数，并确保二者与实际内容相符。若缓冲区过小，字符串会被截断，JSON不完整导致创建失败；若字节数超出实际内容，按错误的字节数读取或复制会越界访问内存，可能造成数据损坏或进程崩溃。

2. 调用[OH_ArkUI_NativeModule_UIJsonWrapperCreate](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappercreate)创建JSONWrapper对象并检查返回码，失败时输出参数中的对象指针为空，不得继续使用它执行采集或注入。输入内容在创建时被复制进对象，调用返回后原始输入与JSONWrapper对象互不关联。

<!-- @[ui_command_inject_native](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

```C++
napi_value InjectCommand(napi_env env, napi_callback_info info)
{
    napi_value args[COMMAND_ARG_COUNT];
    if (!Arguments(env, info, COMMAND_ARG_COUNT, args)) {
        return nullptr;
    }
    int32_t nodeId = 0;
    if (!ReadNodeId(env, args[NODE_ID_ARG], nodeId)) {
        return nullptr;
    }
    size_t length = 0;
    if (napi_get_value_string_utf8(env, args[COMMAND_ARG], nullptr, 0, &length) != napi_ok ||
        length == 0 || length > MAX_COMMAND_BYTES) {
        napi_throw_range_error(env, nullptr, "Sample command must contain 1 to 65536 UTF-8 bytes");
        return nullptr;
    }
    std::vector<char> bytes(length + 1);
    size_t copied = 0;
    if (napi_get_value_string_utf8(env, args[COMMAND_ARG], bytes.data(), bytes.size(), &copied) != napi_ok) {
        return nullptr;
    }
    auto context = GetContext(env, args[CONTEXT_ARG]);
    if (!context) {
        return nullptr;
    }
    OH_ArkUI_NativeModule_UIJsonWrapper* command = nullptr;
    auto code = OH_ArkUI_NativeModule_UIJsonWrapperCreate(bytes.data(), static_cast<uint32_t>(copied), &command);
    if (code != ARKUI_ERROR_CODE_NO_ERROR) {
        return Throw(env, "JSON creation", code);
    }

    napi_value promise = nullptr;
    auto token = AddPending(env, promise);
    if (token) {
        code = OH_ArkUI_NativeModule_UIEventInjectCompositeCommand(context, static_cast<uint32_t>(nodeId), command,
            OnCommand, reinterpret_cast<void*>(token));
        RejectSubmission(token, code);
    }
    OH_ArkUI_NativeModule_UIJsonWrapperDestroy(command);
    return promise;
}
```

## 读取JSONWrapper对象内容

以下示例通过[OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata)与[OH_ArkUI_NativeModule_UIJsonWrapperGetSize](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetsize)，获取JSONWrapper内容，具体返回值说明参见对应接口说明。两个接口都不创建结果对象，也不转移所有权；传入空指针时，GetData返回NULL、GetSize返回0，这类返回值表示输入无效，不能解释为业务内容为空的成功结果。

JsonString是示例中的辅助函数，使用OH_ArkUI_NativeModule_UIJsonWrapperGetData取得以空字符结尾的字符串，并通过std::strlen计算长度，将已有JSONWrapper内容复制为ArkTS字符串；辅助函数JsonString只读取参数内容，不负责销毁对象。

```C++
napi_value JsonString(napi_env env, const OH_ArkUI_NativeModule_UIJsonWrapper* json)
{
    const char* data = OH_ArkUI_NativeModule_UIJsonWrapperGetData(json);
    if (data == nullptr) {
        napi_throw_error(env, nullptr, "Cannot read the collected JSON payload");
        return nullptr;
    }
    napi_value result = nullptr;
    if (napi_create_string_utf8(env, data, std::strlen(data), &result) != napi_ok) {
        return nullptr;
    }
    return result;
}
```

请开发者在目标对象仍有效的期间使用这两个读取接口，返回的数据指针不可写，也不能单独free或delete。[OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata)返回的指针指向对象内部保存的JSON字符串，销毁接口[OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy)会释放该内部数据并销毁对象本身。如果需要在对象销毁后继续使用内容，请先复制到应用自己的字符串或其他存储。

## 解析JSONWrapper对象内容

通过[napi_create_string_utf8](../napi/use-napi-about-string.md#napi_create_string_utf8)接口（将UTF-8编码的C字符串转换为ArkTS string类型）将JSON字符串复制为ArkTS字符串后，可以使用JSON.parse解析。解析校验分两步：

1. 校验schemaVersion取值，识别不支持的协议版本。
2. 按照业务协议校验其余业务字段的类型、必填性与取值。

业务协议指具体场景的业务字段定义：控件命令见[注入控件命令](ndk-ui-command-injection.md)，采集结果见[采集控件树信息](ndk-ui-info-collect-tree.md)。

以下以控件树采集结果为例（value为ArkTS字符串形式的采集结果，完整解析与查找示例见[采集控件树信息](ndk-ui-info-collect-tree.md#解析结果并从页面调用)）：

```TypeScript
const parsed = JSON.parse(value);
if (parsed.schemaVersion !== 1) {
  // 协议版本不受支持，按业务约定拒绝或提示。
  throw new Error(`Unsupported schema version: ${parsed.schemaVersion}`);
}
if (parsed.treeInfo === null) {
  // 无根节点，属于正常结果，按无根节点处理。
  return;
}
// 继续按业务协议校验treeInfo字段的类型与可选性后使用。
```

解析失败应由应用处理。[OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata)返回的指针指向对象内部数据、随对象销毁而失效，指针指向与销毁影响见[读取JSONWrapper对象内容](#读取jsonwrapper对象内容)；请勿把该指针保留到对象销毁之后，避免继续读取或写入悬空指针导致访问已释放内存、数据损坏或进程崩溃。

## 销毁JSONWrapper对象

JSONWrapper对象的所有权指销毁责任的归属：每个对象只有一个所有者，由所有者在不再使用时调用[OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy)销毁对象；仅持有指针不代表取得所有权。销毁对象前，应先确认调用方是该对象的所有者，判定依据是对象的来源。不得对未取得所有权的对象调用销毁接口。销毁后应停止使用对象及其所有别名，避免重复销毁。各来源对象及其关联数据的处理方式见下表。

| 常见JSONWrapper对象来源                                                                                                                             | 推荐处理方式                                                                                                                                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 应用调用创建接口成功得到的对象                                                                                                                        | 应用持有所有权，不再使用时调用[OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy)。 |
| 作为命令注入接口输入传入的对象                                                                                                                        | 框架在接口返回前已复制JSON数据，调用方保留所有权，注入调用返回后即可销毁。                                                                 |
| 控件树采集成功返回的采集结果                                                                                                                          | 对应采集接口向应用转移所有权，应用读取后销毁。                                                                                                                            |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata)返回的字符串 | 在JSONWrapper销毁前有效，不能单独释放，销毁后原指针失效。                                                                                                                 |
