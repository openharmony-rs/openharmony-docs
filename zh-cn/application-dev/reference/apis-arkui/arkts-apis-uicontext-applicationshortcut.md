# 应用级快捷键
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @yao-qianlong-->
<!--Designer: @yao-qianlong-->
<!--Tester: @yao-qianlong-->
<!--Adviser: @Brilliantry_Rui-->

开发者可以注册应用级的自定义组合键，快捷键在应用内全局生效，不局限于某个组件或页面。适用于需要通过键盘快速触发应用级操作的场景，可提升键盘操作效率。

快捷键触发时，回调中可获取触发该快捷键的 UI 实例对应的[UIContext](arkts-apis-uicontext-uicontext.md)，便于在多实例场景下区分操作范围。

组件级快捷键请参考[组件快捷键事件](./arkui-ts/ts-universal-events-keyboardshortcut.md)。

>  **说明：**
>
> - 从API version 26开始支持。
>
> - 本模块接口仅可在Stage模型下使用。
>
> - 该接口不支持在Form渲染和Dynamic渲染容器中调用。

## registerApplicationShortcut<sup>26+</sup>

static registerApplicationShortcut(value: string | FunctionKey, keys: Array\<ModifierKey\>, callback: Callback\<ApplicationShortcutCallbackInfo\>): int

注册应用级键盘快捷键。快捷键在应用内全局生效，每次注册返回一个应用内唯一的正整数注册标识符。

同一个快捷键的多次注册均被保留，仅最近一次未注销的注册生效。注册标识符在应用运行期间不复用。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 26开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名   | 类型                                  | 必填   | 说明                                     |
| ----- | ------------------------------------- | ---- | ---------------------------------------- |
| value | string \| [FunctionKey](./arkui-ts/ts-appendix-enums.md#functionkey10) | 是 | 热键的单个字符（可以通过键盘输入的字符）或[FunctionKey](./arkui-ts/ts-appendix-enums.md#functionkey10)。当value为string时表示字符键，必须搭配至少一个修饰键。 |
| keys  | Array\<[ModifierKey](./arkui-ts/ts-appendix-enums.md#modifierkey10)> | 是 | 快捷键中的修饰键组合。仅当value为[FunctionKey](./arkui-ts/ts-appendix-enums.md#functionkey10)的情况下keys的值可以为空。 |
| callback  | Callback\<[ApplicationShortcutCallbackInfo](#applicationshortcutcallbackinfo26)\> | 是    | 快捷键触发时的回调函数，回调参数包含触发该快捷键的UI实例对应的[UIContext](arkts-apis-uicontext-uicontext.md)。 |

**返回值：**

| 类型 | 说明 |
| -------- | -------- |
| int | 本次快捷键绑定的唯一注册标识符（正整数）。返回0表示注册失败。 |

## unregisterApplicationShortcut<sup>26+</sup>

static unregisterApplicationShortcut(registrationId: int): void

注销指定注册标识符对应的应用级键盘快捷键绑定。仅移除该标识符对应的绑定，其他绑定不受影响。如果移除的是当前生效的绑定，则最近一次仍未注销的同快捷键绑定恢复生效。标识符不存在或已注销时，不执行任何操作。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 26开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名   | 类型                                  | 必填   | 说明                                     |
| ----- | ------------------------------------- | ---- | ---------------------------------------- |
| registrationId | int | 是 | 注册快捷键时返回的注册标识符。 |

## ApplicationShortcutCallbackInfo<sup>26+</sup>

应用级快捷键触发时的回调信息。

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API version 26开始，该接口支持在原子化服务中使用。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

| 属性 | 类型 | 说明 |
| ----- | ----- | ----- |
| uiContext | [UIContext](arkts-apis-uicontext-uicontext.md) | 触发应用级快捷键的UI实例对应的UIContext。 |

## 快捷键使用注意事项

快捷键是对系统按键的响应，按键事件触发的逻辑详见[按键事件数据流](./ui/arkts-interaction-development-guide-keyboard.md#按键事件数据流)。

按键事件的触发优先级从高到低依次为：系统快捷键 > [组件快捷键](./arkui-ts/ts-universal-events-keyboardshortcut.md) > 应用级快捷键 > onKeyEvent。高优先级的快捷键触发后，低优先级的快捷键和按键事件不再响应。

| 场景 | 应用级快捷键处理逻辑 | 例子 |
| -------- | -------- | -------- |
| 快捷键生效范围 | 在应用内全局生效，不依赖于组件挂载或焦点状态。 | 无 |
| 与组件快捷键的优先级 | 应用级快捷键优先级低于组件快捷键。如果同一组合键同时被组件快捷键和应用级快捷键匹配，则仅组件快捷键响应，应用级快捷键不触发。 | 无 |
| 自定义组合键要求 | 控制键Ctrl、Shift、Alt及它们的组合加上热键的单个字符（可以通过键盘输入的字符）或[FunctionKey](./arkui-ts/ts-appendix-enums.md#functionkey10)。 | UIContext.registerApplicationShortcut('a', [ModifierKey.CTRL], callback) |
| 使用单个FunctionKey触发快捷键 | 单个FunctionKey，没有ModifierKey，可以绑定为快捷键。 | UIContext.registerApplicationShortcut(FunctionKey.F2, [], callback) |
| 同一个快捷键多次注册 | 每次注册返回独立的注册标识符，均被保留，仅最近一次未注销的注册生效。 | 无 |
| 注销当前生效的注册 | 最近一次仍未注销的同快捷键注册恢复生效。 | 无 |
| 注册标识符 | 在应用运行期间单调递增，注销后不复用。 | 无 |
| 快捷键的响应 | keys键处于按下状态且value键触发down事件（长按会连续响应）。 | 无 |
| 修饰键Ctrl、Shift、Alt | 不区分左右键都响应。 | UIContext.registerApplicationShortcut('a', [ModifierKey.CTRL, ModifierKey.ALT], callback) |
| value单个字符 | 不区分大小写都响应。 | UIContext.registerApplicationShortcut('a', [ModifierKey.CTRL], callback)<br>UIContext.registerApplicationShortcut('A', [ModifierKey.CTRL], callback) |
| 回调执行线程 | 在触发快捷键的UI实例所在的UI线程上同步执行。 | 无 |
| Form渲染和Dynamic渲染容器 | 不支持调用该接口。 | 无 |

### 禁止绑定的系统快捷键

以下组合键注册后不会生效，会被系统快捷键拦截。

- `Alt` + `F4`
- `Alt` + `Shift` + `F4`
- `Alt` + `TAB`
- `Alt` + `Shift` + `TAB`
- `Ctrl` + `Shift` + `ESC`

## 示例

### 示例1（注册和注销字符键快捷键）

该示例演示了注册Ctrl+Shift+S快捷键，在组件出现时注册、消失时注销。

```ts
import { UIContext, ModifierKey, FunctionKey } from '@kit.ArkUI';

@Entry
@Component
struct ApplicationShortcutExample {
  private registrationId: number = 0;

  aboutToAppear() {
    this.registrationId = UIContext.registerApplicationShortcut('S', [ModifierKey.CTRL, ModifierKey.SHIFT],
      (info: ApplicationShortcutCallbackInfo) => {
        console.info('Shortcut Ctrl+Shift+S triggered');
        info.uiContext.showAlertDialog({ message: '快捷键 Ctrl+Shift+S 已触发' });
      });
  }

  aboutToDisappear() {
    if (this.registrationId > 0) {
      UIContext.unregisterApplicationShortcut(this.registrationId);
      this.registrationId = 0;
    }
  }

  build() {
    Column() {
      Text('按下 Ctrl+Shift+S 测试快捷键')
        .fontSize(20)
        .margin(20)
    }
  }
}
```

### 示例2（注册功能键快捷键）

该示例演示了注册F5功能键快捷键（不带修饰键），以及同一快捷键多次注册后注销恢复前一次注册的效果。

```ts
import { UIContext, ModifierKey, FunctionKey } from '@kit.ArkUI';

@Entry
@Component
struct FunctionKeyShortcutExample {
  private firstId: number = 0;
  private secondId: number = 0;
  @State message: string = 'ready';

  aboutToAppear() {
    // 第一次注册 F5
    this.firstId = UIContext.registerApplicationShortcut(FunctionKey.F5, [],
      (info: ApplicationShortcutCallbackInfo) => {
        this.message = 'first F5 triggered';
        console.info('first F5 triggered');
      });

    // 第二次注册 F5，此时第一次注册被覆盖，仅第二次生效
    this.secondId = UIContext.registerApplicationShortcut(FunctionKey.F5, [],
      (info: ApplicationShortcutCallbackInfo) => {
        this.message = 'second F5 triggered';
        console.info('second F5 triggered');
      });
  }

  build() {
    Column({ space: 10 }) {
      Text(this.message)
        .fontSize(20)
      Button('注销第二次注册')
        .onClick(() => {
          if (this.secondId > 0) {
            UIContext.unregisterApplicationShortcut(this.secondId);
            this.secondId = 0;
            this.message = 'second unregistered, first restored';
          }
        })
      Button('注销第一次注册')
        .onClick(() => {
          if (this.firstId > 0) {
            UIContext.unregisterApplicationShortcut(this.firstId);
            this.firstId = 0;
            this.message = 'first unregistered';
          }
        })
    }
    .margin(20)
  }

  aboutToDisappear() {
    if (this.firstId > 0) {
      UIContext.unregisterApplicationShortcut(this.firstId);
    }
    if (this.secondId > 0) {
      UIContext.unregisterApplicationShortcut(this.secondId);
    }
  }
}
```
