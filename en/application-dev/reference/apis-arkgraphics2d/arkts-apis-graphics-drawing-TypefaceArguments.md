# Class (TypefaceArguments)

<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Graphics-->
<!--Owner: @dreamyhhh-->
<!--Designer: @wanyanglan-->
<!--Tester: @nobuggers-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=4d5dd94b496dba8d58ba2e28c790aa9eed38b52c translatedAt=2026-11-25T11:54:39.238Z pushedAt=2026-11-28T02:08:40.893Z nl=1 -->

Provides a class for configuring font attributes, used to configure the attribute parameters of a variable font (such as axis tags like the font weight dimension and their corresponding attribute values).

> **NOTE**
>
> - The initial APIs of this module are supported since API version 11. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> - The initial APIs of this class are supported since API version 20.
>
> - This module uses the physical pixel unit, px.
>
> - The module operates under a single-threaded model. The caller needs to manage thread safety and context state transitions.

## Modules to Import

```ts
import { drawing } from '@kit.ArkGraphics2D';
```

## constructor<sup>20+</sup>

constructor()

Constructor for typeface arguments.

**Atomic service API**: This API can be used in atomic services since API version 22.

**System capability**: SystemCapability.Graphics.Drawing

**Example**

```ts
import { drawing } from '@kit.ArkGraphics2D';
let typefaceArgument = new drawing.TypefaceArguments();
```

## addVariation<sup>20+</sup>

addVariation(axis: string, value: number)

Adds a variable dimension axis tag and its corresponding attribute value to the font attributes.

**Atomic service API**: This API can be used in atomic services since API version 22.

**System capability**: SystemCapability.Graphics.Drawing

**Parameters**
| Name        | Type                                      | Mandatory  | Description            |
| ----------- | ---------------------------------------- | ---- | -------------------   |
| axis  | string           | Yes   | Variable-dimension axis label of the font attribute object. The supported labels depend on the loaded font file. For details about the supported attributes and label values, see the corresponding font file.   |
| value | number           | Yes   | Attribute value corresponding to the variable-dimension axis label of the font attribute object. The value must be within the range supported by the font file. Otherwise, it does not take effect. If the attribute value is less than the supported minimum, it defaults to the minimum. If the attribute value is greater than the supported maximum, it defaults to the maximum. Open the corresponding font file to view the supported attribute values.    |

**Error codes**

For details about the following error code, see [Drawing and Display Error Codes](../apis-arkgraphics2d/errorcode-drawing.md).

| ID| Error Message|
| ------- | --------------------------------------------|
| 25900001 | Parameter error.Possible causes: Incorrect parameter range. |

**Example**

```ts
import { drawing } from '@kit.ArkGraphics2D';

let typefaceArgument = new drawing.TypefaceArguments();
typefaceArgument.addVariation('wght', 10);
```
