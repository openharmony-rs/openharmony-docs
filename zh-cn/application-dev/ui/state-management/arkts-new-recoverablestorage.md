# RecoverableStorage：自动恢复UI状态
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @jiyujia926-->
<!--Designer: @zhangboren-->
<!--Tester: @TerryTsao-->
<!--Adviser: @zhang_yixin13-->

为了增强状态管理框架在应用被资源管控终止或异常退出场景下的数据恢复能力，开发者可以使用[RecoverableStorage](../../reference/apis-arkui/js-apis-stateManagement.md#recoverablestorage)自动保存与恢复状态变量。

RecoverableStorage是应用程序中的可选单例对象。此对象的作用是：当应用被系统以资源管控方式终止（如低内存）或因JS_ERROR、APP_FREEZE异常退出时，自动保存所声明的状态变量的当前值；应用被系统重新拉起后，在恢复页面栈和路由栈的同时读取此前保存的状态变量值，实现UI无感恢复。

>**说明：**
>
>RecoverableStorage从API版本26.1.0开始支持。
>
>从API版本26.1.0开始，该接口支持在原子化服务中使用。

## 概述

RecoverableStorage是应用启动时创建的单例，提供资源管控终止/异常退出场景下状态变量的声明、保存与恢复能力。开发者通过[connect](../../reference/apis-arkui/js-apis-stateManagement.md#connect-1)声明变量后，系统在存盘时机自动提取当前值；应用被系统恢复重启（系统携带恢复参数自动拉起，区别于手动打开）后，再次执行connect即可读回保存的值。

与现有的持久化能力（[PersistentStorage](./arkts-persiststorage.md)、[PersistenceV2](./arkts-new-persistencev2.md)）不同，RecoverableStorage采用快照模型：仅在系统存盘时机（应用退后台时预先存档/异常发生时存档）一次性提取当前值，而非每次变量变更即写入磁盘。它们的差异如下：

| 维度 | RecoverableStorage（快照） | 现有持久化能力（PersistentStorage、PersistenceV2） |
|------|---------------------------|----------------------|
| 写入时机 | 仅系统存盘时机（退后台/异常退出） | 每次变量变更即写盘 |
| 读回时机 | 仅在恢复重启时读回，手动启动应用返回默认值 | 每次启动应用均读回上一次的值 |
| 数据生命周期 | 临时（上滑删除/重启后清除） | 持久（写入磁盘） |
| 适用场景 | 页面草稿、滚动位置等轻量UI状态 | 用户设置、历史记录等持久数据 |

现有持久化能力面向需要长期保留的数据：变量每次变更都会写盘，且每次启动应用（包括用户手动冷启动）都会读回上一次的值，无法区分恢复重启与冷启动，因此不适用于页面草稿这类仅在应用被终止或异常退出后才需要恢复、正常启动时应回到默认值的状态。RecoverableStorage的值仅在系统携带恢复参数拉起应用时读回，手动启动应用时[connect](../../reference/apis-arkui/js-apis-stateManagement.md#connect-1)返回默认值。

## 使用前提

RecoverableStorage需要与应用已有的恢复能力配合使用。已有恢复能力由系统负责保存与恢复页面栈、路由栈等UI结构，但不保存页面中的状态变量；RecoverableStorage负责在存盘时机保存所声明的状态变量，并在恢复重启时随UI结构的恢复一并读回。因此，需先使能应用的恢复能力，否则RecoverableStorage中的数据只停留在运行时内存中，不具备保存与恢复能力。

根据场景不同，可以通过以下方式使能应用恢复：

### 使能资源管控终止恢复

在UIAbility的onCreate中调用[setRestoreEnabled](../../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#setrestoreenabled14)(true)开启应用的恢复能力：

<!-- @[recoverable_storage_set_restore_enabled](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ParadigmStateManagement/entry/src/main/ets/entryability/EntryAbility.ets) -->

``` TypeScript
// 开启应用的恢复能力，未开启时应用被终止后不会恢复
this.context.setRestoreEnabled(true);
```

完成上述配置后，应用退后台时自动存档；被资源管控终止后，从最近任务重新打开即恢复。备份恢复功能的生效条件与设备限制见[setRestoreEnabled](../../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#setrestoreenabled14)。

### 使能异常退出恢复

在UIAbility的onCreate中调用[restoreWindowStage](../../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#restorewindowstage)初始化页面内容存储，在AbilityStage的onCreate中调用[enableAppRecovery](../../reference/apis-ability-kit/js-apis-app-ability-appRecovery.md#apprecoveryenableapprecovery)（默认参数即可满足本场景，module.json5的srcEntry需指向该AbilityStage文件），并在module.json5的[abilities标签](../../quick-start/module-configuration-file.md#abilities标签)中为该UIAbility配置`recoverable`为true（缺省为false）：

>**注意：**
>
>[enableAppRecovery](../../reference/apis-ability-kit/js-apis-app-ability-appRecovery.md#apprecoveryenableapprecovery)必须在AbilityStage的onCreate（应用级入口）调用，否则异常退出场景不保存、不自动重启。
>
>本场景要求应用未通过[errorManager](../../reference/apis-ability-kit/js-apis-app-ability-errorManager.md)注册错误观察者。

<!-- @[recoverable_storage_restore_window_stage](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ParadigmStateManagement/entry/src/main/ets/entryability/EntryAbility.ets) -->

``` TypeScript
// 初始化页面内容存储，异常退出后的恢复依赖此调用
this.context.restoreWindowStage(new LocalStorage());
```

<!-- @[recoverable_storage_enable_app_recovery](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ParadigmStateManagement/entry/src/main/ets/myabilitystage/MyAbilityStage.ets) -->

``` TypeScript
onCreate(): void {
  // 必须在AbilityStage.onCreate调用，写在UIAbility.onCreate会因晚于配置固化而无效
  appRecovery.enableAppRecovery(
    appRecovery.RestartFlag.ALWAYS_RESTART,
    appRecovery.SaveOccasionFlag.SAVE_WHEN_ERROR | appRecovery.SaveOccasionFlag.SAVE_WHEN_BACKGROUND,
    appRecovery.SaveModeFlag.SAVE_WITH_FILE
  );
}
```

<!-- @[recoverable_storage_module_config](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ParadigmStateManagement/entry/src/main/module.json5) -->

``` JSON5
{
  "module": {
    // ...
    "abilities": [
      {
        "name": "EntryAbility",
        // ...
        "recoverable": true,
        // ...
      },
      // ...
    ],
    // ...
  }
}
```

完成上述配置后，应用发生JS_ERROR或APP_FREEZE异常退出时自动保存，并在系统自动重启后恢复。

## 使用限制

1. 仅支持对象类型（`T extends object`），不支持基本类型。传入number、string、boolean等基本类型会抛出[错误码](../../reference/apis-arkui/errorcode-stateManagement.md)。类的成员属性支持基本类型与联合类型（如`string | null`、`number | undefined`），`null`/`undefined`属性值可正常保存与恢复。

2. 单实例可保存的序列化数据上限为150KB，推荐数据总量不超过100KB。超出上限的数据不会被保存，系统侧将输出错误日志提示开发者。若connect时传入了`notifyOnError`，也会通过`notifyOnError`上报错误信息，不会导致应用崩溃。

3. 建议在自定义组件内调用，[component](../../reference/apis-arkui/js-apis-stateManagement.md#recoverableconnectoptionst-s)参数传`this`（组件实例）。运行时校验component有效性，持有有效组件实例时在组件外调用亦可连接成功，但不建议。

4. [多实例](../../application-models/uiability-launch-type.md)（multiton启动模式的各窗口）各自独立分区，同一key在不同窗口互不干扰。

5. 不支持[PixelMap](../../reference/apis-image-kit/arkts-apis-image-PixelMap.md)、NativePointer、[ArrayList](../../reference/apis-arkts/js-apis-arraylist.md)等非内置类型。

6. 对象之间相互引用（循环引用）时，仅当环上每个嵌套类字段在声明时初始化（如`peer: Node = new Node()`）或使用[\@Type](./arkts-new-type.md)标注类型后才能恢复；初始化为`null`且未标注\@Type的字段无法确定类型，该变量恢复时回退为默认值；若connect时传入了`notifyOnError`，会通过该回调上报。

7. 典型用法为修改所连接对象的属性。对状态变量整体重新赋值（如`this.draft = new Draft()`）会使已保存的引用失效，此后的修改不被跟踪。

8. 不建议保存用户敏感信息（如密码、令牌等）。

## 使用场景

### 保存普通对象与\@Observed装饰的对象

普通类与[\@Observed](./arkts-observed-and-objectlink.md)装饰的类均可作为可恢复状态变量的类型。嵌套成员在声明时创建实例，恢复时数据直接填充到这些已创建的实例中，实例的类信息不丢失（instanceof判断仍成立）。

下面的示例将普通类Draft的实例连接为可恢复状态变量。在输入框中修改草稿内容，修改的是所连接对象的属性，会被保存；恢复后输入框和下方显示的都是恢复的草稿。

<!-- @[recoverable_storage_plain_object](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ParadigmStateManagement/entry/src/main/ets/pages/recoverableStorage/RecoverableStoragePlainObject.ets) -->

``` TypeScript
import { RecoverableStorage } from '@kit.ArkUI';

// 普通类
class Draft {
  public text: string = '';

  constructor(text: string = '') {
    this.text = text;
  }
}

@Entry
@Component
struct MyPage {
  // 连接可恢复状态变量
  @State draft: Draft = RecoverableStorage.connect({
    component: this, // 传入当前组件实例
    type: Draft,
    key: 'draft',
    defaultCreator: (): Draft => new Draft()
  });

  aboutToDisappear(): void {
    // 组件销毁时注销可恢复状态变量，注销后不再保存与恢复
    RecoverableStorage.remove(this, 'draft');
  }

  build() {
    Column({ space: 10 }) {
      TextInput({ text: this.draft.text })
        .onChange((v: string) => {
          this.draft.text = v;
        })
      // 显示当前草稿内容
      Text(`draft: ${this.draft.text}`)
        .fontSize(20)
    }
  }
}
```

![保存普通对象示意图](./figures/recoverablestorage-plain-object.gif)

\@Observed装饰的类的使用方式相同。下面的示例连接\@Observed装饰的类Cart的实例，点击文本使count加1，恢复后显示恢复后的count：

<!-- @[recoverable_storage_observed_object](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ParadigmStateManagement/entry/src/main/ets/pages/recoverableStorage/RecoverableStorageObservedObject.ets) -->

``` TypeScript
import { RecoverableStorage } from '@kit.ArkUI';

// @Observed装饰的类
@Observed
class Cart {
  public count: number = 0;
}

@Entry
@Component
struct CartPage {
  // 连接@Observed装饰的对象
  @State cart: Cart = RecoverableStorage.connect({
    component: this, // 传入当前组件实例
    type: Cart,
    key: 'cart',
    defaultCreator: (): Cart => new Cart()
  });

  aboutToDisappear(): void {
    // 组件销毁时注销可恢复状态变量，注销后不再保存与恢复
    RecoverableStorage.remove(this, 'cart');
  }

  build() {
    Column({ space: 10 }) {
      // 点击文本使count加1
      Text(`count: ${this.cart.count}`)
        .fontSize(20)
        .onClick(() => {
          this.cart.count += 1;
        })
    }
  }
}
```

![保存\@Observed装饰的对象示意图](./figures/recoverablestorage-observed-object.gif)

### 保存\@ObservedV2装饰的对象

[\@ObservedV2](./arkts-new-observedV2-and-trace.md)装饰的类配合[\@Trace](./arkts-new-observedV2-and-trace.md)与[\@Type](./arkts-new-type.md)使用，嵌套对象由\@Type元数据驱动重建。

下面的示例中，Envelope的嵌套成员attach使用\@Type标注了类型。在输入框中修改title，恢复时嵌套对象attach会按标注的类型重建，实例的类信息不丢失：

<!-- @[recoverable_storage_observed_v2_object](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ParadigmStateManagement/entry/src/main/ets/pages/recoverableStorage/RecoverableStorageObservedV2Object.ets) -->

``` TypeScript
import { RecoverableStorage, Type } from '@kit.ArkUI';

@ObservedV2
class Attachment {
  @Trace public name: string = '';
}

// @ObservedV2装饰的类，嵌套成员使用@Type标注
@ObservedV2
class Envelope {
  @Trace public title: string = '';
  @Type(Attachment)
  public attach: Attachment = new Attachment();
}

@Entry
@ComponentV2
struct MyPage {
  // 连接可恢复状态变量
  @Local env: Envelope = RecoverableStorage.connect({
    component: this, // 传入当前组件实例
    type: Envelope,
    key: 'envelope',
    defaultCreator: (): Envelope => new Envelope()
  });

  aboutToDisappear(): void {
    // 组件销毁时注销可恢复状态变量，注销后不再保存与恢复
    RecoverableStorage.remove(this, 'envelope');
  }

  build() {
    Column({ space: 10 }) {
      TextInput({ text: this.env.title })
        .onChange((v: string) => {
          this.env.title = v;
        })
      // 显示当前的title值
      Text(`title: ${this.env.title}`)
        .fontSize(20)
    }
  }
}
```

![保存\@ObservedV2装饰的对象示意图](./figures/recoverablestorage-observedv2-object.gif)

### 保存容器类数据

容器类（Array/Map/Set）须同时传入`defaultSubCreator`，作为容器元素构造器，使元素恢复为类实例。下面的示例连接一个CartItem数组，点击add item向数组中添加元素，恢复后数组中的元素仍是CartItem实例：

<!-- @[recoverable_storage_container](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ParadigmStateManagement/entry/src/main/ets/pages/recoverableStorage/RecoverableStorageContainer.ets) -->

``` TypeScript
import { RecoverableStorage } from '@kit.ArkUI';

// 容器元素类型
class CartItem {
  public name: string = '';

  constructor(name: string = '') {
    this.name = name;
  }
}

@Entry
@Component
struct CartPage {
  // 连接容器类可恢复变量，defaultSubCreator使元素恢复为CartItem实例
  @State cart: CartItem[] = RecoverableStorage.connect({
    component: this, // 传入当前组件实例
    type: Array<CartItem>,
    key: 'cartItems',
    defaultCreator: (): CartItem[] => [new CartItem('item 1')],
    defaultSubCreator: (): CartItem => new CartItem()
  });

  aboutToDisappear(): void {
    // 组件销毁时注销可恢复状态变量，注销后不再保存与恢复
    RecoverableStorage.remove(this, 'cartItems');
  }

  build() {
    Column({ space: 10 }) {
      // 添加一个容器元素
      Button('add item')
        .onClick(() => {
          this.cart.push(new CartItem(`item ${this.cart.length + 1}`));
        })
      ForEach(this.cart, (item: CartItem) => {
        Text(item.name)
          .fontSize(20)
      }, (item: CartItem) => item.name)
    }
  }
}
```

![保存容器类数据示意图](./figures/recoverablestorage-container.gif)

### 通过notifyOnError获取错误信息

保存或恢复失败时（如数据超出150KB上限），失败的数据不会被保存，经回调上报原因、受影响的key与附加信息。

下面的示例注册notifyOnError回调，并将回调上报的信息显示在界面上。aboutToAppear中构造了超过150KB上限的数据，应用退后台触发保存时保存失败，回调被调用：

<!-- @[recoverable_storage_notify_on_error](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/ArkUISample/ParadigmStateManagement/entry/src/main/ets/pages/recoverableStorage/RecoverableStorageNotifyOnError.ets) -->

``` TypeScript
import { RecoverableStorage, RecoverableStorageError } from '@kit.ArkUI';

// 含大字符串属性的类型
class BigDraft {
  public data: string = '';
}

@Entry
@Component
struct BigPage {
  // 回调上报的错误信息，显示在界面上
  @State errorInfo: string = 'notifyOnError: not called yet';
  // 连接可恢复状态变量并注册错误回调
  @State big: BigDraft = RecoverableStorage.connect({
    component: this, // 传入当前组件实例
    type: BigDraft,
    key: 'bigDraft',
    defaultCreator: (): BigDraft => new BigDraft(),
    notifyOnError: (e: RecoverableStorageError) => {
      // 保存或恢复失败时，将上报的原因、受影响的key与附加信息显示在界面上
      this.errorInfo = `notifyOnError: reason=${e.reason}, keys=${e.keys.join(',')}, message=${e.message}`;
    }
  });

  aboutToAppear(): void {
    // 构造超过单实例150KB上限的数据
    this.big.data = 'a'.repeat(200 * 1024);
  }

  aboutToDisappear(): void {
    // 组件销毁时注销可恢复状态变量，注销后不再保存与恢复
    RecoverableStorage.remove(this, 'bigDraft');
  }

  build() {
    Column({ space: 10 }) {
      Text(`data length: ${this.big.data.length}`)
        .fontSize(20)
      Text(this.errorInfo)
        .fontSize(16)
        .fontColor(Color.Red)
        .textAlign(TextAlign.Center)
    }
  }
}
```

将应用退后台后重新进入，界面上显示的回调信息如下：

```text
notifyOnError: reason=serialization, keys=bigDraft, message=serialize budget exceeded, key 'bigDraft' evicted from snapshot
```

![notifyOnError回调示意图](./figures/recoverablestorage-notify-on-error.gif)
