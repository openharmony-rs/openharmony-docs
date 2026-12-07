# RecoverableStorage: Recoverable UI State Storage
<!--Kit: ArkUI-->
<!--Subsystem: ArkUI-->
<!--Owner: @jiyujia926-->
<!--Designer: @zhangboren-->
<!--Tester: @TerryTsao-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=07d4d47b933e92b3c398e90da5d71a1cdb76ede9 translatedAt=2026-11-28T07:08:49.572Z pushedAt=2026-11-30T10:45:33.956Z nl=1 -->

To enhance the data recovery capability of the state management framework when an application is terminated by resource management or exits abnormally, developers can use [RecoverableStorage](../../reference/apis-arkui/js-apis-stateManagement.md#recoverablestorage) to automatically save and restore state variables.

RecoverableStorage is an optional singleton object in an application. Its purpose is as follows: when the application is terminated by the system through resource management (such as low memory) or exits abnormally due to JS_ERROR or APP_FREEZE, it automatically saves the current values of the declared state variables. After the application is relaunched by the system, it cooperates with the recovery of the page stack and route stack and reads the previously saved state variable values to achieve seamless UI restoration.

>**NOTE**
>
>RecoverableStorage is supported since API version 26.1.0.
>
>Since API version 26.1.0, this API is supported in atomic services.

## Overview

RecoverableStorage is a singleton created when the application starts. It provides the declaration, save, and restore capabilities for state variables in resource management termination or abnormal exit scenarios. After developers declare variables through [connect](../../reference/apis-arkui/js-apis-stateManagement.md#connect-1), the system automatically extracts the current values at the save timing. After the application is restored and restarted by the system (the system automatically relaunches it with recovery parameters, which differs from manual opening), executing connect again reads back the saved values.

Unlike the persistence model of [PersistenceV2](./arkts-new-persistencev2.md), RecoverableStorage uses a snapshot model: it extracts the current values only once at the system save timing (preparing an archive when the application goes to background or archiving when an exception occurs), rather than writing to disk on every variable change. The differences are as follows:

| Dimension | RecoverableStorage (snapshot) | PersistenceV2 (real-time persistence) |
|------|---------------------------|----------------------|
| Write timing | Only at the system save timing (go to background/abnormal exit) | Write to disk on every variable change |
| Disk write when no operation | None | Every variable change is written |
| Data Lifecycle | Temporary (cleared after swipe-up deletion/restart) | Persistent (written to disk) |
| Scenario | Lightweight UI state such as page drafts and scroll positions | Persistent data such as user settings and history records |

## Prerequisites

The recovery capability of RecoverableStorage can be used normally only after the application recovery capability is enabled. Otherwise, the data in RecoverableStorage remains only in runtime memory and has no save and restore capability.

Depending on the scenario, application recovery can be enabled in the following ways:

### Enabling Resource Management Termination Recovery

Call [setRestoreEnabled](../../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#setrestoreenabled14)(true) in the onCreate of UIAbility to enable the application recovery capability:

```ts
// EntryAbility.ets
import { UIAbility } from '@kit.AbilityKit';
import { window } from '@kit.ArkUI';

export default class EntryAbility extends UIAbility {
  onCreate(): void {
    // Enable the application recovery capability. If not enabled, the application will not be restored after termination.
    this.context.setRestoreEnabled(true);
  }

  onWindowStageCreate(windowStage: window.WindowStage): void {
    windowStage.loadContent('pages/Index');
  }
}
```

After the preceding configuration is complete, the application automatically archives when it goes to background. After it is terminated by resource management, reopening it from recent tasks restores it.

### Enabling Abnormal Exit Recovery

Call [restoreWindowStage](../../reference/apis-ability-kit/js-apis-inner-application-uiAbilityContext.md#restorewindowstage) in the onCreate of UIAbility to initialize page content storage, and call [enableAppRecovery](../../reference/apis-ability-kit/js-apis-app-ability-appRecovery.md#apprecoveryenableapprecovery) in the onCreate of AbilityStage:

>**NOTE**
>
>[enableAppRecovery](../../reference/apis-ability-kit/js-apis-app-ability-appRecovery.md#apprecoveryenableapprecovery) must be called in the onCreate of AbilityStage (the application-level entry). Otherwise, the abnormal exit scenario does not save or automatically restart.

```ts
// EntryAbility.ets
import { UIAbility } from '@kit.AbilityKit';
import { window } from '@kit.ArkUI';

export default class EntryAbility extends UIAbility {
  onCreate(): void {
    // Initialize page content storage. Recovery after abnormal exit depends on this call.
    this.context.restoreWindowStage(new LocalStorage());
  }

  onWindowStageCreate(windowStage: window.WindowStage): void {
    windowStage.loadContent('pages/Index');
  }
}
```

```ts
// MyAbilityStage.ets (the srcEntry in module.json5 points to this file)
import { AbilityStage, appRecovery } from '@kit.AbilityKit';

export default class MyAbilityStage extends AbilityStage {
  onCreate(): void {
    // Must be called in AbilityStage.onCreate. Writing it in UIAbility.onCreate is ineffective because it occurs after configuration fixation.
    appRecovery.enableAppRecovery(
      appRecovery.RestartFlag.ALWAYS_RESTART,
      appRecovery.SaveOccasionFlag.SAVE_WHEN_ERROR | appRecovery.SaveOccasionFlag.SAVE_WHEN_BACKGROUND,
      appRecovery.SaveModeFlag.SAVE_WITH_FILE
    );
  }
}
```

## Constraints

1. Only object types (`T extends object`) are supported. Basic types are not supported. Passing in basic types such as number, string, and boolean throws an [error code](../../reference/apis-arkui/errorcode-stateManagement.md). Member properties of a class support basic types and union types (such as `string | null` and `number | undefined`). `null`/`undefined` property values can be saved and restored normally.

2. The upper limit of serialized data that a single instance can save is 150KB. It is recommended that the total data does not exceed 100KB. Data exceeding the upper limit will not be saved, and the system outputs an error log to notify developers. If `notifyOnError` is passed in when calling connect, the error information is also reported through `notifyOnError`, and the application does not crash.

3. It must be called within a custom component. The [component](../../reference/apis-arkui/js-apis-stateManagement.md#recoverableconnectoptionst-s) parameter passes `this` (the component instance). The validity of component is verified at runtime. When a valid component instance is held, calling it outside the component can also connect successfully.

4. [Multiple instances](../../application-models/uiability-launch-type.md) (each window in multiton launch mode) have independent partitions. The same key in different windows does not interfere with each other.

5. Non-built-in types such as [PixelMap](../../reference/apis-image-kit/arkts-apis-image-PixelMap.md), NativePointer, and [ArrayList](../../reference/apis-arkts/js-apis-arraylist.md) are not supported.

6. When objects reference each other (circular reference), restoration is possible only when each nested class field in the cycle is initialized at declaration (such as `peer: Node = new Node()`) or annotated with [\@Type](./arkts-new-observedV2-and-trace.md). A field initialized to `null` and not annotated with \@Type cannot determine its type. When this variable is restored, it falls back to the default value, and this is reported through `notifyOnError` if `notifyOnError` is passed in when calling connect.

7. The typical usage is to modify the properties of the connected object. Reassigning the entire state variable (such as `this.draft = new Draft()`) invalidates the saved reference, and subsequent modifications are not tracked.

## Use Cases

### Saving Ordinary Objects and \@Observed-Decorated Objects

Both ordinary classes and [\@Observed](./arkts-observed-and-objectlink.md)-decorated classes can be used as the type of recoverable state variables. Nested members create instances at declaration. When restoring, data is directly filled into these created instances, and the class information of the instances is not lost (the instanceof check still holds).

```ts
import { RecoverableStorage } from '@kit.ArkUI';

// Ordinary class
class Draft {
  text: string = '';

  constructor(text: string = '') {
    this.text = text;
  }
}

@Entry
@Component
struct MyPage {
  // Connect the recoverable state variable
  @State draft: Draft = RecoverableStorage.connect({
    component: this,   // Pass in the current component instance
    type: Draft,
    defaultCreator: (): Draft => new Draft()
  });

  build() {
    Column() {
      TextInput({ text: this.draft.text })
        .onChange((v: string) => {
          this.draft.text = v;
        })
    }
  }
}
```

The usage of \@Observed-decorated classes is the same:

```ts
import { RecoverableStorage } from '@kit.ArkUI';

// @Observed-decorated class
@Observed
class Cart {
  count: number = 0;
}

@Entry
@Component
struct CartPage {
  // Connect the @Observed-decorated object
  @State cart: Cart = RecoverableStorage.connect({
    component: this,   // Pass in the current component instance
    type: Cart,
    defaultCreator: (): Cart => new Cart()
  });

  build() {
    Column() {
      Text(`count: ${this.cart.count}`)
        .onClick(() => {
          this.cart.count += 1;
        })
    }
  }
}
```

### Saving \@ObservedV2-Decorated Objects

[\@ObservedV2](./arkts-new-observedV2-and-trace.md)-decorated classes are used together with [\@Trace](./arkts-new-observedV2-and-trace.md) and [\@Type](./arkts-new-observedV2-and-trace.md). Nested objects are rebuilt driven by \@Type metadata.

```ts
import { RecoverableStorage, Type } from '@kit.ArkUI';

@ObservedV2
class Attachment {
  @Trace name: string = '';
}

// @ObservedV2-decorated class, nested members annotated with @Type
@ObservedV2
class Envelope {
  @Trace title: string = '';
  @Type(Attachment)
  attach: Attachment = new Attachment();
}

@Entry
@ComponentV2
struct MyPage {
  // Connect the recoverable state variable
  @Local env: Envelope = RecoverableStorage.connect({
    component: this,   // Pass in the current component instance
    type: Envelope,
    defaultCreator: (): Envelope => new Envelope()
  });

  build() {
    Column() {
      TextInput({ text: this.env.title })
        .onChange((v: string) => {
          this.env.title = v;
        })
    }
  }
}
```

### Saving Container Class Data

For container classes (Array/Map/Set), `defaultSubCreator` must be passed in simultaneously as the container element constructor to restore elements to class instances.

```ts
import { RecoverableStorage } from '@kit.ArkUI';

// Container element type
class CartItem {
  name: string = '';

  constructor(name: string = '') {
    this.name = name;
  }
}

@Entry
@Component
struct CartPage {
  // Connect the container class recoverable variable. defaultSubCreator restores elements to CartItem instances
  @State cart: CartItem[] = RecoverableStorage.connect({
    component: this,   // Pass in the current component instance
    type: Array<CartItem>,
    defaultCreator: (): CartItem[] => [],
    defaultSubCreator: (): CartItem => new CartItem()
  });

  build() {
    Column() {
      ForEach(this.cart, (item: CartItem) => {
        Text(item.name)
      }, (item: CartItem) => item.name)
    }
  }
}
```

### Obtaining Error Information Through notifyOnError

When save or restore fails (such as data exceeding the 150KB upper limit), the failed data will not be saved. The reason, affected keys, and additional information are reported through the callback.

```ts
import { RecoverableStorage, RecoverableStorageError } from '@kit.ArkUI';

// Type with a large string property
class BigDraft {
  data: string = '';
}

@Entry
@Component
struct BigPage {
  // Connect the recoverable state variable and register the error callback
  @State big: BigDraft = RecoverableStorage.connect({
    component: this,   // Pass in the current component instance
    type: BigDraft,
    key: 'bigDraft',
    defaultCreator: (): BigDraft => new BigDraft(),
    notifyOnError: (e: RecoverableStorageError) => {
      // Report the reason, affected keys, and additional information when save or restore fails
      console.error(`reason: ${e.reason}, keys: ${e.keys.join(',')}, message: ${e.message}`);
    }
  });

  aboutToAppear(): void {
    // Construct data exceeding the 150KB upper limit of a single instance
    this.big.data = 'a'.repeat(200 * 1024);
  }

  build() {
    Column() {
      Text(`data length: ${this.big.data.length}`)
    }
  }
}
```

When the application goes to background and triggers saving, data exceeding the upper limit will not be saved. The callback outputs the following content:

```text
reason: serialization, keys: bigDraft, message: serialize budget (153600 bytes) exceeded, 1 key(s) evicted
```
<!--no_check-->