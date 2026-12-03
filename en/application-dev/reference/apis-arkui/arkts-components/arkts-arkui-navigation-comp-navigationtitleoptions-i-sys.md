# NavigationTitleOptions (System API)

```TypeScript
declare interface NavigationTitleOptions
```

Defines the title bar options.

> **systemMaterial attribute description**
> 
> The title bar material takes effect on the background of the back button, the background of the menu button, and
> the background of the **More** dialog box of the menu. When the application-level system material switch is set to
> **disable**, the title bar material effect does not take effect regardless of the value of **systemMaterial**. For
> details about the application-level system material switch, see
> [MaterialState](../arkts-apis/arkts-arkui-uimaterial-materialstate-e.md). The effects of different values for the
> system material of the title bar are as follows:
> 
> - **undefined** (default value): When the application-level system material switch is set to **default**, the title bar has no material effect. When the application-level system material switch is set to **enable**, the default immersive material effect takes effect on the title bar.
> 
> - [Material.empty](../arkts-apis/arkts-arkui-uimaterial-material-c.md#empty): The title bar has no material effect.
> 
> - [Material](../arkts-apis/arkts-arkui-uimaterial-material-c.md): When the application-level system material switch is set to **default** or **enable**, the specified material effect takes effect.

**Since:** 11

<!--Device-unnamed-declare interface NavigationTitleOptions--><!--Device-unnamed-declare interface NavigationTitleOptions-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

## vibrancyMode

```TypeScript
vibrancyMode?: VibrancyMode
```

Vibrancy mode of the text and icons in the title bar.

Default value: **VibrancyMode.DISABLED**

**Type:** [VibrancyMode](../arkts-apis/arkts-arkui-vibrancymode-e-sys.md)

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-NavigationTitleOptions-vibrancyMode?: VibrancyMode--><!--Device-NavigationTitleOptions-vibrancyMode?: VibrancyMode-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full

**System API:** This is a system API.
