# Configuration

```TypeScript
export interface Configuration
```

The module defines environment change information. Configuration is an interface definition and is used only for field declaration.

**Since:** 8

**Deprecated since:** 9

**Substitutes:** [Configuration/Configuration](arkts-ability-app-ability-configuration-configuration-i.md)

<!--Device-unnamed-export interface Configuration--><!--Device-unnamed-export interface Configuration-End-->

**System capability:** SystemCapability.Ability.AbilityBase

## Modules to Import

```TypeScript
import { Configuration } from '@ohos.application.Configuration';
```

## colorMode

```TypeScript
colorMode?: ConfigurationConstant.ColorMode
```

Color mode, which can be **COLOR_MODE_LIGHT** or **COLOR_MODE_DARK**. The default value is **COLOR_MODE_LIGHT**.

**Type:** [ConfigurationConstant.ColorMode](arkts-ability-configurationconstant-depr-colormode-e.md)

**Since:** 8

**Deprecated since:** 9

**Substitutes:** [colorMode](arkts-ability-app-ability-configuration-configuration-i.md#colormode)

<!--Device-Configuration-colorMode?: ConfigurationConstant.ColorMode--><!--Device-Configuration-colorMode?: ConfigurationConstant.ColorMode-End-->

**System capability:** SystemCapability.Ability.AbilityBase

## language

```TypeScript
language?: string
```

Language of the application, for example, **zh**.

**Type:** string

**Since:** 8

**Deprecated since:** 9

**Substitutes:** [language](arkts-ability-app-ability-configuration-configuration-i.md#language)

<!--Device-Configuration-language?: string--><!--Device-Configuration-language?: string-End-->

**System capability:** SystemCapability.Ability.AbilityBase
