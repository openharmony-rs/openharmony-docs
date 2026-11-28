# Enums

<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Graphics-->
<!--Owner: @dreamyhhh-->
<!--Designer: @wanyanglan-->
<!--Tester: @nobuggers-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=591f54cb7b5fc4e7ea6353da26ac5baeb350a279 translatedAt=2026-11-25T11:34:32.558Z pushedAt=2026-11-27T02:05:35.208Z nl=1 -->

> **NOTE**
>
> - The initial APIs of this module are supported since API version 11. Newly added APIs will be marked with a superscript to indicate their earliest API version.
>
> - This module uses the physical pixel unit, px.
>
> - The module operates under a single-threaded model. The caller needs to manage thread safety and context state transitions.

## BlendMode

Enumerates the blend modes. A blend mode combines two colors (source color and destination color) in a specific way to create a new color. This is commonly used in graphics operations like overlaying, filtering, and masking. The blending process applies the same logic to the red, green, and blue color channels separately. The alpha channel, however, is handled according to the specific definitions of each blend mode.

For brevity, the following abbreviations are used:

s: source; d: destination; sa: source alpha; da: destination alpha.

The following abbreviations are used in the calculation result:

**r**: used when the calculation method is the same for the four channels (alpha, red, green, and blue channels). **ra**: used when only the alpha channel is manipulated. **rc**: used when the other three color channels are manipulated.

The table below shows the effect of each blend mode, where the yellow rectangle is the source and the blue circle is the destination.

**System capability**: SystemCapability.Graphics.Drawing

| Name       | Value  | Description                                                        | Diagram  |
| ----------- | ---- | ------------------------------------------------------------ | -------- |
| CLEAR       | 0    | Clear mode, r = 0, set to fully transparent.                                | ![CLEAR](figures/BlendMode-Clear.png) |
| SRC         | 1    | r = s, all four channels of the result are equal to the four channels of the source, that is, the result equals the source. Replaces the destination pixel with the source pixel. | ![SRC](figures/BlendMode-Src.png) |
| DST         | 2    | r = d, all four channels of the result are equal to the four channels of the destination, that is, the result equals the destination. Keeps the destination pixel unchanged. | ![DST](figures/BlendMode-Dst.png) |
| SRC_OVER    | 3    | r = s + (1 - sa) * d, draws the source pixel above the destination pixel, taking into account the opacity of the source pixel. | ![SRC_OVER](figures/BlendMode-SrcOver.png) |
| DST_OVER    | 4    | r = d + (1 - da) * s, draws the destination pixel above the source pixel, taking into account the opacity of the destination pixel. | ![DST_OVER](figures/BlendMode-DstOver.png) |
| SRC_IN      | 5    | r = s * da, keeps only the intersection of the source pixel and the opaque part of the destination. | ![SRC_IN](figures/BlendMode-SrcIn.png) |
| DST_IN      | 6    | r = d * sa, keeps only the intersection of the destination pixel and the opaque part of the source. | ![DST_IN](figures/BlendMode-DstIn.png) |
| SRC_OUT     | 7    | r = s * (1 - da), keeps the part of the source pixel that does not overlap the destination. | ![SRC_OUT](figures/BlendMode-SrcOut.png) |
| DST_OUT     | 8    | r = d * (1 - sa), keeps the part of the destination pixel that does not overlap the source. | ![DST_OUT](figures/BlendMode-DstOut.png) |
| SRC_ATOP    | 9    | r = s * da + d * (1 - sa), the source pixel covers the destination pixel, and the source pixel is displayed only on the opaque part of the destination. | ![SRC_ATOP](figures/BlendMode-SrcATop.png) |
| DST_ATOP    | 10   | r = d * sa + s * (1 - da), the destination pixel covers the source pixel, and the destination pixel is displayed only on the opaque part of the source. | ![DST_ATOP](figures/BlendMode-DstATop.png) |
| XOR         | 11   | r = s * (1 - da) + d * (1 - sa), displays only the non-overlapping parts of the source pixel and the destination pixel. | ![XOR](figures/BlendMode-Xor.png) |
| PLUS        | 12   | r = min(s + d, 1), adds the color values of the source and destination pixels.                   | ![PLUS](figures/BlendMode-Plus.png) |
| MODULATE    | 13   | r = s * d, multiplies the color values of the source and destination pixels.                           | ![MODULATE](figures/BlendMode-Modulate.png) |
| SCREEN      | 14   | Screen mode, r = s + d - s * d, inverts the color values of the source and destination pixels, multiplies them, and then inverts the result again, which is usually brighter. | ![SCREEN](figures/BlendMode-Screen.png) |
| OVERLAY     | 15   | Overlay mode, selectively applies the MULTIPLY or SCREEN mode according to the brightness of the destination pixel to enhance contrast. | ![OVERLAY](figures/BlendMode-Overlay.png) |
| DARKEN      | 16   | Darken mode, rc = s + d - max(s * da, d * sa), ra = s + (1 - sa) * d, takes the darker color value of the source and destination pixels. | ![DARKEN](figures/BlendMode-Darken.png) |
| LIGHTEN     | 17   | Lighten mode, rc = s + d - min(s * da, d * sa), ra = s + (1 - sa) * d, takes the lighter color value of the source and destination pixels. | ![LIGHTEN](figures/BlendMode-Lighten.png) |
| COLOR_DODGE | 18   | Color dodge mode, brightens the destination pixel to reflect the source pixel by reducing the contrast.           | ![COLOR_DODGE](figures/BlendMode-ColorDodge.png) |
| COLOR_BURN  | 19   | Color burn mode, darkens the destination pixel to reflect the source pixel by increasing the contrast.           | ![COLOR_BURN](figures/BlendMode-ColorBurn.png) |
| HARD_LIGHT  | 20   | Hard light mode, selectively applies the MULTIPLY or SCREEN mode according to the brightness of the source pixel.    | ![HARD_LIGHT](figures/BlendMode-HardLight.png) |
| SOFT_LIGHT  | 21   | Soft light mode, softly brightens or darkens the destination pixel according to the brightness of the source pixel.             | ![SOFT_LIGHT](figures/BlendMode-SoftLight.png) |
| DIFFERENCE  | 22   | Difference mode, rc = s + d - 2 * (min(s * da, d * sa)), ra = s + (1 - sa) * d, calculates the difference between the color values of the source and destination pixels. | ![DIFFERENCE](figures/BlendMode-Difference.png) |
| EXCLUSION   | 23   | Exclusion mode, rc = s + d - 2 * (s * d), ra = s + (1 - sa) * d, similar to DIFFERENCE but with lower contrast. | ![EXCLUSION](figures/BlendMode-Exclusion.png) |
| MULTIPLY    | 24   | Multiply mode, r = s * (1 - da) + d * (1 - sa) + s * d, multiplies the color values of the source and destination pixels, and the result is usually darker. | ![MULTIPLY](figures/BlendMode-Multiply.png) |
| HUE         | 25   | Hue mode, uses the hue of the source pixel and the saturation and luminosity of the destination pixel.               | ![HUE](figures/BlendMode-Hue.png) |
| SATURATION  | 26   | Saturation mode, uses the saturation of the source pixel and the hue and luminosity of the destination pixel.             | ![SATURATION](figures/BlendMode-Saturation.png) |
| COLOR       | 27   | Color mode, uses the hue and saturation of the source pixel and the luminosity of the destination pixel.               | ![COLOR](figures/BlendMode-Color.png) |
| LUMINOSITY  | 28   | Luminosity mode, uses the luminosity of the source pixel and the hue and saturation of the destination pixel.               | ![LUMINOSITY](figures/BlendMode-Luminosity.png) |

## PathMeasureMatrixFlags<sup>12+</sup>

Enumerates the matrix information dimensions in path measurement, commonly used in animation scenarios where an object moves along a path. The position matrix contains the coordinate translation information of a point on the path; the tangent matrix contains the rotation transformation information of the tangent direction at a point on the path; the position and tangent matrix contains both position and tangent information, providing complete path geometry information.

**System capability**: SystemCapability.Graphics.Drawing

| Name       | Value  | Description                                                        |
| ----------- | ---- | ------------------------------------------------------------ |
| GET_POSITION_MATRIX        | 0    | Matrix corresponding to the position information.                                           |
| GET_TANGENT_MATRIX          | 1    | Matrix corresponding to the tangent information.|
| GET_POSITION_AND_TANGENT_MATRIX    | 2     | Matrix corresponding to the position and tangent information.|

## SrcRectConstraint<sup>12+</sup>

Enumerates the source rectangle constraint types, used to specify whether to restrict the sampling range (the range from which image pixels are read) to the source rectangle area when drawing an image on a canvas.

**System capability**: SystemCapability.Graphics.Drawing

| Name       | Value  | Description                                                        |
| ----------- | ---- | ------------------------------------------------------------ |
| STRICT         | 0    | The sampling range is strictly confined to the source rectangle, resulting in a slow sampling speed.                                           |
| FAST           | 1    | The sampling range is not limited to the source rectangle and can extend beyond it, allowing for a high sampling speed.|

## ShadowFlag<sup>12+</sup>

Enumerates the shadow drawing behaviors.

**System capability**: SystemCapability.Graphics.Drawing

| Name                        | Value   | Description                |
| -------------------------- | ---- | ------------------ |
| NONE      | 0    | No shadow effect is used.       |
| TRANSPARENT_OCCLUDER | 1    | The occluder is translucent.        |
| GEOMETRIC_ONLY    | 2    | Only the geometric shadow effect is used.       |
| ALL           | 3    | Shadow effects are combined, including the translucent occluder and geometric shadow.|

## PathOp<sup>12+</sup>

Enumerates the path operation types. It is often used in path combination and clipping scenarios.

**System capability**: SystemCapability.Graphics.Drawing

| Name                  | Value  | Description                          |
| ---------------------- | ---- | ------------------------------ |
| DIFFERENCE     | 0    | Difference operation. Retains the areas of the first path that do not overlap with the second path. Applicable to scenarios where certain areas need to be subtracted from a path. |
| INTERSECT    | 1    | Intersection operation. Retains the overlapping areas of the two paths. Applicable to scenarios where the intersection of paths needs to be obtained. |
| UNION    | 2    | Union operation. Merges all areas of the two paths. Applicable to scenarios where multiple paths need to be merged. |
| XOR     | 3    | Exclusive OR operation. Retains the non-overlapping areas of the two paths. Applicable to scenarios where the non-overlapping parts of paths need to be obtained. |
| REVERSE_DIFFERENCE     | 4    | Reverse difference operation. Retains the areas of the second path that do not overlap with the first path. Applicable to scenarios where areas need to be subtracted from a path in reverse. |

## PathIteratorVerb<sup>18+</sup>

Enumerates the path operation types contained in an iterator, which can be used to read the operation instructions of a path. It is commonly used in scenarios that require parsing the path composition, such as path analysis, path transformation, and path animation.

**System capability**: SystemCapability.Graphics.Drawing

| Name | Value  | Description                          |
| ----- | ---- | ------------------------------ |
| MOVE  | 0    | Sets the start point.|
| LINE  | 1    | Adds a line segment.|
| QUAD  | 2    | Adds a quadratic Bezier curve for smooth transitions.|
| CONIC | 3    | Adds a conic curve.|
| CUBIC | 4    | Adds a cubic Bezier curve for smooth transitions.|
| CLOSE | 5    | Closes a path.|
| DONE  | CLOSE + 1    | The path setting is complete.|

## TextEncoding

Enumerates the text encoding types.

**Atomic service API**: This API can be used in atomic services since API version 22.

**System capability**: SystemCapability.Graphics.Drawing

| Name                  | Value  | Description                          |
| ---------------------- | ---- | ------------------------------ |
| TEXT_ENCODING_UTF8     | 0    | UTF-8 or ASCII encoding. UTF-8 uses 1 to 4 bytes to represent a character, and ASCII uses 1 byte to represent a character. |
| TEXT_ENCODING_UTF16    | 1    | Uses 2 bytes to represent most Unicode characters. |
| TEXT_ENCODING_UTF32    | 2    | Uses 4 bytes to represent all Unicode characters.   |
| TEXT_ENCODING_GLYPH_ID | 3    | Two bytes are used to indicate the glyph index.  |

## ClipOp<sup>12+</sup>

Enumerates the canvas clipping modes.

**System capability**: SystemCapability.Graphics.Drawing

| Name                | Value   | Description          | Diagram  |
| ------------------ | ---- | ---------------- | -------- |
| DIFFERENCE | 0    | Clips a specified area. That is, the difference set is obtained. | ![DIFFERENCE](figures/ClipOp-Difference.png) |
| INTERSECT  | 1    | Retains a specified area. That is, the intersection is obtained. | ![INTERSECT](figures/ClipOp-Intersect.png) |

> **NOTE**
>
> The diagrams show the result of cropping a circle based on different enumerated values after a rectangle is cropped in INTERSECT mode. The green area is the final area obtained.

## FilterMode<sup>12+</sup>

Enumerates the filter modes.

**System capability**: SystemCapability.Graphics.Drawing

| Name                 | Value   | Description     |
| ------------------- | ---- | ------- |
| FILTER_MODE_NEAREST | 0    | Nearest filter mode, which uses the nearest pixel for sampling. |
| FILTER_MODE_LINEAR  | 1    | Linear filter mode, which uses the weighted average of surrounding pixels for sampling. |

## PathDirection<sup>12+</sup>

Enumerates the directions of a closed contour.

**System capability**: SystemCapability.Graphics.Drawing

| Name                 | Value   | Description     |
| ------------------- | ---- | ------- |
| CLOCKWISE   | 0    | Adds a closed contour clockwise.|
| COUNTER_CLOCKWISE  | 1    | Adds a closed contour counterclockwise.|

## PathFillType<sup>12+</sup>

Enumerates the fill types of a path.

**System capability**: SystemCapability.Graphics.Drawing

| Name                 | Value   | Description     |
| ------------------- | ---- | ------- |
| WINDING   | 0    | Specifies that "inside" is computed by a non-zero sum of signed edge crossings. Specifically, draws a point and emits a ray in any direction. A count is used to record the number of intersection points of the ray and path, and the initial count is 0. When encountering a clockwise intersection point (the path passes from the left to the right of the ray), the count increases by 1. When encountering a counterclockwise intersection point (the path passes from the right to the left of the ray), the count decreases by 1. If the final count is not 0, the point is inside the path and needs to be colored. If the final count is 0, the point is not colored.|
| EVEN_ODD  | 1    | Specifies that "inside" is computed by an odd number of edge crossings. Specifically, draws a point and emits a ray in any direction. If the number of intersection points of the ray and path is an odd number, the point is considered to be inside the path and needs to be colored. If the number is an even number, the point is not colored.|
| INVERSE_WINDING  | 2    | The inverse of the WINDING fill rule. If the final count is not 0, the point is considered inside the path and is not filled; if the count is 0, the point is filled. |
| INVERSE_EVEN_ODD  | 3    | The inverse of the EVEN_ODD fill rule. If the count of times the ray intersects the path is odd, the point is considered inside the path and is not filled; if the count is even, the point is filled. |

> **NOTE**<br>
> ![WINDING&EVEN_ODD](figures/PathFillType-Winding-Even-Odd.png)<br>
> As shown in the figure, the ring is the path, the arrow indicates the direction of the path, p is an arbitrary point in the area, the blue line is the ray starting from point p, and the black arrow indicates the result of filling the path with blue under the corresponding fill rule. Under the WINDING fill rule, the number of intersections between the ray and the path is 2, which is not 0, so point p is filled; under the EVEN_ODD fill rule, the number of intersections between the ray and the path is 2, which is an even number, so point p is not filled.

## PointMode<sup>12+</sup>

Enumerates the ways of drawing an array of points.

**System capability**: SystemCapability.Graphics.Drawing

| Name                | Value   | Description           |
| ------------------ | ---- | ------------- |
| POINTS  | 0    | Draws each point separately.     |
| LINES   | 1    | Draws every two points as a line segment.   |
| POLYGON | 2    | Draws an array of points as an open polygon.|

## FontEdging<sup>12+</sup>

Enumerates the font edging types.

> **NOTE**
>
> FontEdging does not support bitmap fonts (such as dot-matrix fonts and emoji).

**Atomic service API**: This API can be used in atomic services since API version 22.

**System capability**: SystemCapability.Graphics.Drawing

| Name                 | Value   | Description     |
| ------------------- | ---- | ------- |
| ALIAS | 0    | No anti-aliasing processing is used.|
| ANTI_ALIAS  | 1    | Uses anti-aliasing to smooth the jagged edges.|
| SUBPIXEL_ANTI_ALIAS  | 2    | Uses sub-pixel anti-aliasing to provide a smoother effect for jagged edges.|

## FontHinting<sup>12+</sup>

Enumerates the font hinting types.

**Atomic service API**: This API can be used in atomic services since API version 22.

**System capability**: SystemCapability.Graphics.Drawing

| Name                 | Value   | Description     |
| ------------------- | ---- | ------- |
| NONE    | 0    | No font hinting is used.|
| SLIGHT  | 1    | Slight font hinting is used to improve contrast.|
| NORMAL  | 2    | Normal font hinting is used to improve contrast.|
| FULL    | 3    | Full font hinting is used to improve contrast.|

## FontMetricsFlags<sup>12+</sup>

Enumerates the font measurement flags, which indicate whether the data of each field in the font metrics is valid. It is commonly used in scenarios that require obtaining detailed font measurement information, such as precise text layout and custom text rendering.

**Atomic service API**: This API can be used in atomic services since API version 22.

**System capability**: SystemCapability.Graphics.Drawing

| Name                         | Value       | Description                          |
| ----------------------------- | --------- | ------------------------------ |
| UNDERLINE_THICKNESS_VALID     | 1 << 0    | Indicates that the underlineThickness (underline thickness) field in the [FontMetrics](arkts-apis-graphics-drawing-i.md#fontmetrics) struct is valid.    |
| UNDERLINE_POSITION_VALID      | 1 << 1    | The **underlinePosition** field is valid. |
| STRIKETHROUGH_THICKNESS_VALID | 1 << 2    | Indicates that the strikethroughThickness (strikethrough thickness) field in the [FontMetrics](arkts-apis-graphics-drawing-i.md#fontmetrics) struct is valid.|
| STRIKETHROUGH_POSITION_VALID  | 1 << 3    | Indicates that the strikethroughPosition (strikethrough position) field in the [FontMetrics](arkts-apis-graphics-drawing-i.md#fontmetrics) struct is valid.  |
| BOUNDS_INVALID                | 1 << 4    | The boundary measurement values (such as **top**, **bottom**, **xMin**, and **xMax**) are invalid. |

## RectType<sup>12+</sup>

Enumerates the rectangle types used to fill the lattices, used to specify the fill mode of each rectangle area when drawing an image by segmentation. Used only in [Lattice](arkts-apis-graphics-drawing-Lattice.md).

**System capability**: SystemCapability.Graphics.Drawing

| Name        | Value  | Description                                                            |
| ------------ | ---- | --------------------------------------------------------------- |
| DEFAULT      | 0    | Draws an image into the lattice.                                         |
| TRANSPARENT  | 1    | Sets the lattice to transparent.                                         |
| FIXEDCOLOR   | 2    | Draws the colors in the **fColors** array in [Lattice](arkts-apis-graphics-drawing-Lattice.md) into a lattice.      |

## PathDashStyle<sup>18+</sup>

Enumerates the drawing styles for path effects.

**System capability**: SystemCapability.Graphics.Drawing

| Name  | Value| Description              |
| ------ | - | ------------------ |
| TRANSLATE | 0 | Translates only, not rotating with the path.|
| ROTATE  | 1 | Rotates with the path.|
| MORPH  | 2 | Rotates with the path and stretches or compresses at turns to enhance smoothness.|

## TileMode<sup>12+</sup>

Enumerates the tile modes of the shader effect.

**System capability**: SystemCapability.Graphics.Drawing

| Name                  | Value  | Description                          |
| ---------------------- | ---- | ------------------------------ |
| CLAMP     | 0    | Replicates the edge color if the shader effect draws outside of its original boundary.|
| REPEAT    | 1    | Repeats the shader effect in both horizontal and vertical directions.|
| MIRROR    | 2    | Repeats the shader effect in both horizontal and vertical directions, alternating mirror images.|
| DECAL     | 3    | Renders the shader effect only within the original boundary.|

## JoinStyle<sup>12+</sup>

Enumerates the join styles of a pen. The join style defines the shape of the joints of a polyline segment drawn by the pen.

**System capability**: SystemCapability.Graphics.Drawing

| Name       | Value  | Description                                                        | Diagram  |
| ----------- | ---- | ----------------------------------------------------------- | -------- |
| MITER_JOIN | 0    | The corner type is a miter. If the angle of the polyline is small, the miter is long and must be limited by the miter limit. | ![MITER_JOIN](figures/JoinStyle-Miter-Join.png) |
| ROUND_JOIN | 1    | The corner type is round. | ![ROUND_JOIN](figures/JoinStyle-Round-Join.png) |
| BEVEL_JOIN | 2    | The corner type is bevel. | ![BEVEL_JOIN](figures/JoinStyle-Bevel-Join.png) |

## CapStyle<sup>12+</sup>

Enumerates the cap styles of a pen. The cap style defines the style of both ends of a line segment drawn by the pen.

**System capability**: SystemCapability.Graphics.Drawing

| Name       | Value  | Description                                                        | Diagram  |
| ---------- | ---- | ----------------------------------------------------------- | -------- |
| FLAT_CAP   | 0    | No line cap style is applied; the line is cut off squarely at the head and tail endpoints. | ![FLAT_CAP](figures/CapStyle-Flat-Cap.jpg) |
| SQUARE_CAP | 1    | The line cap style is a square. A square is added at the head and tail endpoints of the line. The square has the same width as the line segment and a height equal to half the line width. | ![SQUARE_CAP](figures/CapStyle-Square-Cap.jpg) |
| ROUND_CAP  | 2    | The line cap style is an arc. A semicircular arc is added at the head and tail endpoints of the line. The diameter of the semicircle is the same as the line segment width. | ![ROUND_CAP](figures/CapStyle-Round-Cap.jpg) |

## BlurType<sup>12+</sup>

Enumerates the operation types in mask filter blur. A mask is used to define the drawable area of an image, and a filter is used to apply visual effects such as blur. This enumeration controls how the blur effect is applied to the area defined by the mask.

**System capability**: SystemCapability.Graphics.Drawing

| Name  | Value| Description              | Diagram  |
| ------ | - | ------------------ | -------- |
| NORMAL | 0 | Full blur. Both the outer edge and the inner solid area are blurred. | ![NORMAL](figures/BlurType-Normal.png) |
| SOLID  | 1 | The inner solid area remains unchanged, and only the outer edge is blurred. | ![SOLID](figures/BlurType-Solid.png) |
| OUTER  | 2 | Only the outer edge is blurred, and the inner solid area is fully transparent. | ![OUTER](figures/BlurType-Outer.png) |
| INNER  | 3 | Only the inner solid area is blurred, and the outer edge remains clear. | ![INNER](figures/BlurType-Inner.png) |

## ScaleToFit<sup>12+</sup>

Enumerates the modes of scaling a source rectangle into a destination rectangle.

**System capability**: SystemCapability.Graphics.Drawing

| Name                  | Value  | Description                          |
| ---------------------- | ---- | ------------------------------ |
| FILL_SCALE_TO_FIT     | 0    | Scales the source rectangle to completely fill the destination rectangle, potentially changing the aspect ratio of the source rectangle. |
| START_SCALE_TO_FIT    | 1    | Scales the source rectangle, preserving its aspect ratio, to align it to the upper left corner of the destination rectangle.|
| CENTER_SCALE_TO_FIT    | 2    | Scales the source rectangle, preserving its aspect ratio, to align it to the center of the destination rectangle.  |
| END_SCALE_TO_FIT | 3    | Scales the source rectangle, preserving its aspect ratio, to align it to the lower right corner of the destination rectangle.  |

## RegionOp<sup>12+</sup>

Enumerates the operations for combining two regions. It is commonly used in scenarios such as graphics editing and clipping area calculation that require combining multiple areas.

**System capability**: SystemCapability.Graphics.Drawing

| Name                  | Value  | Description                          | Diagram  |
| --------------------- | ---- | ------------------------------ | -------- |
| DIFFERENCE         | 0    | Subtraction of two areas, subtracting the second area from the first. Suitable for scenarios where a specific area needs to be clipped.  | ![DIFFERENCE](figures/RegionOp-Difference.png) |
| INTERSECT          | 1    | Intersection of two areas, retaining the overlapping part of the two areas. Suitable for scenarios where the common area needs to be obtained. | ![INTERSECT](figures/RegionOp-Intersect.png) |
| UNION              | 2    | Union of two areas, merging all parts of the two areas. Suitable for scenarios where areas need to be merged.   | ![UNION](figures/RegionOpe-Union.png) |
| XOR                | 3    | XOR operation on two areas, retaining the non-overlapping parts of the two areas. Suitable for scenarios where the non-overlapping area needs to be obtained.   | ![XOR](figures/RegionOp-Xor.png) |
| REVERSE_DIFFERENCE | 4    | Reverse subtraction of two areas, subtracting the first area from the second. Suitable for scenarios where reverse clipping is needed.   | ![REVERSE_DIFFERENCE](figures/RegionOp-Reverse-difference.png) |
| REPLACE            | 5    | Replacement of two areas, completely replacing the first area with the second. Suitable for scenarios where complete coverage is needed.   | ![REPLACE](figures/RegionOp-Replace.png) |

> **NOTE**
>
> The schematic diagram shows the result obtained by combining a red region with a blue region at different operation mode. The green region is the region obtained.

## CornerPos<sup>12+</sup>

Enumerates the corner positions of a rounded rectangle.

**System capability**: SystemCapability.Graphics.Drawing

| Name                  | Value  | Description                          |
| --------------------- | ---- | ------------------------------ | 
| TOP_LEFT_POS          | 0    | Top left corner of the rounded rectangle. |
| TOP_RIGHT_POS         | 1    | Top right corner of the rounded rectangle.|
| BOTTOM_RIGHT_POS      | 2    | Bottom right corner of the rounded rectangle.  |
| BOTTOM_LEFT_POS       | 3    | Bottom left corner of the rounded rectangle.  |

## VertexMode<sup>23+</sup>

Enumerates the connection modes for vertex drawing.

**System capability**: SystemCapability.Graphics.Drawing

| Name                  | Value  | Description                          | Diagram  |
| --------------------- | ---- | ------------------------------ | -------- |
| TRIANGLES_VERTEXMODE           | 0    | Vertices are grouped into sets of three in order, each constituting an independent triangle. |![TRIANGLES_VERTEXMODE](figures/Triangles-VertexMode.png) |
| TRIANGLESSTRIP_VERTEXMODE          | 1    | Consecutive triangles share an edge, which is efficient for continuous surfaces. |![TRIANGLESSTRIP_VERTEXMODE](figures/TrianglesStrip-VertexMode.png) |
| TRIANGLESFAN_VERTEXMODE       | 2    | All triangles share a single vertex. This mode is suitable for drawing circles or fan shapes.   |![TRIANGLESFAN_VERTEXMODE](figures/TrianglesFan-VertexMode.png) |