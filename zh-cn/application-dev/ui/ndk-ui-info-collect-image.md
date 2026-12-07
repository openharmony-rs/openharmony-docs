# 采集图片信息

<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @lushi871202-->
<!--Designer: @lushi871202-->
<!--Tester: @sally__-->
<!--Adviser: @Brilliantry_Rui-->

## 概述

从API版本26.1.0开始，应用可以通过[OH_ArkUI_NativeModule_GetImagesByNodeIdAsync](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_getimagesbynodeidasync)接口按节点ID采集目标节点的图片。

[Image](../reference/apis-arkui/arkui-ts/ts-basic-components-image.md)节点能取到源图时返回完整源图，其他情况按节点边界截取该节点范围内的渲染内容。

采集通常与其他UI信息能力配合使用。应用可以先通过[采集控件树信息](ndk-ui-info-collect-tree.md)获取目标节点的整数节点ID，再按节点ID采集图片，从而避免自行维护节点标识与节点ID的对应关系。

## 接口说明

节点图片采集关键接口如下表所示。具体API说明详见API参考[ui_info_collection.h](../reference/apis-arkui/capi-ui-info-collection-h.md)。

| 接口名 | 描述 |
| --- | --- |
| [OH_ArkUI_NativeModule_GetImagesByNodeIdAsync](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_getimagesbynodeidasync) | 异步采集指定节点ID对应的图片。 |
| [OH_ArkUI_NativeModule_ImageCollectionTakeItemByNodeId](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_imagecollectiontakeitembynodeid) | 取出指定节点ID对应的结果项。 |
| [OH_ArkUI_NativeModule_ImageCollectionDestroy](../reference/apis-arkui/capi-ui-info-collection-h.md#oh_arkui_nativemodule_imagecollectiondestroy) | 销毁图像集合，释放尚未取出的PixelMap实例。 |

## 采集前准备

本节说明采集前需要完成的准备。

ArkTS与Native桥接及构建配置见[接入ArkTS页面](ndk-access-the-arkts-page.md)，需在发起采集前完成。

节点图片采集使用`<arkui/ui_info_collection.h>`，接口以PixelMap形式返回结果，应用在Native侧获取后转换成ArkTS对象再交给Image组件，或按业务需要处理像素数据。转换时需要Image Kit的PixelMap接口，示例工程的Native构建脚本在链接`libace_ndk.z.so`与`libace_napi.z.so`之外，额外链接`libpixelmap.so`。

采集接口要求上下文句柄指向目标页面的UI实例，且必须在发起采集前取得。上下文获取与复用限制见[管理上下文生命周期](ndk-ui-info-collect-tree.md#管理上下文生命周期)。示例工程通过页面上的[NodeContent](../reference/apis-arkui/js-apis-arkui-NodeContent.md)获取上下文，Native侧在其中挂载一个空节点，再用[OH_ArkUI_GetContextByNode](../reference/apis-arkui/capi-native-node-h.md#oh_arkui_getcontextbynode)从该节点反查。

示例在Native侧挂载锚点节点，并从锚点节点反查上下文，实现如下。

<!-- @[ndk_image_anchor](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// 采集接口需要目标页面的ArkUI上下文，而ArkTS中声明的节点不对外暴露上下文。
// 页面因此通过NodeContent挂载一个小的native节点，示例再从该节点反查上下文。
ArkUI_NodeHandle g_imageAnchor = nullptr;
ArkUI_NodeContentHandle g_imageContent = nullptr;

bool AttachImageAnchor(napi_env env, ArkUI_NodeContentHandle content)
{
    if (g_imageAnchor != nullptr) {
        return true;
    }
    ArkUI_NativeNodeAPI_1* api = nullptr;
    OH_ArkUI_GetModuleInterface(ARKUI_NATIVE_NODE, ArkUI_NativeNodeAPI_1, api);
    if (api == nullptr) {
        napi_throw_error(env, nullptr, "Cannot obtain the ArkUI node API");
        return false;
    }
    ArkUI_NodeHandle anchor = api->createNode(ARKUI_NODE_COLUMN);
    if (anchor == nullptr || OH_ArkUI_NodeContent_AddNode(content, anchor) != 0) {
        // 节点未能挂载到页面内容中，此处直接释放，而不等待移除时释放。
        if (anchor != nullptr) {
            api->disposeNode(anchor);
        }
        napi_throw_error(env, nullptr, "Cannot host the capture anchor node");
        return false;
    }
    g_imageAnchor = anchor;
    g_imageContent = content;
    return true;
}

// 从页面内容中移除锚点节点并销毁。
void DetachImageAnchor()
{
    if (g_imageAnchor == nullptr) {
        return;
    }
    if (g_imageContent != nullptr) {
        (void)OH_ArkUI_NodeContent_RemoveNode(g_imageContent, g_imageAnchor);
    }
    ArkUI_NativeNodeAPI_1* api = nullptr;
    OH_ArkUI_GetModuleInterface(ARKUI_NATIVE_NODE, ArkUI_NativeNodeAPI_1, api);
    if (api != nullptr) {
        api->disposeNode(g_imageAnchor);
    }
    g_imageAnchor = nullptr;
    g_imageContent = nullptr;
}
```

<!-- @[ndk_image_context](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
ArkUI_ContextHandle GetImageContext(napi_env env)
{
    if (g_imageAnchor == nullptr) {
        napi_throw_error(env, nullptr, "The capture anchor node is not attached");
        return nullptr;
    }
    auto context = OH_ArkUI_GetContextByNode(g_imageAnchor);
    if (context == nullptr) {
        napi_throw_error(env, nullptr, "Cannot get the capture context from the anchor node");
    }
    return context;
}
```

也可以由页面把[UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md)作为参数传给Native侧，通过[OH_ArkUI_GetContextFromNapiValue](../reference/apis-arkui/capi-native-node-napi-h.md#oh_arkui_getcontextfromnapivalue)转换为[ArkUI_ContextHandle](../reference/apis-arkui/capi-arkui-nativemodule-arkui-context8h.md)。这条路径不需要挂载锚点节点，两条路径得到的是同一UI实例的句柄，按工程需要选择其一。示例对取得的句柄做了缓存，避免每次调用重复获取。

<!-- @[ui_change_event_context_cache](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
// 本示例复用其单一UI实例的上下文句柄，而不是每次调用都重新获取；
// 在多实例场景复用该做法前，请先阅读注意事项说明。
std::mutex g_contextMutex;
ArkUI_ContextHandle g_cachedContext = nullptr;
```

<!-- @[ui_change_event_context](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

``` C++
ArkUI_ContextHandle GetContext(napi_env env, napi_value value)
{
    std::lock_guard<std::mutex> lock(g_contextMutex);
    if (g_cachedContext != nullptr) {
        return g_cachedContext;
    }
    ArkUI_ContextHandle context = nullptr;
    if (OH_ArkUI_GetContextFromNapiValue(env, value, &context) != ARKUI_ERROR_CODE_NO_ERROR ||
        context == nullptr) {
        napi_throw_type_error(env, nullptr, "Cannot obtain the ArkUI context of this UI instance");
        return nullptr;
    }
    g_cachedContext = context;
    return context;
}
```

## 开发步骤

本节提供从获取节点ID到结果展示的完整流程。各接口返回值的判断与处理以接口声明及[ArkUI_ErrorCode](../reference/apis-arkui/capi-arkui-nativemodule-arkui-error-code-h.md#arkui_errorcode)为准。

1. 获取目标节点ID。

   目标节点ID从页面的[UIContext](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md)获取：先通过[getFrameNodeById](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getframenodebyid12)按组件id()设置的字符串标识得到FrameNode，再调用[getUniqueId](../reference/apis-arkui/js-apis-arkui-frameNode.md#getuniqueid12)获取整数节点ID。

   节点ID只在节点存在期间有效，示例在每次采集前重新读取，不缓存。[getFrameNodeById](../reference/apis-arkui/arkts-apis-uicontext-uicontext.md#getframenodebyid12)返回空表示该标识当前没有对应节点，此时应放弃本次采集，不要用无效值提交请求。

   <!-- @[ndk_image_node_id](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/pages/ImagePage.ets) -->
   
   ``` TypeScript
   private nodeId(componentId: string): number {
     const node: FrameNode | null = this.getUIContext().getFrameNodeById(componentId);
     return node === null ? -1 : node.getUniqueId();
   }
   ```

2. 提交采集请求。

   提交时把节点ID数组和回调交给采集接口，由框架在目标UI实例的UI线程回调一次。示例把回调结果包装为Promise，页面侧按异步流程处理。

   以下代码块中的Arguments、ReadNodeIds、NumberProperty、ImageItem、ImageRequest、GetImageContext、IMAGE_ARG_COUNT、IMAGE_NODE_IDS_ARG、OnImages、nativeUi，以及页面代码中的failure、DOMAIN、TAG，均为示例工程自行实现的辅助函数、结构体或常量。

   <!-- @[ndk_image_collect](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

   ``` C++
   // 页面调用的桥接入口：collectImages(nodeIds)。
   // 返回的Promise在请求受理后完成，结果包含受理结果与全部结果项。
   napi_value CollectImages(napi_env env, napi_callback_info info)
   {
       napi_value args[IMAGE_ARG_COUNT];
       if (!Arguments(env, info, IMAGE_ARG_COUNT, args)) {
           return nullptr;
       }
       auto context = GetImageContext(env);
       if (!context) {
           return nullptr;
       }
       std::vector<int32_t> nodeIds;
       if (!ReadNodeIds(env, args[IMAGE_NODE_IDS_ARG], nodeIds)) {
           return nullptr;
       }
       napi_value promise = nullptr;
       auto* request = new (std::nothrow) ImageRequest();
       if (request == nullptr || napi_create_promise(env, &request->deferred, &promise) != napi_ok) {
           delete request;
           napi_throw_error(env, nullptr, "Cannot create the image collection promise");
           return nullptr;
       }
       request->env = env;
       request->nodeIds = nodeIds;
       // 框架会在本函数返回前复制节点ID，request持有自己的副本，
       // 调用方可以立即释放数组。
       const auto code = OH_ArkUI_NativeModule_GetImagesByNodeIdAsync(context, request->nodeIds.data(),
           static_cast<uint32_t>(request->nodeIds.size()), OnImages, request);
       if (code != ARKUI_ERROR_CODE_NO_ERROR) {
           // 请求被拒绝：不会再收到回调，直接返回受理结果并结束。
           napi_value rejected = nullptr;
           napi_value empty = nullptr;
           if (napi_create_object(env, &rejected) == napi_ok && napi_create_array(env, &empty) == napi_ok) {
               NumberProperty(env, rejected, "submitError", static_cast<int32_t>(code));
               NumberProperty(env, rejected, "overallError", static_cast<int32_t>(code));
               napi_set_named_property(env, rejected, "items", empty);
               napi_resolve_deferred(env, request->deferred, rejected);
           }
           delete request;
       }
       return promise;
   }
   ```

3. 获取采集结果。

   回调在目标UI实例的UI线程执行，结果集合在回调中转移给应用，由应用负责取出与销毁。示例在回调内按请求顺序取出全部结果项，并在回调返回前完成清理。

   回调内需要处理以下三种情况：

   - collection为NULL表示本次请求没有可用的结果集合，此时直接按整体错误码处理，不要调用取出接口。
   - 取出的PixelMap在转换成ArkTS对象后立即释放，避免在回调中持有Native对象跨出本次回调。
   - 无论取出是否全部成功，回调结束前都销毁集合，释放未被取出的PixelMap。

   <!-- @[ndk_image_take_item](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/napi_init.cpp) -->

   ``` C++
   // 每个被受理的请求在UI线程执行一次：取出并转换全部结果项，
   // 返回前释放集合。
   void OnImages(ArkUI_ErrorCode overallError, OH_ArkUI_NativeModule_ImageCollection* collection, void* userData)
   {
       auto* request = static_cast<ImageRequest*>(userData);
       if (request == nullptr) {
           // 已无业务对象接收该结果：仍需销毁集合以释放其中的图片。
           OH_ArkUI_NativeModule_ImageCollectionDestroy(collection);
           return;
       }
       napi_env env = request->env;
       napi_handle_scope scope = nullptr;
       if (napi_open_handle_scope(env, &scope) != napi_ok) {
           OH_ArkUI_NativeModule_ImageCollectionDestroy(collection);
           delete request;
           return;
       }
       napi_value result = nullptr;
       napi_value items = nullptr;
       bool built = napi_create_object(env, &result) == napi_ok &&
           napi_create_array(env, &items) == napi_ok;
       if (built) {
           uint32_t count = 0;
           for (int32_t nodeId : request->nodeIds) {
               OH_PixelmapNative* pixelmap = nullptr;
               // 集合为空表示本次请求没有产生任何结果项，无法取出。
               ArkUI_ErrorCode itemError = collection == nullptr ? overallError : ARKUI_ERROR_CODE_NO_ERROR;
               const ArkUI_ErrorCode takeError = collection == nullptr ? overallError :
                   OH_ArkUI_NativeModule_ImageCollectionTakeItemByNodeId(collection, nodeId, &pixelmap, &itemError);
               napi_value item = ImageItem(env, nodeId, takeError, itemError, pixelmap);
               if (pixelmap != nullptr) {
                   // 取出时所有权已转移到此处，上面的转换已完成。
                   OH_PixelmapNative_Destroy(&pixelmap);
               }
               if (item != nullptr) {
                   napi_set_element(env, items, count, item);
                   count += 1;
               }
           }
           built = NumberProperty(env, result, "submitError", 0) &&
               NumberProperty(env, result, "overallError", static_cast<int32_t>(overallError)) &&
               napi_set_named_property(env, result, "items", items) == napi_ok;
       }
       if (built) {
           napi_resolve_deferred(env, request->deferred, result);
       } else {
           napi_value error = nullptr;
           if (napi_create_string_utf8(env, "image result bridge failed", NAPI_AUTO_LENGTH, &error) == napi_ok) {
               napi_reject_deferred(env, request->deferred, error);
           }
       }
       OH_ArkUI_NativeModule_ImageCollectionDestroy(collection);
       napi_close_handle_scope(env, scope);
       delete request;
   }
   ```

4. 页面展示采集结果。

   结果项被转换成ArkTS对象后交给页面渲染。示例的桥接结果包含受理结果、整体结果和结果项数组，其中受理结果表示请求是否被受理，整体结果表示这一批的总体结果，每个结果项包含节点ID、取出结果、单项错误码、像素尺寸和可选的PixelMap。

   <!-- @[ndk_image_result_type](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/cpp/types/libentry/Index.d.ts) -->

   ``` TypeScript
   export interface ImageItemResult {
     // 本结果项的节点ID。每个请求的节点ID都有一项，失败项也包含在内。
     nodeId: number;
     // 从集合中取出该项的结果。0表示取出成功。
     takeError: number;
     // 该节点图片的采集结果。非0表示该项没有图片。
     itemError: number;
     // 图片的像素尺寸。该项没有图片时这两个字段不存在。
     width?: number;
     height?: number;
     // 采集到的图片。示例在此不释放，对象由ArkTS持有。
     pixelMap?: image.PixelMap;
   }

   export interface ImageCollectionResult {
     // 请求的受理结果。非0表示请求被拒绝，没有任何结果项。
     submitError: number;
     // 回调上报的整体结果。部分失败时仍会返回全部结果项。
     // 请求被拒绝时不会执行回调，此处与submitError相同。
     overallError: number;
     items: ImageItemResult[];
   }
   ```

   页面在调用采集前读取节点ID，拿到结果后按请求顺序渲染每一项。示例用active标记页面是否仍然存在，页面退出后不再修改状态。

   <!-- @[ndk_image_page_collect](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/UiInfoCollectionAndInjection/entry/src/main/ets/pages/ImagePage.ets) -->

   ``` TypeScript
   private async capture(nodeIds: number[]): Promise<void> {
     if (this.busy) {
       return;
     }
     this.busy = true;
     this.status = 'pending';
     hilog.info(DOMAIN, TAG, 'collectImages begin, nodes=%{public}d', nodeIds.length);
     try {
       const result: ImageCollectionResult = await nativeUi.collectImages(nodeIds);
       if (!this.active) {
         return;
       }
       this.items = result.items;
       this.status = `submitError=${result.submitError}; overallError=${result.overallError}; ` +
         `items=${result.items.length}`;
       hilog.info(DOMAIN, TAG, 'collectImages done, submitError=%{public}d, overallError=%{public}d, items=%{public}d',
         result.submitError, result.overallError, result.items.length);
     } catch (error) {
       const reason: string = failure(error);
       if (this.active) {
         this.status = reason;
         hilog.error(DOMAIN, TAG, 'collectImages failed, reason=%{public}s', reason);
       }
     } finally {
       if (this.active) {
         this.busy = false;
       }
     }
   }
   ```

## 常见问题

以下问题覆盖图片尺寸、资源释放和页面退出后的回调处理，帮助区分采集结果与调用异常。

### 采集的图片尺寸与页面显示不一致

**问题现象**

Image节点采集到的图片尺寸远大于页面显示尺寸，或其他节点的图片尺寸与预期不符。

**可能原因**

Image节点能取到源图时，采集结果是组件的完整源图，像素尺寸由源图决定，与页面显示尺寸无关（示例源图为640×480，页面显示为96vp）；取不到源图时按节点边界截取。其他节点统一按节点边界截取，尺寸随显示尺寸变化。

**解决措施**

按源图尺寸处理业务。需要与显示尺寸一致时由应用自行缩放，不要用采集结果反推布局。

### 长时间采集后内存持续增长

**问题现象**

多次采集后应用内存持续增长，不会回落。

**可能原因**

只取了PixelMap而没有释放，或把结果集合跨回调保存而没有销毁。PixelMap与集合是两层所有权，只释放其中一层仍会保留另一层的内存。

**解决措施**

取出的PixelMap在转换或使用完成后调用[OH_PixelmapNative_Destroy](../reference/apis-image-kit/capi-pixelmap-native-h.md#oh_pixelmapnative_destroy)释放，回调结束前销毁集合，不要在页面状态中长期保存集合指针。

### 页面退出后仍收到回调

**问题现象**

采集过程中返回上一页，回调到达时访问页面状态导致异常。

**可能原因**

请求受理后，回调和桥接结果仍可能在页面退出之后到达。

**解决措施**

在页面生命周期中维护有效标记，结果到达时检查该标记，页面已退出时只做清理、不修改界面状态，并释放PixelMap、销毁结果集合。

### 采集图片耗时较长

**问题现象**

单次采集耗时明显长于预期，或个别节点迟迟没有返回结果。

**可能原因**

图片采集需要截取节点渲染内容并读取像素，属于耗时操作；节点越复杂、数量越多，耗时越长。

**解决措施**

按业务需要发起请求，不要对同一请求无限循环重试；处理完本次结果后再决定下一次操作。
