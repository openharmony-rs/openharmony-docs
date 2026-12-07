# 采集文本信息

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->

## 概述

从API版本26.1.0开始，应用可以通过[OH_ArkUI_NativeModule_UIAgentGetPageText](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgetpagetext)接口同步采集当前页面的文本信息。

采集结果以JSON格式输出，包含各文本组件的节点ID、窗口坐标和文本内容。

## 接口说明

页面文本采集关键接口如下表所示。具体API说明详见API参考[ui_info_collection.h](../reference/apis-arkui/capi-ui-info-collection-h.md)和[ui_json_wrapper.h](../reference/apis-arkui/capi-ui-json-wrapper-h.md)。

| 接口名 | 描述 |
| --- | --- |
| [OH_ArkUI_NativeModule_UIAgentGetPageText](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgetpagetext) | 同步采集当前页面的文本，并以JSON格式输出。 |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetData](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetdata) | 获取JSON封装对象中保存的只读字符串。 |
| [OH_ArkUI_NativeModule_UIJsonWrapperGetSize](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrappergetsize) | 获取JSON字符串的字节长度。 |
| [OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy) | 销毁JSON封装对象并释放其资源。 |

## 采集前准备

本节说明采集前需要完成的准备。

ArkTS与Native桥接及构建配置见[接入ArkTS页面](ndk-access-the-arkts-page.md)，需在发起采集前完成。

页面文本采集使用`<arkui/ui_info_collection.h>`，还需配合`<arkui/ui_json_wrapper.h>`中的JSON封装接口读取与释放结果。

采集接口要求上下文句柄指向目标页面的UI实例，且必须在发起采集前取得。上下文获取与复用限制见[管理上下文生命周期](ndk-ui-info-collect-tree.md#管理上下文生命周期)。

## 开发步骤

本节说明如何在UI线程同步采集页面文本并解析结果。各接口返回值的判断与处理以接口声明及[ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)为准。

1. 采集文本信息。

   以下示例由ArkTS页面上的UI事件（如按钮点击）直接触发，从而保证当前处于目标UI线程。获取目标页面的ArkUI_ContextHandle后调用[OH_ArkUI_NativeModule_UIAgentGetPageText](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgetpagetext)采集接口，读取JSON字符串后调用[OH_ArkUI_NativeModule_UIJsonWrapperDestroy](../reference/apis-arkui/capi-ui-json-wrapper-h.md#oh_arkui_nativemodule_uijsonwrapperdestroy)释放封装对象。

   其中OH_ArkUI_NativeModule_UIAgentGetPageText必须在目标UI实例的UI线程上同步调用。

   以下代码块中的ThrowError、GetContext、ContextCache、JsonOwner、SAMPLE_DOMAIN、SAMPLE_TAG，均为示例工程自行实现的辅助函数、类型或常量。

   <!-- @[ui_agent_get_page_text](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UIAgentGetPageText/Library/src/main/cpp/napi_init.cpp) -->
   
   ``` C++
   napi_value GetPageText(napi_env env, napi_callback_info info)
   {
       size_t argc = 1;
       napi_value argv[1] = {nullptr};
       void *data = nullptr;
       if (napi_get_cb_info(env, info, &argc, argv, nullptr, &data) != napi_ok || argc != 1 || data == nullptr) {
           return ThrowError(env, ARKUI_ERROR_CODE_PARAM_INVALID, "Pass the current page's UIContext.");
       }
       ArkUI_ContextHandle context = nullptr;
       int32_t code = GetContext(env, argv[0], *static_cast<ContextCache *>(data), context);
       if (code != ARKUI_ERROR_CODE_NO_ERROR || context == nullptr) {
           return ThrowError(env, code != ARKUI_ERROR_CODE_NO_ERROR ? code : ARKUI_ERROR_CODE_UI_CONTEXT_INVALID,
               "Cannot obtain the native UI context.");
       }
   
       // 在UI线程的ArkUI事件中同步调用，不能从工作线程或异步任务中调用。
       OH_ArkUI_NativeModule_UIJsonWrapper *pageText = nullptr;
       code = OH_ArkUI_NativeModule_UIAgentGetPageText(context, &pageText);
       JsonOwner ownedText(pageText, OH_ArkUI_NativeModule_UIJsonWrapperDestroy);
       if (code != ARKUI_ERROR_CODE_NO_ERROR) {
           return ThrowError(env, code, "OH_ArkUI_NativeModule_UIAgentGetPageText failed.");
       }
       const char *jsonData = OH_ArkUI_NativeModule_UIJsonWrapperGetData(ownedText.get());
       if (jsonData == nullptr) {
           return ThrowError(env, ARKUI_ERROR_CODE_INTERNAL_ERROR, "The collected JSON is unavailable.");
       }
       uint32_t size = OH_ArkUI_NativeModule_UIJsonWrapperGetSize(ownedText.get());
       napi_value result = nullptr;
       // N-API会在函数退出、所属包装器销毁前复制UTF-8字节。
       if (napi_create_string_utf8(env, jsonData, size, &result) != napi_ok) {
           return ThrowError(env, ARKUI_ERROR_CODE_INTERNAL_ERROR, "Cannot copy the collected JSON to ArkTS.");
       }
       OH_LOG_Print(LOG_APP, LOG_INFO, SAMPLE_DOMAIN, SAMPLE_TAG, "Collection succeeded, bytes=%{public}u", size);
       return result;
   }
   ```

2. 解析采集结果。

   在ArkTS侧解析返回的JSON字符串：

   <!-- @[ui_page_text_parse](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UIAgentGetPageText/Library/src/main/ets/PageText.ets) -->
   
   ``` TypeScript
   export interface PageTextItem {
     // 原生节点ID；它与ArkTS组件的.id('sampleText')不同。
     id: number;
     // 相对于目标窗口的物理像素坐标[x, y, width, height]。
     rect: number[];
     content: string;
   }
   
   export interface PageTextResult {
     schemaVersion: number;
     texts: PageTextItem[];
   }
   
   /** 解析原生页面文本API返回的带版本JSON。 */
   export function parsePageText(json: string): PageTextResult {
     const result: PageTextResult = JSON.parse(json) as PageTextResult;
     if (result.schemaVersion !== 1 || !Array.isArray(result.texts)) {
       throw new Error('Unsupported page text schema');
     }
     return result;
   }
   ```

## 常见问题

以下问题说明页面文本采集返回空数组时的处理方式。

### 页面文本采集成功但返回空数组

**问题现象**

调用[OH_ArkUI_NativeModule_UIAgentGetPageText](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_uiagentgetpagetext)成功返回，但texts为空数组，误认为采集失败。

**可能原因**

页面中没有可返回的文本项。

**解决措施**

接口正常返回空的texts数组（`{"schemaVersion":1,"texts":[]}`），不要把空数组当作错误处理。
