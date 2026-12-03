# @ohos.inputMethodEngine(输入法服务)

@ohos.inputMethodEngine模块是面向输入法应用（包括系统输入法和第三方输入法）的服务端API模块，提供了输入法应用与系统输入法框架之间的交互能力。<br> <br>本模块是输入法应用的服务端接口，定义了输入法应用在运行期间所需的全部开放能力，包括输入法生命周期管理、软键盘面板的创建与控制、文本编辑操作（插入、删除、选中文本）、光标控制、物理键盘事件监听、安全模式管理、私有数据通信等。<br> <br>输入法应用通过本模块可以：1）订阅输入法绑定/解绑事件，感知编辑框的连接与断开；2）创建和管理软键盘面板（固定态、悬浮态、候选态）及状态栏面板，控制面板的显示、隐藏、大小调整、位置移动、沉浸模式等；3）通过InputClient对编辑框进行文本插入、删除、选中文本、移动光标、发送功能键和扩展编辑动作等操作；4）通过KeyboardDelegate监听物理键盘按键事件、光标位置变化、文本选择变化、文本内容变化、编辑框属性变化等；5）管理安全模式（基础模式/完全访问模式），支持隐私面板设置；6）与编辑框应用进行私有数据通信和自定义消息通信。<br> <br>当开发输入法应用时使用本模块。本模块需在InputMethodExtensionAbility中使用，适用于系统输入法开发、第三方输入法开发、自定义键盘布局等场景。<br> <br>本模块的核心开放能力由以下关键Interface承载：<br>

| Interface/Class | 说明 |  
|---|---|  
| InputMethodAbility | 输入法能力对象，是输入法应用的核心入口。提供输入法生命周期事件订阅（绑定/解绑/键盘显示隐藏/子类型切换/安全模式变化等）、面板创建与销毁、安全模式获取等能力。通过`getInputMethodAbility()`获取实例。 |  
| KeyboardDelegate | 键盘代理对象，提供物理键盘按键事件监听、光标位置变化监听、文本选择变化监听、文本内容变化监听、编辑框属性变化监听等能力。通过`getKeyboardDelegate()`获取实例。 |  
| InputClient | 输入客户端对象，提供对编辑框的文本操作能力，包括插入文本、删除文本（前删/后删）、获取光标前后文本、移动光标、选中文本、发送功能键和扩展编辑动作、设置预览文本、发送私有数据、自定义消息通信等。通过订阅`inputStart`事件在回调中获取实例。 |  
| KeyboardController | 键盘控制器对象，提供隐藏键盘、退出当前输入类型等能力。通过订阅`inputStart`事件在回调中获取实例。 |  
| Panel | 输入法面板对象，提供面板页面内容加载、大小调整、位置移动、显示/隐藏、面板状态切换、隐私模式设置、沉浸模式与效果设置、面板矩形区域预设置、热区更新等能力。通过`createPanel()`获取实例。 |  
| MessageHandler | 自定义通信对象，用于接收编辑框应用发送的自定义通信数据，并提供终止通知回调。通过`InputClient.recvMessage()`注册。 |<br> <br>输入法应用的典型使用流程涉及多个API的组合调用，核心流程为：获取InputMethodAbility实例 -> 订阅inputStart事件 -> 在回调中获取KeyboardController和InputClient -> 创建Panel -> 加载面板页面内容 -> 通过InputClient操作编辑框文本 -> 通过KeyboardController控制键盘显隐。<br> <br>```javascript <br>以下为阐述调用逻辑的伪代码<br> <br>// 1. 获取输入法能力对象<br>let inputMethodAbility = inputMethodEngine.getInputMethodAbility(); <br> <br>// 2. 获取键盘代理对象，监听物理键盘和编辑框变化事件<br>let keyboardDelegate = inputMethodEngine.getKeyboardDelegate(); <br>keyboardDelegate.on('keyDown', (event) =&gt; {<br> return true; <br>}); <br>keyboardDelegate.on('cursorContextChange', (x, y, height) =&gt; {<br> // do something <br>}); <br>keyboardDelegate.on('selectionChange', (oldBegin, oldEnd, newBegin, newEnd) =&gt; {<br> // do something <br>}); <br> <br>// 3. 订阅输入法绑定事件，获取KeyboardController和InputClient <br>inputMethodAbility.on('inputStart', (kbController, inputClient) =&gt; {<br> <br> // 4. 创建输入法面板<br> let panelInfo = { type: inputMethodEngine.PanelType.SOFT_KEYBOARD, flag: inputMethodEngine.PanelFlag.FLG_FIXED }; <br> let panel = inputMethodAbility.createPanel(context, panelInfo); <br> <br> // 5. 加载面板页面内容<br> panel.setUiContent('pages/Index'); <br> <br> // 6. 显示面板<br> panel.show(); <br> <br> // 7. 通过InputClient操作编辑框<br> inputClient.insertText('Hello'); <br> inputClient.deleteForward(1); <br> inputClient.moveCursor(inputMethodEngine.CURSOR_RIGHT); <br> <br> // 8. 通过KeyboardController隐藏键盘<br> kbController.hide(); <br>}); <br> <br>// 9. 订阅输入法解绑事件<br>inputMethodAbility.on('inputStop', () =&gt; {<br> // 销毁面板<br> inputMethodAbility.destroyPanel(panel); <br>}); <br>``` <br> <br> ## 导入模块<br> <br>```ts <br>import { inputMethodEngine } from '@kit.IMEKit'; <br>``` <br> <br> ## 常量<br> <br>功能键常量值、编辑框常量值及光标常量值，用于输入法应用识别编辑框类型、回车键功能、光标移动方向等属性。输入法应用可根据这些常量值调整键盘布局和输入行为，例如：根据编辑框类型（PATTERN_TEXT/PATTERN_NUMBER等）切换不同的键盘布局，根据回车键功能（ENTER_KEY_TYPE_SEARCH/ENTER_KEY_TYPE_SEND等）调整回车键的显示文本和图标。<br> <br>以下常量按功能分为三类：<br> <br>- 功能键常量（ENTER_KEY_TYPE系列）：定义编辑框回车键的功能类型，输入法应用可根据功能键类型在软键盘上显示对应的按键标签（如"搜索""发送"等）。<br>- 编辑框常量（PATTERN/OPTION/FLAG/DISPLAY_MODE系列）：定义编辑框的输入类型、输入属性、状态标识和显示模式，输入法应用据此调整键盘布局和输入策略。<br>- 光标常量（CURSOR系列）：定义光标移动方向，用于moveCursor和[moveCursorSync](arkts-ime-inputmethodengine-inputclient-i.md#movecursorsync)接口指定光标移动方向。

**起始版本：** 8

<!--Device-unnamed-declare namespace inputMethodEngine--><!--Device-unnamed-declare namespace inputMethodEngine-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

## 导入模块

```TypeScript
import { inputMethodEngine } from '@kit.IMEKit';
```

## 汇总

### 函数

| 名称 | 说明 |
| --- | --- |
| [getInputMethodAbility](arkts-ime-inputmethodengine-getinputmethodability-f.md#getinputmethodability-1) | 获取输入法能力对象实例[InputMethodAbility](arkts-ime-inputmethodengine-inputmethodability-i.md)，仅支持输入法应用调用。<br> <br>输入法应用获取该实例后，可订阅软键盘显示/隐藏请求事件、创建/销毁输入法面板等。 |
| [getKeyboardDelegate](arkts-ime-inputmethodengine-getkeyboarddelegate-f.md#getkeyboarddelegate-1) | 获取客户端编辑事件监听代理实例[KeyboardDelegate](arkts-ime-inputmethodengine-keyboarddelegate-i.md)（键盘代理对象）。<br> <br>输入法应用获取该实例后，可订阅物理键盘按键事件、选中文本变化事件等。 |
| [getProxyInputMethodAbility](arkts-ime-inputmethodengine-getproxyinputmethodability-f.md#getproxyinputmethodability-1) | 获取一个[ProxyInputMethodAbility](arkts-ime-inputmethodengine-proxyinputmethodability-i.md)实例。调用者不能是输入法扩展；<br> <br>作为代理输入法的调用者可以使用获得的实例订阅输入开始事件等。 |
| [getProxyKeyboardDelegate](arkts-ime-inputmethodengine-getproxykeyboarddelegate-f.md#getproxykeyboarddelegate-1) | 获取一个[ProxyKeyboardDelegate](arkts-ime-inputmethodengine-proxykeyboarddelegate-i.md)实例。调用者不能是输入法扩展；<br> <br>作为代理输入法的调用者可以使用实例订阅一个物理键盘事件，文本选择改变事件，以及更多。 |
| [registerInAppProxyIme](arkts-ime-inputmethodengine-registerinappproxyime-f.md#registerinappproxyime-1) | 注册代理输入法。当同进程内的编辑框获焦、触发输入法绑定，且匹配**RegisterOptions**中指定的选项时，该代理输入法激活。 |
| [unregisterInAppProxyIme](arkts-ime-inputmethodengine-unregisterinappproxyime-f.md#unregisterinappproxyime-1) | 取消由 [registerInAppProxyIme](arkts-ime-inputmethodengine-registerinappproxyime-f.md) 注册的代理输入法。此 API 具有幂等性：即使未注册任何代理，它也会返回成功。 |
| [createKeyboardDelegate](arkts-ime-inputmethodengine-createkeyboarddelegate-f.md#createkeyboarddelegate-1) | 获取客户端编辑事件监听代理实例[KeyboardDelegate](arkts-ime-inputmethodengine-keyboarddelegate-i.md)。输入法应用获取该实例后，可订阅物理键盘按键事件、选中文本变化事件等。<br> <br> |
| [getInputMethodEngine](arkts-ime-inputmethodengine-getinputmethodengine-f.md#getinputmethodengine-1) | 获取输入法应用客户端实例[InputMethodEngine](arkts-ime-inputmethodengine-inputmethodengine-i.md)（输入法引擎）。<br> <br>输入法应用获取该实例后，可订阅软键盘显示/隐藏请求事件等。<br> <br> |

### 接口

| 名称 | 说明 |
| --- | --- |
| [AttachOptions](arkts-ime-inputmethodengine-attachoptions-i.md) | 绑定输入法时的附加选项。 |
| [EditorAttribute](arkts-ime-inputmethodengine-editorattribute-i.md) | 编辑框属性值。 |
| [EnhancedPanelRect](arkts-ime-inputmethodengine-enhancedpanelrect-i.md) | 增强的输入法面板位置、大小信息，包含自定义避让区域、自定义热区。 |
| [ImmersiveEffect](arkts-ime-inputmethodengine-immersiveeffect-i.md) | 沉浸效果。 |
| [InputClient](arkts-ime-inputmethodengine-inputclient-i.md) | InputClient是输入法客户端对象，代表当前绑定到输入法应用的编辑框客户端。InputClient实例通过InputMethodAbility的[on('inputStart')](arkts-ime-inputmethodengine-inputmethodability-i.md#oninputstart)事件回调获取，每个绑定事件对应一个InputClient实例，输入法应用通过该实例与编辑框进行文本交互。<br> <br>核心功能概述：<br> <br>- 文本获取：通过[getForward](arkts-ime-inputmethodengine-inputclient-i.md#getforward) /[getForwardSync](arkts-ime-inputmethodengine-inputclient-i.md#getforwardsync)获取光标前的文本，通过[getBackward](arkts-ime-inputmethodengine-inputclient-i.md#getbackward)/ [getBackwardSync](arkts-ime-inputmethodengine-inputclient-i.md#getbackwardsync)获取光标后的文本，用于分析已输入内容并提供智能补全。<br>- 文本编辑：通过[insertText](arkts-ime-inputmethodengine-inputclient-i.md#inserttext-1)/ [insertTextSync](arkts-ime-inputmethodengine-inputclient-i.md#inserttextsync)插入文本，通过[deleteForward](arkts-ime-inputmethodengine-inputclient-i.md#deleteforward)/ [deleteForwardSync](arkts-ime-inputmethodengine-inputclient-i.md#deleteforwardsync)删除光标前的文本，通过[deleteBackward](arkts-ime-inputmethodengine-inputclient-i.md#deletebackward) /[deleteBackwardSync](arkts-ime-inputmethodengine-inputclient-i.md#deletebackwardsync)删除光标后的文本。<br>- 功能键与光标：通过[sendKeyFunction](arkts-ime-inputmethodengine-inputclient-i.md#sendkeyfunction)发送功能键（如回车键），通过[moveCursor](arkts-ime-inputmethodengine-inputclient-i.md#movecursor)/ [moveCursorSync](arkts-ime-inputmethodengine-inputclient-i.md#movecursorsync)移动光标。<br>- 选区操作：通过[selectByRange](arkts-ime-inputmethodengine-inputclient-i.md#selectbyrange-1)/ [selectByRangeSync](arkts-ime-inputmethodengine-inputclient-i.md#selectbyrangesync)按范围选中文本，通过[selectByMovement](arkts-ime-inputmethodengine-inputclient-i.md#selectbymovement-1) /[selectByMovementSync](arkts-ime-inputmethodengine-inputclient-i.md#selectbymovementsync)按方向选中文本。<br>- 编辑框属性：通过[getEditorAttribute](arkts-ime-inputmethodengine-inputclient-i.md#geteditorattribute-1) /[getEditorAttributeSync](arkts-ime-inputmethodengine-inputclient-i.md#geteditorattributesync)获取编辑框属性信息（输入类型、回车键类型等），据此调整键盘布局。<br>- 文本预览：通过[setPreviewText](arkts-ime-inputmethodengine-inputclient-i.md#setpreviewtext)/ [setPreviewTextSync](arkts-ime-inputmethodengine-inputclient-i.md#setpreviewtextsync)设置预览文本，通过[finishTextPreview](arkts-ime-inputmethodengine-inputclient-i.md#finishtextpreview)/ [finishTextPreviewSync](arkts-ime-inputmethodengine-inputclient-i.md#finishtextpreviewsync)结束文本预览。<br>- 私有通信：通过[sendPrivateCommand](arkts-ime-inputmethodengine-inputclient-i.md#sendprivatecommand)向应用发送私有命令，通过[sendMessage](arkts-ime-inputmethodengine-inputclient-i.md#sendmessage)/ [recvMessage](arkts-ime-inputmethodengine-inputclient-i.md#recvmessage)进行消息通信。<br> <br>注意事项：<br> <br>- InputClient实例与当前绑定的编辑框关联，当编辑框失去焦点或输入法解绑时，该实例可能失效。<br>- 同名Sync后缀接口为同步接口，阻塞主线程，容易影响UI交互，需谨慎使用。<br> <br>下列API均需使用[on('inputStart')](arkts-ime-inputmethodengine-inputmethodability-i.md#oninputstart)获取到InputClient实例后，通过实例调用。 |
| [InputMethodAbility](arkts-ime-inputmethodengine-inputmethodability-i.md) | InputMethodAbility是输入法应用的核心能力对象，提供输入法生命周期管理、面板创建与销毁、事件订阅等功能。输入法应用通过[getInputMethodAbility](arkts-ime-inputmethodengine-getinputmethodability-f.md)获取该实例。<br> <br>核心功能概述：<br> <br>- 生命周期事件订阅：通过on('inputStart')订阅输入法绑定事件获取[KeyboardController](arkts-ime-inputmethodengine-keyboardcontroller-i.md)和[InputClient](arkts-ime-inputmethodengine-inputclient-i.md)实例，通过on('inputStop')订阅输入法解绑事件，通过on('keyboardShow'&#124;'keyboardHide')订阅软键盘显示/隐藏事件。<br>- 面板管理：通过[createPanel](arkts-ime-inputmethodengine-inputmethodability-i.md#createpanel-1)创建输入法面板，通过[destroyPanel](arkts-ime-inputmethodengine-inputmethodability-i.md#destroypanel-1)销毁面板。createPanel与destroyPanel需配对调用，防止资源泄漏。<br>- 子类型与安全模式：通过on('setSubtype')订阅输入法子类型变化事件，通过on('securityModeChange')订阅安全模式变化事件，通过[getSecurityMode](arkts-ime-inputmethodengine-inputmethodability-i.md#getsecuritymode)获取当前安全模式。<br>- 私有通信：通过on('privateCommand')订阅应用私有数据事件，用于输入法应用与绑定应用之间的私有数据交互。<br>- 屏幕与窗口信息：通过on('setCallingWindow')订阅调用方窗口变化事件，通过on('callingDisplayDidChange')订阅屏幕ID变化事件，通过on('discardTypingText')订阅丢弃文本事件。<br> <br>典型调用顺序：<br> <br>1. 输入法应用在[InputMethodExtensionAbility](arkts-ime-inputmethodextensionability-c.md)的onCreate生命周期中调用getInputMethodAbility()获取实例。<br>2. 订阅on('inputStart')事件，在回调中获取KeyboardController和InputClient实例。<br>3. 在on('inputStart')回调中调用createPanel()创建面板，并调用panel.setUiContent()加载键盘页面。<br>4. 订阅on('keyboardShow'&#124;'keyboardHide')事件，在回调中调用panel.show()/panel.hide()显示/隐藏面板。<br>5. 在InputMethodExtensionAbility的onDestroy生命周期中调用destroyPanel()销毁面板，取消所有事件订阅。 |
| [InputMethodRichText](arkts-ime-inputmethodengine-inputmethodrichtext-i.md) | 定义富文本。 |
| [KeyboardArea](arkts-ime-inputmethodengine-keyboardarea-i.md) | 面板中的键盘区域。 |
| [KeyboardController](arkts-ime-inputmethodengine-keyboardcontroller-i.md) | 下列API均需使用[on('inputStart')](arkts-ime-inputmethodengine-inputmethodability-i.md#oninputstart)获取到KeyboardController实例后，通过实例调用。 |
| [KeyboardDelegate](arkts-ime-inputmethodengine-keyboarddelegate-i.md) | KeyboardDelegate是键盘事件监听代理对象，用于输入法应用监听物理键盘按键事件和编辑框文本/光标/选区变化事件。输入法应用通过[getKeyboardDelegate](arkts-ime-inputmethodengine-getkeyboarddelegate-f.md)获取该实例。<br>核心功能概述：<br> <br>- 物理键盘按键事件：通过on('keyDown'&#124;'keyUp')订阅物理按键的按下/抬起事件，通过on('keyEvent')订阅更完整的按键事件（含组合键信息）。callback返回true表示按键事件被消费，返回false表示不消费。<br>- 光标与选区变化事件：通过on('cursorContextChange')订阅光标位置变化事件，通过on('selectionChange')订阅文本选区变化事件。输入法应用可根据这些事件调整候选词位置或输入策略。<br>- 文本变化事件：通过on('textChange')订阅编辑框文本内容变化事件，输入法应用可据此更新候选词或输入建议。<br>- 编辑框属性变化事件：通过on('editorAttributeChanged')订阅编辑框属性变化事件，输入法应用可根据编辑框属性变化动态调整键盘布局。<br> <br>使用场景：<br> <br>- 开发物理键盘快捷键处理功能时，订阅on('keyDown'&#124;'keyUp')或on('keyEvent')事件拦截特定按键。<br>- 需要根据编辑框实时状态（光标、选区、文本、属性）调整输入法行为时，订阅对应的on事件。<br> <br>下列API均需使用[getKeyboardDelegate](arkts-ime-inputmethodengine-getkeyboarddelegate-f.md)获取到KeyboardDelegate实例后，通过实例调用。 |
| [KeyEvent](arkts-ime-inputmethodengine-keyevent-i.md) | 按键属性值。 |
| [MessageHandler](arkts-ime-inputmethodengine-messagehandler-i.md) | 自定义通信对象。<br> <br> |
| [Movement](arkts-ime-inputmethodengine-movement-i.md) | 选中文本时，光标移动的方向 |
| [Panel](arkts-ime-inputmethodengine-panel-i.md) | Panel是输入法面板对象，提供面板页面加载、显示/隐藏、尺寸调整、位置移动、模式切换等功能。Panel实例通过InputMethodAbility的[createPanel](arkts-ime-inputmethodengine-inputmethodability-i.md#createpanel-1)接口获取，使用完毕后需调用[destroyPanel](arkts-ime-inputmethodengine-inputmethodability-i.md#destroypanel-1)销毁以释放资源。createPanel与destroyPanel必须配对调用。<br> <br>核心功能概述：<br> <br>- 页面加载：通过[setUiContent](arkts-ime-inputmethodengine-panel-i.md#setuicontent-1)为面板加载键盘页面内容，支持加载普通页面和与LocalStorage关联的页面。<br>- 显示与隐藏：通过[show](arkts-ime-inputmethodengine-panel-i.md#show-1)显示面板，通过[hide](arkts-ime-inputmethodengine-panel-i.md#hide-1)隐藏面板。面板的显示/隐藏也可通过订阅on('show')/on('hide')事件监听状态变化。<br>- 尺寸与位置调整：通过[resize](arkts-ime-inputmethodengine-panel-i.md#resize)调整面板尺寸，通过[moveTo](arkts-ime-inputmethodengine-panel-i.md#moveto)移动面板位置，通过[startMoving](arkts-ime-inputmethodengine-panel-i.md#startmoving)拖拽移动面板，通过[adjustPanelRect](arkts-ime-inputmethodengine-panel-i.md#adjustpanelrect-1)/ [updatePanelRect](arkts-ime-inputmethodengine-panel-i.md#updatepanelrect-1)/ [updateRegion](arkts-ime-inputmethodengine-panel-i.md#updateregion)调整面板区域。<br>- 模式设置：通过[changeFlag](arkts-ime-inputmethodengine-panel-i.md#changeflag)切换面板固定态/浮动态，通过[setPrivacyMode](arkts-ime-inputmethodengine-panel-i.md#setprivacymode)设置隐私模式，通过[setImmersiveMode](arkts-ime-inputmethodengine-panel-i.md#setimmersivemode)/ [getImmersiveMode](arkts-ime-inputmethodengine-panel-i.md#getimmersivemode)设置/获取沉浸模式。<br>- 事件监听：通过on('show')/on('hide')/on('sizeChange')监听面板状态变化事件。<br> <br>面板生命周期：<br> <br>1. 在InputMethodAbility的[createPanel](arkts-ime-inputmethodengine-inputmethodability-i.md#createpanel-1)中创建Panel实例并指定面板类型和标志位。<br>2. 调用[setUiContent](arkts-ime-inputmethodengine-panel-i.md#setuicontent-1)加载键盘页面内容。<br>3. 调用[show](arkts-ime-inputmethodengine-panel-i.md#show-1)显示面板，用户可交互。<br>4. 根据需要调用resize、moveTo、changeFlag等接口动态调整面板。<br>5. 使用完毕后调用[destroyPanel](arkts-ime-inputmethodengine-inputmethodability-i.md#destroypanel-1)销毁面板，释放资源。<br> <br>下列API均需使用[createPanel](arkts-ime-inputmethodengine-inputmethodability-i.md#createpanel-1)获取到Panel实例后，通过实例调用。destroyPanel成功销毁后，不得复用该实例，应创建并使用新的面板。 |
| [PanelInfo](arkts-ime-inputmethodengine-panelinfo-i.md) | 输入法面板属性。 |
| [PanelRect](arkts-ime-inputmethodengine-panelrect-i.md) | 输入法面板位置大小信息。 |
| [PreviewTextStyle](arkts-ime-inputmethodengine-previewtextstyle-i.md) | 预上屏文本的样式。 |
| [ProxyInputMethodAbility](arkts-ime-inputmethodengine-proxyinputmethodability-i.md) | 在以下API示例中，您必须首先使用[getProxyInputMethodAbility](arkts-ime-inputmethodengine-getproxyinputmethodability-f.md)来获取一个**ProxyInputMethodAbility**实例，然后使用获取到的实例调用接口。 |
| [ProxyKeyboardController](arkts-ime-inputmethodengine-proxykeyboardcontroller-i.md) | 您必须首先使用[onInputStart](arkts-ime-inputmethodengine-proxyinputmethodability-i.md#oninputstart)获取一个**ProxyKeyboardController**实例，然后使用该实例调用以下接口。 |
| [ProxyKeyboardDelegate](arkts-ime-inputmethodengine-proxykeyboarddelegate-i.md) | 在以下API示例中，您必须首先使用[getProxyKeyboardDelegate](arkts-ime-inputmethodengine-getproxykeyboarddelegate-f.md)获取一个**ProxyKeyboardDelegate**实例，然后使用获取到的实例调用接口。 |
| [ProxyTextInputClient](arkts-ime-inputmethodengine-proxytextinputclient-i.md) | 在以下API示例中，您必须首先使用[onInputStart](arkts-ime-inputmethodengine-proxyinputmethodability-i.md#oninputstart)获取**ProxyTextInputClient**实例，然后使用获取的实例调用API。 |
| [Range](arkts-ime-inputmethodengine-range-i.md) | 选中的文本范围。 |
| [RegisterOptions](arkts-ime-inputmethodengine-registeroptions-i.md) | 定义代理输入法注册选项。 |
| [RichTextSpan](arkts-ime-inputmethodengine-richtextspan-i.md) | 定义富文本中的跨度。 |
| [SystemPanelInsets](arkts-ime-inputmethodengine-systempanelinsets-i.md) | 输入法软键盘相对系统面板的偏移区域。 |
| [WindowInfo](arkts-ime-inputmethodengine-windowinfo-i.md) | 窗口信息。 |
| [InputMethodEngine](arkts-ime-inputmethodengine-inputmethodengine-i.md) |  |
| [TextInputClient](arkts-ime-inputmethodengine-textinputclient-i.md) | 下列API示例中都需使用[on('inputStart')](arkts-ime-inputmethodengine-inputmethodengine-i.md#oninputstart)回调获取到TextInputClient实例，再通过此实例调用对应方法。<br> <br> |

<!--Del-->
### 接口（系统接口）

| 名称 | 说明 |
| --- | --- |
| [EditorAttribute](arkts-ime-inputmethodengine-editorattribute-i-sys.md) | 编辑框属性值。 |
| [ImmersiveEffect](arkts-ime-inputmethodengine-immersiveeffect-i-sys.md) | 沉浸效果。 |
| [Panel](arkts-ime-inputmethodengine-panel-i-sys.md) | Panel是输入法面板对象，提供面板页面加载、显示/隐藏、尺寸调整、位置移动、模式切换等功能。Panel实例通过InputMethodAbility的[createPanel](arkts-ime-inputmethodengine-inputmethodability-i.md#createpanel-1)接口获取，使用完毕后需调用[destroyPanel](arkts-ime-inputmethodengine-inputmethodability-i.md#destroypanel-1)销毁以释放资源。createPanel与destroyPanel必须配对调用。<br> <br>核心功能概述：<br> <br>- 页面加载：通过[setUiContent](arkts-ime-inputmethodengine-panel-i.md#setuicontent-1)为面板加载键盘页面内容，支持加载普通页面和与LocalStorage关联的页面。<br>- 显示与隐藏：通过[show](arkts-ime-inputmethodengine-panel-i.md#show-1)显示面板，通过[hide](arkts-ime-inputmethodengine-panel-i.md#hide-1)隐藏面板。面板的显示/隐藏也可通过订阅on('show')/on('hide')事件监听状态变化。<br>- 尺寸与位置调整：通过[resize](arkts-ime-inputmethodengine-panel-i.md#resize)调整面板尺寸，通过[moveTo](arkts-ime-inputmethodengine-panel-i.md#moveto)移动面板位置，通过[startMoving](arkts-ime-inputmethodengine-panel-i.md#startmoving)拖拽移动面板，通过[adjustPanelRect](arkts-ime-inputmethodengine-panel-i.md#adjustpanelrect-1)/ [updatePanelRect](arkts-ime-inputmethodengine-panel-i.md#updatepanelrect-1)/ [updateRegion](arkts-ime-inputmethodengine-panel-i.md#updateregion)调整面板区域。<br>- 模式设置：通过[changeFlag](arkts-ime-inputmethodengine-panel-i.md#changeflag)切换面板固定态/浮动态，通过[setPrivacyMode](arkts-ime-inputmethodengine-panel-i.md#setprivacymode)设置隐私模式，通过[setImmersiveMode](arkts-ime-inputmethodengine-panel-i.md#setimmersivemode)/ [getImmersiveMode](arkts-ime-inputmethodengine-panel-i.md#getimmersivemode)设置/获取沉浸模式。<br>- 事件监听：通过on('show')/on('hide')/on('sizeChange')监听面板状态变化事件。<br> <br>面板生命周期：<br> <br>1. 在InputMethodAbility的[createPanel](arkts-ime-inputmethodengine-inputmethodability-i.md#createpanel-1)中创建Panel实例并指定面板类型和标志位。<br>2. 调用[setUiContent](arkts-ime-inputmethodengine-panel-i.md#setuicontent-1)加载键盘页面内容。<br>3. 调用[show](arkts-ime-inputmethodengine-panel-i.md#show-1)显示面板，用户可交互。<br>4. 根据需要调用resize、moveTo、changeFlag等接口动态调整面板。<br>5. 使用完毕后调用[destroyPanel](arkts-ime-inputmethodengine-inputmethodability-i.md#destroypanel-1)销毁面板，释放资源。<br> <br>下列API均需使用[createPanel](arkts-ime-inputmethodengine-inputmethodability-i.md#createpanel-1)获取到Panel实例后，通过实例调用。destroyPanel成功销毁后，不得复用该实例，应创建并使用新的面板。 |
<!--DelEnd-->

### 类型

| 名称 | 说明 |
| --- | --- |
| [CommandDataType](arkts-ime-inputmethodengine-commanddatatype-t.md) | 表示私有数据类型，接口参数具体类型根据其功能而定。 |
| [CursorContextChangeCallback](arkts-ime-inputmethodengine-cursorcontextchangecallback-t.md) | 光标上下文变化（cursorContextChange）事件的回调函数类型，用于定义该事件触发时执行的回调函数格式。 |
| [InputKeyEventCallback](arkts-ime-inputmethodengine-inputkeyeventcallback-t.md) | 按键事件（keyEvent）的回调函数类型，用于定义keyEvent事件触发时执行的回调函数格式。 |
| [ProxyInputStartCallback](arkts-ime-inputmethodengine-proxyinputstartcallback-t.md) | 为代理输入法提供“inputStart”的回调。 |
| [SelectionChangeCallback](arkts-ime-inputmethodengine-selectionchangecallback-t.md) | 文本选择范围变化（selectionChange）事件的回调函数类型，用于定义该事件触发时执行的回调函数格式。 |
| [SizeChangeCallback](arkts-ime-inputmethodengine-sizechangecallback-t.md) | 当输入法面板大小变化时触发的回调。 |

<!--Del-->
### 类型（系统接口）

| 名称 | 说明 |
| --- | --- |
| [SizeUpdateCallback](arkts-ime-inputmethodengine-sizeupdatecallback-t-sys.md) | 当输入法面板大小变化时触发的回调。 |
<!--DelEnd-->

### 枚举

| 名称 | 说明 |
| --- | --- |
| [CapitalizeMode](arkts-ime-inputmethodengine-capitalizemode-e.md) | 枚举，定义了文本首字母大写的不同模式。<br> |
| [Direction](arkts-ime-inputmethodengine-direction-e.md) | 光标的移动方向。 |
| [ExtendAction](arkts-ime-inputmethodengine-extendaction-e.md) | 编辑框中文本的扩展编辑操作类型，如剪切、复制等。 |
| [GradientMode](arkts-ime-inputmethodengine-gradientmode-e.md) | 枚举，输入法渐变模式。<br> |
| [ImmersiveMode](arkts-ime-inputmethodengine-immersivemode-e.md) | 枚举，输入法沉浸模式。<br> |
| [PanelFlag](arkts-ime-inputmethodengine-panelflag-e.md) | 输入法面板状态类型枚举。<br> |
| [PanelType](arkts-ime-inputmethodengine-paneltype-e.md) | 输入法面板类型枚举。<br> |
| [RequestKeyboardReason](arkts-ime-inputmethodengine-requestkeyboardreason-e.md) | 枚举，请求键盘输入的原因。<br> |
| [SecurityMode](arkts-ime-inputmethodengine-securitymode-e.md) | 输入法的安全模式，如BASIC或FULL。 |
| [SpanType](arkts-ime-inputmethodengine-spantype-e.md) | 枚举，富文本中span的类型。<br> <br> |
| [UnderlineStyle](arkts-ime-inputmethodengine-underlinestyle-e.md) | 枚举预上屏文本的下划线样式。 |

<!--Del-->
### 枚举（系统接口）

| 名称 | 说明 |
| --- | --- |
| [FluidLightMode](arkts-ime-inputmethodengine-fluidlightmode-e-sys.md) | 枚举，输入法流光模式。<br> |
<!--DelEnd-->

### 常量

| 名称 | 说明 |
| --- | --- |
| [CURSOR_DOWN](arkts-ime-inputmethodengine-con.md#cursor_down) | 光标下移。 |
| [CURSOR_LEFT](arkts-ime-inputmethodengine-con.md#cursor_left) | 光标左移。 |
| [CURSOR_RIGHT](arkts-ime-inputmethodengine-con.md#cursor_right) | 光标右移。 |
| [CURSOR_UP](arkts-ime-inputmethodengine-con.md#cursor_up) | 光标上移。 |
| [DISPLAY_MODE_FULL](arkts-ime-inputmethodengine-con.md#display_mode_full) | 编辑框显示为全屏。 |
| [DISPLAY_MODE_PART](arkts-ime-inputmethodengine-con.md#display_mode_part) | 编辑框显示为半屏。 |
| [ENTER_KEY_TYPE_DONE](arkts-ime-inputmethodengine-con.md#enter_key_type_done) | “回车”功能键。 |
| [ENTER_KEY_TYPE_GO](arkts-ime-inputmethodengine-con.md#enter_key_type_go) | “前往”功能键。 |
| [ENTER_KEY_TYPE_NEWLINE](arkts-ime-inputmethodengine-con.md#enter_key_type_newline) | “换行”功能键。 |
| [ENTER_KEY_TYPE_NEXT](arkts-ime-inputmethodengine-con.md#enter_key_type_next) | “下一个”功能键。 |
| [ENTER_KEY_TYPE_NONE](arkts-ime-inputmethodengine-con.md#enter_key_type_none) | Enter键没有特定的行为。固定为1。取值限定为整数。 |
| [ENTER_KEY_TYPE_PREVIOUS](arkts-ime-inputmethodengine-con.md#enter_key_type_previous) | “前一个”功能键。 |
| [ENTER_KEY_TYPE_SEARCH](arkts-ime-inputmethodengine-con.md#enter_key_type_search) | “搜索”功能键。 |
| [ENTER_KEY_TYPE_SEND](arkts-ime-inputmethodengine-con.md#enter_key_type_send) | “发送”功能键。 |
| [ENTER_KEY_TYPE_UNSPECIFIED](arkts-ime-inputmethodengine-con.md#enter_key_type_unspecified) | 无功能键。 |
| [FLAG_SELECTING](arkts-ime-inputmethodengine-con.md#flag_selecting) | 编辑框处于选择状态。 |
| [FLAG_SINGLE_LINE](arkts-ime-inputmethodengine-con.md#flag_single_line) | 编辑框为单行。 |
| [OPTION_ASCII](arkts-ime-inputmethodengine-con.md#option_ascii) | 允许输入ASCII值。 |
| [OPTION_AUTO_CAP_CHARACTERS](arkts-ime-inputmethodengine-con.md#option_auto_cap_characters) | 自动将字符首字母大写。 |
| [OPTION_AUTO_CAP_SENTENCES](arkts-ime-inputmethodengine-con.md#option_auto_cap_sentences) | 自动将句子首字母大写。 |
| [OPTION_AUTO_WORDS](arkts-ime-inputmethodengine-con.md#option_auto_words) | 允许输入单词。 |
| [OPTION_MULTI_LINE](arkts-ime-inputmethodengine-con.md#option_multi_line) | 允许输入多行。 |
| [OPTION_NO_FULLSCREEN](arkts-ime-inputmethodengine-con.md#option_no_fullscreen) | 半屏样式。 |
| [OPTION_NONE](arkts-ime-inputmethodengine-con.md#option_none) | 不指定编辑框输入属性。 |
| [PATTERN_DATETIME](arkts-ime-inputmethodengine-con.md#pattern_datetime) | 日期编辑框。 |
| [PATTERN_EMAIL](arkts-ime-inputmethodengine-con.md#pattern_email) | 邮件编辑框。 |
| [PATTERN_MULTILINE](arkts-ime-inputmethodengine-con.md#pattern_multiline) | 多行编辑框。固定为1。取值限定为整数。 |
| [PATTERN_NEW_PASSWORD](arkts-ime-inputmethodengine-con.md#pattern_new_password) | 新密码编辑框。 |
| [PATTERN_NULL](arkts-ime-inputmethodengine-con.md#pattern_null) | 无特殊性编辑框。 |
| [PATTERN_NUMBER](arkts-ime-inputmethodengine-con.md#pattern_number) | 数字编辑框。 |
| [PATTERN_NUMBER_DECIMAL](arkts-ime-inputmethodengine-con.md#pattern_number_decimal) | 带小数点的数字编辑框。 |
| [PATTERN_ONE_TIME_CODE](arkts-ime-inputmethodengine-con.md#pattern_one_time_code) | 验证码编辑框。 |
| [PATTERN_ONE_TIME_CODE_NUMBER](arkts-ime-inputmethodengine-con.md#pattern_one_time_code_number) | 数字验证码编辑框。固定为15。取值限定为整数。 |
| [PATTERN_PASSWORD](arkts-ime-inputmethodengine-con.md#pattern_password) | 密码编辑框。 |
| [PATTERN_PASSWORD_NUMBER](arkts-ime-inputmethodengine-con.md#pattern_password_number) | 数字密码编辑框。 |
| [PATTERN_PASSWORD_SCREEN_LOCK](arkts-ime-inputmethodengine-con.md#pattern_password_screen_lock) | 锁屏密码编辑框。 |
| [PATTERN_PHONE](arkts-ime-inputmethodengine-con.md#pattern_phone) | 电话号码编辑框。 |
| [PATTERN_TEXT](arkts-ime-inputmethodengine-con.md#pattern_text) | 文本编辑框。 |
| [PATTERN_URI](arkts-ime-inputmethodengine-con.md#pattern_uri) | 超链接编辑框。 |
| [PATTERN_USER_NAME](arkts-ime-inputmethodengine-con.md#pattern_user_name) | 用户名编辑框。 |
| [WINDOW_TYPE_INPUT_METHOD_FLOAT](arkts-ime-inputmethodengine-con.md#window_type_input_method_float) | 输入法应用窗口风格标识。 |
