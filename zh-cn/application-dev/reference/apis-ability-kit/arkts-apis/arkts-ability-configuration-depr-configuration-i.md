# Configuration

```TypeScript
export interface Configuration
```

定义环境变化信息。Configuration是接口定义，仅做字段声明。

**起始版本：** 8

**废弃版本：** 9

**替代接口：** [Configuration/Configuration](arkts-ability-app-ability-configuration-configuration-i.md)

<!--Device-unnamed-export interface Configuration--><!--Device-unnamed-export interface Configuration-End-->

**系统能力：** SystemCapability.Ability.AbilityBase

## 导入模块

```TypeScript
import { Configuration } from '@ohos.application.Configuration';
```

## colorMode

```TypeScript
colorMode?: ConfigurationConstant.ColorMode
```

表示深浅色模式，取值范围：浅色模式（COLOR_MODE_LIGHT），深色模式（COLOR_MODE_DARK）。默认为浅色。

**类型：** [ConfigurationConstant.ColorMode](arkts-ability-configurationconstant-depr-colormode-e.md)

**起始版本：** 8

**废弃版本：** 9

**替代接口：** [colorMode](arkts-ability-app-ability-configuration-configuration-i.md#colormode)

<!--Device-Configuration-colorMode?: ConfigurationConstant.ColorMode--><!--Device-Configuration-colorMode?: ConfigurationConstant.ColorMode-End-->

**系统能力：** SystemCapability.Ability.AbilityBase

## language

```TypeScript
language?: string
```

表示应用程序的当前语言。例如：zh。

**类型：** string

**起始版本：** 8

**废弃版本：** 9

**替代接口：** [language](arkts-ability-app-ability-configuration-configuration-i.md#language)

<!--Device-Configuration-language?: string--><!--Device-Configuration-language?: string-End-->

**系统能力：** SystemCapability.Ability.AbilityBase
