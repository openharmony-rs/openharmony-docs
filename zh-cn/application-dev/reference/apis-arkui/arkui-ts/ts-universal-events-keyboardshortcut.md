# 快捷键事件
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @zhou-chaobo-->
<!--Designer: @piggyguy-->
<!--Tester: @songyanhong-->
<!--Adviser: @Brilliantry_Rui-->

ArkUI提供两种快捷键能力：组件级快捷键和应用级快捷键。组件级快捷键绑定在组件实例上，适用于通过键盘快速触发组件操作的场景；应用级快捷键在应用内全局生效，不依赖于组件挂载或焦点状态，适用于需要跨UIAbility实例共享快捷键响应的场景。

组件级快捷键：即使组件未获焦或是在所在页面未展示，只要已经挂载到获焦窗口的组件树上就会响应自定义组合键。开发者在设置组合键的同时可以设置自定义事件，组合键按下时，触发该自定义事件，若没有设置自定义事件，则组合键行为与click行为一致。

应用级快捷键：通过[UIContext.registerApplicationShortcut](../arkts-apis-uicontext-uicontext.md#registerapplicationshortcut)注册，快捷键在应用内全局生效，每次注册返回一个应用内唯一的正整数注册标识符。同一个快捷键的多次注册均被保留，按键时所有未注销绑定的回调均触发。注册标识符在应用运行期间不复用。

>  **说明：**
>
> - 从API version 10开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。
>
> - 本模块接口仅可在Stage模型下使用。

## keyboardShortcut

keyboardShortcut(value: string | FunctionKey, keys: Array\<ModifierKey>, action?: () => void): T

设置组件的自定义组合键。快捷键的响应、绑定和不生效场景需满足下文[快捷键使用注意事项](#快捷键使用注意事项)和[禁止绑定的系统快捷键](#禁止绑定的系统快捷键)中的约束。

**原子化服务API：** 从API version 11开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名   | 类型                                  | 必填   | 说明                                     |
| ----- | ------------------------------------- | ---- | ---------------------------------------- |
| value | string \| [FunctionKey](ts-appendix-enums.md#functionkey10) | 是 | 热键的单个字符（可以通过键盘输入的字符）或[FunctionKey](ts-appendix-enums.md#functionkey10)。<br>空字符串意为取消快捷键绑定；绑定了多个快捷键的组件不能解除绑定快捷键。<br>当value有多个字符时，不绑定组合键，先前绑定的组合键仍然有效。<br> |
| keys  | Array\<[ModifierKey](ts-appendix-enums.md#modifierkey10)> | 是 | 热键组合。<br>仅当value为[FunctionKey](ts-appendix-enums.md#functionkey10)的情况下keys的值可以为空。<br>当keys有重复的控制键时，不绑定组合键，先前绑定的组合键仍然有效。<br> |
| action  | () => void    | 否    | 组合快捷键触发成功后的自定义事件回调。若未设置该参数，则组合快捷键行为与click行为一致。<br>                               |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| T | 返回当前组件，用于支持后续链式调用。 |

## 快捷键使用注意事项

快捷键是对系统按键的响应，优先于普通的按键事件`onKeyEvent`，按键事件触发的逻辑详见[按键事件数据流](../../../ui/arkts-interaction-development-guide-keyboard.md#按键事件数据流)。

按键事件的触发优先级从高到低依次为：组件级快捷键 > 应用级快捷键 > onKeyEvent。高优先级的快捷键触发后，低优先级的快捷键和按键事件不再响应。

组件级快捷键与应用级快捷键的差异如下：

| 场景 | 组件级快捷键 | 应用级快捷键 |
| -------- | -------- | -------- |
| 生效范围 | 组件已挂载到获焦窗口的组件树上即响应，无论组件是否获焦或显示。 | 在应用内全局生效，不依赖于组件挂载或焦点状态。 |
| 优先级 | 高于应用级快捷键。同一组合键同时被两者匹配时，仅组件级快捷键响应。 | 低于组件级快捷键。组件级快捷键匹配后，应用级快捷键不触发。 |
| 注册方式 | 通过[keyboardShortcut](#keyboardshortcut)属性绑定到组件实例。 | 通过[UIContext.registerApplicationShortcut](../arkts-apis-uicontext-uicontext.md#registerapplicationshortcut)注册，返回注册标识符。 |
| 注销方式 | 通过传入空字符串取消绑定；绑定了多个快捷键的组件不能解除绑定。 | 通过[UIContext.unregisterApplicationShortcut](../arkts-apis-uicontext-uicontext.md#unregisterapplicationshortcut)按注册标识符注销，仅移除对应绑定，其他绑定不受影响。 |
| 多次注册 | 同一组件同一组合键重复注册，后注册的覆盖先注册的。 | 同一快捷键多次注册均保留，按键时所有未注销绑定的回调均触发。 |
| 回调参数 | 无回调参数，触发onClick或自定义action。 | 回调参数携带触发实例的[UIContext](../arkts-apis-uicontext-uicontext.md)。 |
| 卡片渲染容器 | 支持组件级快捷键。 | 不支持调用应用级快捷键接口。 |

组件级快捷键的注意事项如下：

| 场景                                       | 快捷键处理逻辑                            | 例子                                       |
| ---------------------------------------- | ---------------------------------- | ---------------------------------------- |
| 所有支持onClick事件的组件                         | 支持自定义组合键。                           | 无                                        |
| 自定义组合键要求                                 | 控制键Ctrl、Shift、Alt及它们的组合加上热键的单个字符（可以通过键盘输入的字符）或[FunctionKey](ts-appendix-enums.md#functionkey10)。 | Button('button1').keyboardShortcut('a',[ModifierKey.CTRL]) |
| 多个不同组件设置相同组合键                            | 只响应节点树上的深度最浅的组件，其它组件不响应快捷键。          | Button('button1').keyboardShortcut('a',[ModifierKey.CTRL])<br>Button('button2').keyboardShortcut('a',[ModifierKey.CTRL]) |
| 无论组件是否获焦                               | 只要窗口获焦，快捷键就会响应。                      | 无                                        |
| 使用单个`FunctionKey`触发快捷键 | 单个`FunctionKey`，没有`ModifierKey`，可以绑定为快捷键。 | Button('button1').keyboardShortcut(FunctionKey.F2,[])                                        |
| `keyboardShortcut`的入参`value`为空 | 取消绑定的快捷键。<br>绑定了多个快捷键的组件不能解除绑定快捷键。| Button('button1').keyboardShortcut('',[ModifierKey.CTRL])<br>Button('button2').keyboardShortcut('',[]) |
| keyboardShortcut接口中的keys参数中Ctrl、Shift、Alt | 不区分左右键都响应。                          | Button('button1').keyboardShortcut('a',[ModifierKey.CTRL, ModifierKey.ALT]) |
| keyboardShortcut接口中的value单个字符            | 不区分大小写都响应。                          | Button('button1').keyboardShortcut('a',[ModifierKey.CTRL])<br>Button('button2').keyboardShortcut('A',[ModifierKey.CTRL]) |
| 快捷键的响应                                   | `keys`键处于按下状态且`value`键触发down事件（长按会连续响应）。              | 无                                        |
| 隐藏组件<br>                               | 响应快捷键。                              | 无                                        |
| 不可交互（[enabled](ts-universal-attributes-enable.md#enabled)设置为false）状态的组件                              | 不响应快捷键。                             | 无                                        |
| 1. 组件的组合键（包括系统预定义快捷键）相同时<br>2. 接口参数value有多个字符时<br>3. 接口参数keys有重复的控制键时 | 这几种情况不绑定组合键，先前绑定的组合键仍然有效。          | Button('button1').keyboardShortcut(FunctionKey.F4,[ModifierKey.ALT])<br>Button('button2').keyboardShortcut('ab',[ModifierKey.CTRL])<br>Button('button3').keyboardShortcut('a',[ModifierKey.CTRL,ModifierKey.CTRL]) |

### 禁止绑定的系统快捷键

以下组合键绑定为快捷键不生效。

- `Alt` + `F4`
- `Alt` + `Shift` + `F4`
- `Alt` + `TAB`
- `Alt` + `Shift` + `TAB`
- `Ctrl` + `Shift` + `ESC`

### 系统已存在的按键事件

已存在如下系统响应的按键事件，具体规格如下表。

表中的按键事件与自定义按键事件的触发有优先级关系，高优先级的事件会拦截低优先级事件，焦点事件响应优先级详见[按键事件数据流](../../../ui/arkts-interaction-development-guide-keyboard.md#按键事件数据流)。

| 快捷键 | 获焦组件 | 用途 | 事件处理类别 |
| ----- | ---- | ---- | ---- |
| 方向键、Shift + 方向键 | 输入框组件 | 移动光标 | 输入法 |
| 方向键、Shift + 方向键 | 通用组件 | 系统处于走焦状态时，用于方向走焦 | 系统按键 |
| TAB、Shift + TAB | 通用组件 | 触发进入走焦状态/走焦 | 系统按键 |

## 示例

### 示例1（设置组件快捷键）

该示例通过设置组件的快捷键，同时按控制键+对应的字符可以触发组件响应快捷键，并触发onClick事件或自定义事件。

```ts
@Entry
@Component
struct Index {
  @State message: string = 'Hello World';

  build() {
    Row() {
      Column({ space: 5 }) {
        Text(this.message);
        Button('Test short cut 1').onClick(() => {
          this.message = 'I clicked Button 1';
          console.info('I clicked 1');
        }).keyboardShortcut('.', [ModifierKey.SHIFT, ModifierKey.CTRL, ModifierKey.ALT])
          .onKeyEvent((event: KeyEvent) => {
            console.info('event.keyCode: ' + JSON.stringify(event));
          });
        Button('Test short cut 2').onClick(() => {
          this.message = 'I clicked Button 2';
          console.info('I clicked 2');
        }).keyboardShortcut('1', [ModifierKey.CTRL]);
        Button('Test short cut 3').onClick(() => {
          this.message = 'I clicked Button 3';
          console.info('I clicked 3');
        }).keyboardShortcut('A', [ModifierKey.SHIFT]);
        Button('Test short cut 4').onClick(() => {
          this.message = 'I clicked Button 4';
          console.info('I clicked 4');
        }).keyboardShortcut(FunctionKey.F5, [], () => {
          this.message = 'I clicked Button 4';
          console.info('I clicked user callback.');
        }).keyboardShortcut(FunctionKey.F3, []);
      }
      .width('100%')
    }
    .height('100%')
  }
}
```

 ![keyEvent](figures/keyboard-shortcut.gif)

### 示例2（快捷键的绑定和解除绑定）

该示例演示了如何实现快捷键的绑定和解除绑定。

```ts
@Entry
@Component
struct Index {
  @State message: string = 'disable';
  @State shortCutEnable: boolean = false;
  @State keyValue: string = '';

  build() {
    Row() {
      Column({ space: 5 }) {
        Text('Ctrl+A is ' + this.message);
        Button('Test short cut').onClick(() => {
          this.message = 'I clicked Button';
          console.info('I clicked');
        }).keyboardShortcut(this.keyValue, [ModifierKey.CTRL]);
        Button(this.message + 'shortCut').onClick(() => {
          this.shortCutEnable = !this.shortCutEnable;
          this.message = this.shortCutEnable ? 'enable' : 'disable';
          this.keyValue = this.shortCutEnable ? 'a' : '';
        });
        Button('multi-shortcut').onClick(() => {
          console.info('Trigger keyboard shortcut success.');
        }).keyboardShortcut('q', [ModifierKey.CTRL])
          .keyboardShortcut('w', [ModifierKey.CTRL])
          .keyboardShortcut('', []); // 不生效，绑定了多个快捷键的组件不能解除绑定快捷键
      }
      .width('100%')
    }
    .height('100%')
  }
}
```

 ![keyEvent](figures/keyboard-shortcut-cancel.gif)