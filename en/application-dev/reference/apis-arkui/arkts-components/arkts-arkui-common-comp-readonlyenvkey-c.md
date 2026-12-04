# ReadonlyEnvKey

```TypeScript
declare class ReadonlyEnvKey
```

Defines the set of read-only system environment variable keys, which are used to obtain the corresponding system environment variables through the **\@Env** decorator.

**Since:** 26.0.0

<!--Device-unnamed-declare class ReadonlyEnvKey--><!--Device-unnamed-declare class ReadonlyEnvKey-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## WINDOW_AVOID_AREA

```TypeScript
static readonly WINDOW_AVOID_AREA: ReadonlySystemEnvKey<window.UIEnvWindowAvoidAreaInfoVP>
```

System environment avoidarea key that is used to obtain the avoid area of the window, measured in vp.

**Type:** [ReadonlySystemEnvKey](arkts-arkui-common-comp-readonlysystemenvkey-c.md)&lt;[window.UIEnvWindowAvoidAreaInfoVP](../arkts-apis/arkts-arkui-window-uienvwindowavoidareainfovp-i.md)&gt;

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.0.

<!--Device-ReadonlyEnvKey-static readonly WINDOW_AVOID_AREA: ReadonlySystemEnvKey<window.UIEnvWindowAvoidAreaInfoVP>--><!--Device-ReadonlyEnvKey-static readonly WINDOW_AVOID_AREA: ReadonlySystemEnvKey<window.UIEnvWindowAvoidAreaInfoVP>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## WINDOW_AVOID_AREA_PX

```TypeScript
static readonly WINDOW_AVOID_AREA_PX: ReadonlySystemEnvKey<window.UIEnvWindowAvoidAreaInfoPX>
```

System environment avoidarea key that is used to obtain the avoid area of the window, measured in px.

**Type:** [ReadonlySystemEnvKey](arkts-arkui-common-comp-readonlysystemenvkey-c.md)&lt;[window.UIEnvWindowAvoidAreaInfoPX](../arkts-apis/arkts-arkui-window-uienvwindowavoidareainfopx-i.md)&gt;

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.0.

<!--Device-ReadonlyEnvKey-static readonly WINDOW_AVOID_AREA_PX: ReadonlySystemEnvKey<window.UIEnvWindowAvoidAreaInfoPX>--><!--Device-ReadonlyEnvKey-static readonly WINDOW_AVOID_AREA_PX: ReadonlySystemEnvKey<window.UIEnvWindowAvoidAreaInfoPX>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## WINDOW_DISPLAY_ID

```TypeScript
static readonly WINDOW_DISPLAY_ID: ReadonlySystemEnvKey<number>
```

System environmental displayid key that is used to obtain the display id of the window.

**Type:** [ReadonlySystemEnvKey](arkts-arkui-common-comp-readonlysystemenvkey-c.md)&lt;number&gt;

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.0.

<!--Device-ReadonlyEnvKey-static readonly WINDOW_DISPLAY_ID: ReadonlySystemEnvKey<long>--><!--Device-ReadonlyEnvKey-static readonly WINDOW_DISPLAY_ID: ReadonlySystemEnvKey<long>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## WINDOW_IS_FOCUSED

```TypeScript
static readonly WINDOW_IS_FOCUSED: ReadonlySystemEnvKey<boolean>
```

System environment windowisfocused key that is used to obtain whether the window is focused or not.

**Type:** [ReadonlySystemEnvKey](arkts-arkui-common-comp-readonlysystemenvkey-c.md)&lt;boolean&gt;

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ReadonlyEnvKey-static readonly WINDOW_IS_FOCUSED: ReadonlySystemEnvKey<boolean>--><!--Device-ReadonlyEnvKey-static readonly WINDOW_IS_FOCUSED: ReadonlySystemEnvKey<boolean>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## WINDOW_IS_HIGHLIGHTED

```TypeScript
static readonly WINDOW_IS_HIGHLIGHTED: ReadonlySystemEnvKey<boolean>
```

System environment windowishighlighted key that is used to obtain whether the window is highlighted or not.

**Type:** [ReadonlySystemEnvKey](arkts-arkui-common-comp-readonlysystemenvkey-c.md)&lt;boolean&gt;

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-ReadonlyEnvKey-static readonly WINDOW_IS_HIGHLIGHTED: ReadonlySystemEnvKey<boolean>--><!--Device-ReadonlyEnvKey-static readonly WINDOW_IS_HIGHLIGHTED: ReadonlySystemEnvKey<boolean>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## WINDOW_SIZE

```TypeScript
static readonly WINDOW_SIZE: ReadonlySystemEnvKey<window.SizeInVP>
```

System environment windowsize key that is used to obtain the size of the window, measured in vp.

**Type:** [ReadonlySystemEnvKey](arkts-arkui-common-comp-readonlysystemenvkey-c.md)&lt;[window.SizeInVP](../arkts-apis/arkts-arkui-window-sizeinvp-i.md)&gt;

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.0.

<!--Device-ReadonlyEnvKey-static readonly WINDOW_SIZE: ReadonlySystemEnvKey<window.SizeInVP>--><!--Device-ReadonlyEnvKey-static readonly WINDOW_SIZE: ReadonlySystemEnvKey<window.SizeInVP>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## WINDOW_SIZE_PX

```TypeScript
static readonly WINDOW_SIZE_PX: ReadonlySystemEnvKey<window.Size>
```

System environment windowsize key that is used to obtain the size of the window, measured in px.

**Type:** [ReadonlySystemEnvKey](arkts-arkui-common-comp-readonlysystemenvkey-c.md)&lt;[window.Size](arkts-arkui-canvas-comp-size-i.md)&gt;

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.0.

<!--Device-ReadonlyEnvKey-static readonly WINDOW_SIZE_PX: ReadonlySystemEnvKey<window.Size>--><!--Device-ReadonlyEnvKey-static readonly WINDOW_SIZE_PX: ReadonlySystemEnvKey<window.Size>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## WINDOW_SYSTEM_DENSITY

```TypeScript
static readonly WINDOW_SYSTEM_DENSITY: ReadonlySystemEnvKey<number>
```

System environmental system density key that is used to obtain the system density of the display where the window is located.

**Type:** [ReadonlySystemEnvKey](arkts-arkui-common-comp-readonlysystemenvkey-c.md)&lt;number&gt;

**Since:** 26.0.0

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 26.0.0.

<!--Device-ReadonlyEnvKey-static readonly WINDOW_SYSTEM_DENSITY: ReadonlySystemEnvKey<double>--><!--Device-ReadonlyEnvKey-static readonly WINDOW_SYSTEM_DENSITY: ReadonlySystemEnvKey<double>-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
