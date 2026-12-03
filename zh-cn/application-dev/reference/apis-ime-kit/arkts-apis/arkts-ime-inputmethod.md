# @ohos.inputMethod(输入法框架)

@ohos.inputMethod模块是面向普通前台应用（如备忘录、短信、设置等应用）的输入法客户端模块，提供输入法控制和管理能力。<br> <br>本模块是输入法框架的客户端接口，为编辑框应用提供与输入法服务的交互能力，包括输入法绑定/解绑、软键盘显示/隐藏、输入法切换、输入法列表查询、编辑框属性与光标更新、文本选择与操作事件监听、自定义消息通信等。<br> <br>本模块提供两大核心能力集：1）通过`InputMethodController`实现编辑框应用与输入法之间的绑定、交互和事件监听——编辑框应用绑定输入法后可控制键盘显隐、更新光标和编辑属性、监听输入法发出的文本操作事件（插入、删除、选中文本、移动光标、发送功能键和扩展动作等），以及通过自定义消息通道与输入法应用双向通信；2）通过`InputMethodSetting`实现输入法管理——获取输入法列表、查询当前输入法及子类型、订阅输入法切换事件、切换输入法及子类型、查询面板显示状态等。<br> <br>当开发带有文本编辑框的应用（需要与输入法交互）或系统应用（需要管理输入法）时使用本模块。典型场景包括：应用中编辑框获取焦点时绑定输入法并显示键盘、编辑框失去焦点时解绑输入法并隐藏键盘、系统设置应用中切换和配置输入法等。<br> <br>本模块是IME Kit（输入法框架Kit）中的客户端控制模块，与IME Kit中的其他模块协同工作：<br> <br>- @ohos.inputMethodEngine：面向输入法应用的服务端模块，提供软键盘窗口创建、文本插入/删除、监听物理按键等能力。本模块（@ohos.inputMethod）发出的请求（如显示键盘、切换输入法）最终由@ ohos.inputMethodEngine侧的输入法应用响应和处理。<br>- @ohos.inputMethodList：提供输入法列表选择对话框的显示与管理能力。<br>- @ohos.inputMethod.Panel：定义输入法面板类型与状态信息，用于查询面板可见性等。<br> <br>典型的客户端应用（如备忘录、设置）与输入法交互的调用序列如下：<br> <br>1. 通过`inputMethod.getController()`获取客户端控制器实例`InputMethodController`。<br>2. 通过`InputMethodController.attach()`绑定输入法（对于自绘控件场景），或依赖系统原生编辑框自动绑定。<br>3. 通过`InputMethodController.showTextInput()`拉起软键盘，进入文本编辑状态。<br>4. 在编辑过程中，通过`updateCursor`、`changeSelection`、`updateAttribute`等接口向输入法同步编辑框状态。<br>5. 通过`InputMethodController.hideTextInput()`隐藏软键盘，退出编辑状态。<br>6. 通过`InputMethodController.detach()`解除与输入法的绑定。<br> <br>配对约束：<br> <br>- `attach`与`detach`必须配对使用，未detach而直接退出可能导致资源泄漏。<br>- `showTextInput`与`hideTextInput`必须配对使用，避免输入法状态不一致。<br> <br>本模块的核心开放能力由以下关键Interface承载：<br>

| Interface | 说明 |  
|---|---|  
| InputMethodController | 输入法控制器，编辑框应用与输入法交互的核心对象。提供绑定/解绑输入法（attach/detach）、显示/隐藏键盘（showTextInput/hideTextInput）、更新光标和编辑属性（updateCursor/updateAttribute/changeSelection）、监听输入法操作事件（insertText/deleteLeft/deleteRight/selectByRange/selectByMovement/moveCursor/sendFunctionKey/sendKeyboardStatus/handleExtendAction/setPreviewText/finishTextPreview）、自定义消息通信（sendMessage/recvMessage）、停止输入会话等能力。通过`getController()`获取实例。 |  
| InputMethodSetting | 输入法设置管理对象，提供输入法查询和管理能力。包括获取已启用/已禁用/全部输入法列表（getInputMethods/getAllInputMethods）、查询指定输入法的子类型列表（listInputMethodSubtype）、获取当前输入法及子类型、订阅输入法切换事件（on('imeChange')）、订阅面板显隐事件（on('imeShow')/on('imeHide')）、查询面板显示状态（isPanelShown）、启用/禁用输入法（enableInputMethod）、获取输入法自身启用状态（getInputMethodState）等。通过`getSetting()`获取实例。 | <br> <br>此外，本模块还定义了多个关键数据类型：<br>  
| 类型 | 说明 |  
|---|---|  
| [InputMethodProperty](arkts-ime-inputmethod-inputmethodproperty-i.md) | 输入法属性信息，描述一个输入法的名称、ID、标签、图标、启用状态等。 |
| [InputMethodSubtype](arkts-ime-inputmethodsubtype-i.md) | 输入法子类型，描述输入法的语言、模式等子类型属性。 |
| [TextConfig](arkts-ime-inputmethod-textconfig-i.md) | 编辑框文本配置，包含输入属性（InputAttribute）、光标信息（CursorInfo）、选区信息、窗口ID等。 |
| [InputAttribute](arkts-ime-inputmethod-inputattribute-i.md) | 输入属性，定义文本输入类型（TextInputType）和回车键类型（EnterKeyType）。 |
| [CursorInfo](arkts-ime-inputmethod-cursorinfo-i.md) | 光标信息，定义光标的位置和尺寸。 |
| MessageHandler | 自定义消息处理器，用于接收输入法应用发送的消息并提供终止通知。 |<br> <br>编辑框应用与输入法交互的典型流程涉及InputMethodController的多个API组合调用：获取控制器 -> 绑定输入法 -> 订阅输入法操作事件 -> 在回调中处理文本操作 -> 解绑输入法。<br> <br>  
> **说明：** <br>
> <br>
> 订阅输入法操作事件（如insertText、deleteLeft等）应在`attach`之前完成，避免事件遗漏。`attach`是编辑框应用使用输入法能力的前提，必须先绑定才能进行后续操作。

**起始版本：** 6

<!--Device-unnamed-declare namespace inputMethod--><!--Device-unnamed-declare namespace inputMethod-End-->

**系统能力：** SystemCapability.MiscServices.InputMethodFramework

## 导入模块

```TypeScript
import { inputMethod } from '@kit.IMEKit';
```

## 汇总

### 函数

| 名称 | 说明 |
| --- | --- |
| [getController](arkts-ime-inputmethod-getcontroller-f.md#getcontroller-1) | 获取客户端实例[InputMethodController](arkts-ime-inputmethod-inputmethodcontroller-i.md)。<br> <br>含义/功能：获取当前应用的输入法客户端控制器实例，用于后续与输入法进行交互（绑定、显示/隐藏键盘、同步编辑框状态等）。<br> <br>使用场景：当前台应用（如备忘录、聊天应用）需要控制输入法的显示/隐藏、绑定/解绑、同步编辑框信息时，必须先通过此接口获取InputMethodController实例。<br> <br>使用后效果：返回一个InputMethodController实例，后续可通过该实例调用attach、showTextInput、hideTextInput、detach等一系列接口与输入法交互。 |
| [getCurrentInputMethod](arkts-ime-inputmethod-getcurrentinputmethod-f.md#getcurrentinputmethod-1) | 使用同步方法获取当前输入法。<br> <br>含义/功能：获取当前正在使用的输入法属性信息。<br> <br>使用场景：当应用需要知道当前活跃的输入法是哪个（如判断输入法名称、获取输入法id用于后续切换操作）时使用。<br> <br>使用后效果：返回当前输入法的InputMethodProperty对象。 |
| [getCurrentInputMethodSubtype](arkts-ime-inputmethod-getcurrentinputmethodsubtype-f.md#getcurrentinputmethodsubtype-1) | 获取当前输入法的子类型。 |
| [getDefaultInputMethod](arkts-ime-inputmethod-getdefaultinputmethod-f.md#getdefaultinputmethod-1) | 获取默认输入法。 |
| [getSetting](arkts-ime-inputmethod-getsetting-f.md#getsetting-1) | 获取客户端设置实例[InputMethodSetting](arkts-ime-inputmethod-inputmethodsetting-i.md)。<br> <br>含义/功能：获取输入法设置实例，用于查询输入法列表、订阅输入法变化事件、查询面板可见性等配置管理操作。<br> <br>使用场景：当应用需要查询已安装/已激活输入法列表、订阅输入法切换事件、或显示输入法选择对话框时，必须先通过此接口获取InputMethodSetting实例。<br> <br>使用后效果：返回一个InputMethodSetting实例，后续可通过该实例调用getInputMethods、listInputMethodSubtype、on('imeChange')等接口。 |
| [getSystemInputMethodConfigAbility](arkts-ime-inputmethod-getsysteminputmethodconfigability-f.md#getsysteminputmethodconfigability-1) | 获取系统输入法设置界面Ability信息。 |
| [injectText](arkts-ime-inputmethod-injecttext-f.md#injecttext-1) | 将文本注入到前台应用程序的当前焦点编辑框中。该接口使用promise返回的结果。<br> <br>  > **注意** <br> <br> > 此接口仅在PC设备上支持。 |
| [injectTextSync](arkts-ime-inputmethod-injecttextsync-f.md#injecttextsync-1) | 将文本注入到前台应用程序的当前焦点编辑框中。<br> <br>  > **注意** <br> <br> > 此接口仅在PC设备上支持。 |
| [injectTextWithWindowId](arkts-ime-inputmethod-injecttextwithwindowid-f.md#injecttextwithwindowid-1) | 将文本注入到指定窗口所属应用程序的当前焦点编辑框中。使用promise异步回调。<br> <br>  > **注意** <br> > <br> > 此接口仅在PC设备上支持。<br> > <br> > 当目标窗口所在应用进程存在多个窗口时，若目标窗口为焦点窗口且该应用已与输入法绑定，仍可成功注入。 |
| [injectTextWithWindowIdSync](arkts-ime-inputmethod-injecttextwithwindowidsync-f.md#injecttextwithwindowidsync-1) | 将文本注入到指定窗口所属应用程序的当前焦点编辑框中。<br> <br>  > **注意** <br> > <br> > 此接口仅在PC设备上支持。<br> > <br> 当目标窗口所在应用进程存在多个窗口时，若目标窗口为焦点窗口且该应用已与输入法绑定，仍可成功注入。 |
| [offAttachmentDidFail](arkts-ime-inputmethod-offattachmentdidfail-f.md#offattachmentdidfail-1) | 取消订阅绑定失败事件。使用callback异步回调。 |
| [onAttachmentDidFail](arkts-ime-inputmethod-onattachmentdidfail-f.md#onattachmentdidfail-1) | 订阅绑定失败事件。使用callback异步回调。 |
| [setSimpleKeyboardEnabled](arkts-ime-inputmethod-setsimplekeyboardenabled-f.md#setsimplekeyboardenabled-1) | 编辑框应用设置简单键盘标志。 |
| [switchCurrentInputMethodAndSubtype](arkts-ime-inputmethod-switchcurrentinputmethodandsubtype-f.md#switchcurrentinputmethodandsubtype-1) | 切换至指定输入法的指定子类型，适用于跨输入法切换子类型。使用callback异步回调。 |
| [switchCurrentInputMethodAndSubtype](arkts-ime-inputmethod-switchcurrentinputmethodandsubtype-f.md#switchcurrentinputmethodandsubtype-2) | 切换至指定输入法的指定子类型，适用于跨输入法切换子类型。使用promise异步回调。 |
| [switchCurrentInputMethodSubtype](arkts-ime-inputmethod-switchcurrentinputmethodsubtype-f.md#switchcurrentinputmethodsubtype-1) | 切换当前输入法的子类型。使用callback异步回调。 |
| [switchCurrentInputMethodSubtype](arkts-ime-inputmethod-switchcurrentinputmethodsubtype-f.md#switchcurrentinputmethodsubtype-2) | 切换当前输入法的子类型。使用promise异步回调。 |
| [switchInputMethod](arkts-ime-inputmethod-switchinputmethod-f.md#switchinputmethod-1) | 切换输入法，使用callback异步回调。<br> <br>含义/功能：将当前输入法切换为指定的目标输入法。<br> <br>使用场景：当前输入法应用需要切换到另一个输入法时使用（如用户在输入法设置中选择了新的输入法）。<br> <br>使用后效果：成功时系统将当前输入法切换为目标输入法，目标输入法成为新的当前输入法；失败时当前输入法不变。 |
| [switchInputMethod](arkts-ime-inputmethod-switchinputmethod-f.md#switchinputmethod-2) | 切换输入法，使用promise异步回调。<br> <br>含义/功能：将当前输入法切换为指定的目标输入法。<br> <br>使用场景：当前输入法应用需要切换到另一个输入法时使用。<br> <br>使用后效果：成功时系统将当前输入法切换为目标输入法；失败时当前输入法不变。 |
| [getInputMethodController](arkts-ime-inputmethod-getinputmethodcontroller-f.md#getinputmethodcontroller-1) | 获取客户端实例[InputMethodController](arkts-ime-inputmethod-inputmethodcontroller-i.md)。 |
| [getInputMethodSetting](arkts-ime-inputmethod-getinputmethodsetting-f.md#getinputmethodsetting-1) | 获取客户端设置实例[InputMethodSetting](arkts-ime-inputmethod-inputmethodsetting-i.md)。 |

<!--Del-->
### 函数（系统接口）

| 名称 | 说明 |
| --- | --- |
| [getCurrentInputMethod](arkts-ime-inputmethod-getcurrentinputmethod-f-sys.md#getcurrentinputmethod-2) | 获取指定用户的当前输入法。 |
| [getCurrentInputMethodSubtype](arkts-ime-inputmethod-getcurrentinputmethodsubtype-f-sys.md#getcurrentinputmethodsubtype-2) | 获取指定用户的当前输入法子类型。 |
| [getDefaultInputMethod](arkts-ime-inputmethod-getdefaultinputmethod-f-sys.md#getdefaultinputmethod-2) | 获取指定用户的默认输入法。 |
| [getSystemInputMethodConfigAbility](arkts-ime-inputmethod-getsysteminputmethodconfigability-f-sys.md#getsysteminputmethodconfigability-2) | 获取指定用户的系统输入法设置界面Ability信息。用于启动系统输入法配置界面。 |
| [switchInputMethod](arkts-ime-inputmethod-switchinputmethod-f-sys.md#switchinputmethod-3) | 切换输入法，使用promise异步回调。 |
| [switchInputMethodWithUserId](arkts-ime-inputmethod-switchinputmethodwithuserid-f-sys.md#switchinputmethodwithuserid-1) | 切换输入法，使用promise异步回调。 |
<!--DelEnd-->

### 接口

| 名称 | 说明 |
| --- | --- |
| [AttachOptions](arkts-ime-inputmethod-attachoptions-i.md) | 绑定输入法的附加选项。 |
| [CursorInfo](arkts-ime-inputmethod-cursorinfo-i.md) | 光标信息。 |
| [FunctionKey](arkts-ime-inputmethod-functionkey-i.md) | 输入法功能键类型。 |
| [InputAttribute](arkts-ime-inputmethod-inputattribute-i.md) | 编辑框属性，包含文本输入类型和Enter键功能类型。 |
| [InputMethodController](arkts-ime-inputmethod-inputmethodcontroller-i.md) | 下列API示例中都需使用[getController](arkts-ime-inputmethod-getcontroller-f.md)获取到InputMethodController实例，再通过实例调用对应方法。<br> <br>InputMethodController是输入法客户端控制器，面向前台应用提供与输入法交互的核心能力。通过`inputMethod.getController()`获取实例后，可进行以下操作：<br> <br>- 绑定管理：通过[attach](arkts-ime-inputmethod-inputmethodcontroller-i.md#attach-1)建立与输入法的绑定，通过[detach](arkts-ime-inputmethod-inputmethodcontroller-i.md#detach-1)解除绑定。attach和detach必须配对使用。<br>- 键盘控制：通过[showTextInput](arkts-ime-inputmethod-inputmethodcontroller-i.md#showtextinput-1)拉起软键盘进入编辑状态，通过[hideTextInput](arkts-ime-inputmethod-inputmethodcontroller-i.md#hidetextinput-1)隐藏软键盘退出编辑状态。showTextInput和hideTextInput必须配对使用。<br>- 编辑框状态同步：通过[updateCursor](arkts-ime-inputmethod-inputmethodcontroller-i.md#updatecursor-1)、[changeSelection](arkts-ime-inputmethod-inputmethodcontroller-i.md#changeselection)、[updateAttribute](arkts-ime-inputmethod-inputmethodcontroller-i.md#updateattribute-1)等接口向输入法同步光标、选区、属性等编辑框状态信息。<br>- 事件订阅：通过on('insertText')、on('deleteLeft')等接口订阅输入法应用发送的文本操作事件。<br> <br>典型调用序列：`getController()` → `attach()` → `showTextInput()`/`hideTextInput()` → `detach()` <br> <br> |
| [InputMethodProperty](arkts-ime-inputmethod-inputmethodproperty-i.md) | 输入法应用属性。 |
| [InputMethodSetting](arkts-ime-inputmethod-inputmethodsetting-i.md) | InputMethodSetting提供输入法配置与查询能力，面向前台应用提供以下功能：<br> <br>- 输入法变化订阅：通过[on('imeChange')](arkts-ime-inputmethod-inputmethodsetting-i.md#onimechange)订阅输入法及子类型变化事件，当用户切换输入法时收到通知。<br>- 输入法列表查询：通过[getInputMethods](arkts-ime-inputmethod-inputmethodsetting-i.md#getinputmethods-1)查询已激活/未激活输入法列表，通过[getAllInputMethods](arkts-ime-inputmethod-inputmethodsetting-i.md#getallinputmethods-1)查询所有已安装输入法列表，通过[listInputMethodSubtype](arkts-ime-inputmethod-inputmethodsetting-i.md#listinputmethodsubtype-1)查询指定输入法的子类型列表。<br>- 面板可见性查询：通过isPanelShown查询输入法面板是否显示。<br>- 输入法选择对话框：通过showOptionalInputMethods显示输入法选择对话框（已废弃，建议使用InputMethodListDialog）。<br> <br>需通过[getSetting](arkts-ime-inputmethod-getsetting-f.md)获取InputMethodSetting实例后使用。<br> <br>下列API均需使用[getSetting](arkts-ime-inputmethod-getsetting-f.md)获取到InputMethodSetting实例后，通过实例调用。 |
| [InputWindowInfo](arkts-ime-inputmethod-inputwindowinfo-i.md) | 输入法软键盘的窗口信息。 |
| [MessageHandler](arkts-ime-inputmethod-messagehandler-i.md) | 自定义通信对象。<br> <br> |
| [Movement](arkts-ime-inputmethod-movement-i.md) | 选中文本时，光标移动的方向。 |
| [PreviewTextStyle](arkts-ime-inputmethod-previewtextstyle-i.md) | 预上屏文本的样式。 |
| [Range](arkts-ime-inputmethod-range-i.md) | 文本的选中范围。 |
| [TextConfig](arkts-ime-inputmethod-textconfig-i.md) | 编辑框的配置信息。 |

<!--Del-->
### 接口（系统接口）

| 名称 | 说明 |
| --- | --- |
| [InputMethodController](arkts-ime-inputmethod-inputmethodcontroller-i-sys.md) | 下列API示例中都需使用[getController](arkts-ime-inputmethod-getcontroller-f.md)获取到InputMethodController实例，再通过实例调用对应方法。<br> <br>InputMethodController是输入法客户端控制器，面向前台应用提供与输入法交互的核心能力。通过`inputMethod.getController()`获取实例后，可进行以下操作：<br> <br>- 绑定管理：通过[attach](arkts-ime-inputmethod-inputmethodcontroller-i.md#attach-1)建立与输入法的绑定，通过[detach](arkts-ime-inputmethod-inputmethodcontroller-i.md#detach-1)解除绑定。attach和detach必须配对使用。<br>- 键盘控制：通过[showTextInput](arkts-ime-inputmethod-inputmethodcontroller-i.md#showtextinput-1)拉起软键盘进入编辑状态，通过[hideTextInput](arkts-ime-inputmethod-inputmethodcontroller-i.md#hidetextinput-1)隐藏软键盘退出编辑状态。showTextInput和hideTextInput必须配对使用。<br>- 编辑框状态同步：通过[updateCursor](arkts-ime-inputmethod-inputmethodcontroller-i.md#updatecursor-1)、[changeSelection](arkts-ime-inputmethod-inputmethodcontroller-i.md#changeselection)、[updateAttribute](arkts-ime-inputmethod-inputmethodcontroller-i.md#updateattribute-1)等接口向输入法同步光标、选区、属性等编辑框状态信息。<br>- 事件订阅：通过on('insertText')、on('deleteLeft')等接口订阅输入法应用发送的文本操作事件。<br> <br>典型调用序列：`getController()` → `attach()` → `showTextInput()`/`hideTextInput()` → `detach()` <br> <br> |
| [InputMethodSetting](arkts-ime-inputmethod-inputmethodsetting-i-sys.md) | InputMethodSetting提供输入法配置与查询能力，面向前台应用提供以下功能：<br> <br>- 输入法变化订阅：通过[on('imeChange')](arkts-ime-inputmethod-inputmethodsetting-i.md#onimechange)订阅输入法及子类型变化事件，当用户切换输入法时收到通知。<br>- 输入法列表查询：通过[getInputMethods](arkts-ime-inputmethod-inputmethodsetting-i.md#getinputmethods-1)查询已激活/未激活输入法列表，通过[getAllInputMethods](arkts-ime-inputmethod-inputmethodsetting-i.md#getallinputmethods-1)查询所有已安装输入法列表，通过[listInputMethodSubtype](arkts-ime-inputmethod-inputmethodsetting-i.md#listinputmethodsubtype-1)查询指定输入法的子类型列表。<br>- 面板可见性查询：通过isPanelShown查询输入法面板是否显示。<br>- 输入法选择对话框：通过showOptionalInputMethods显示输入法选择对话框（已废弃，建议使用InputMethodListDialog）。<br> <br>需通过[getSetting](arkts-ime-inputmethod-getsetting-f.md)获取InputMethodSetting实例后使用。<br> <br>下列API均需使用[getSetting](arkts-ime-inputmethod-getsetting-f.md)获取到InputMethodSetting实例后，通过实例调用。 |
| [InputWindowInfo](arkts-ime-inputmethod-inputwindowinfo-i-sys.md) | 输入法软键盘的窗口信息。 |
<!--DelEnd-->

### 类型

| 名称 | 说明 |
| --- | --- |
| [SetPreviewTextCallback](arkts-ime-inputmethod-setpreviewtextcallback-t.md) | 当输入法框架需要显示预览文本时触发的回调。 |
| [SetPreviewTextWithStyleCallback](arkts-ime-inputmethod-setpreviewtextwithstylecallback-t.md) | 当输入法框架需要显示带样式的预览文本时触发的回调。 |

<!--Del-->
### 类型（系统接口）

| 名称 | 说明 |
| --- | --- |
| [ImeChangeWithUserIdCallback](arkts-ime-inputmethod-imechangewithuseridcallback-t-sys.md) | 输入法变更事件回调，携带发生输入法变更的用户ID。 |
<!--DelEnd-->

### 枚举

| 名称 | 说明 |
| --- | --- |
| [AttachFailureReason](arkts-ime-inputmethod-attachfailurereason-e.md) | 枚举，绑定失败的原因。 |
| [CapitalizeMode](arkts-ime-inputmethod-capitalizemode-e.md) | 枚举，定义了文本首字母大写的不同模式。<br> |
| [Direction](arkts-ime-inputmethod-direction-e.md) | 光标移动方向。 |
| [EnabledState](arkts-ime-inputmethod-enabledstate-e.md) | 输入法启用状态。 |
| [EnterKeyType](arkts-ime-inputmethod-enterkeytype-e.md) | Enter键的功能类型。 |
| [ExtendAction](arkts-ime-inputmethod-extendaction-e.md) | 编辑框中文本的扩展编辑操作类型，如剪切、复制等。 |
| [InputCapabilityType](arkts-ime-inputmethod-inputcapabilitytype-e.md) | 系统输入能力类型。用于[requestSystemInputCapability](arkts-ime-inputmethod-inputmethodcontroller-i.md#requestsysteminputcapability)指定请求的系统输入能力类型。 |
| [KeyboardStatus](arkts-ime-inputmethod-keyboardstatus-e.md) | 输入法软键盘状态。 |
| [RequestKeyboardReason](arkts-ime-inputmethod-requestkeyboardreason-e.md) | 请求键盘输入的原因。 |
| [TextInputType](arkts-ime-inputmethod-textinputtype-e.md) | 文本输入类型。 |
| [UnderlineStyle](arkts-ime-inputmethod-underlinestyle-e.md) | 枚举预上屏文本的下划线样式。 |

### 常量

| 名称 | 说明 |
| --- | --- |
| [MAX_TYPE_NUM](arkts-ime-inputmethod-con.md#max_type_num) | 可支持的最大输入法个数。 |
