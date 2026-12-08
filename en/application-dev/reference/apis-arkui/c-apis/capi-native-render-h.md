# native_render.h

## Overview

Declares the APIs of **NativeRender**. For details, see Building a Rendering Node.

**Library**: libace_ndk.z.so

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Related module**: [ArkUI_RenderNodeUtils](capi-arkui-arkui-rendernodeutils.md)

## Summary

### Structs

| Name | typedef keyword | Description |
| -- | -- | -- |
| [ArkUI_RenderNode\*](capi-arkui-rendernodeutils-arkui-rendernode8h.md) | ArkUI_RenderNodeHandle | Defines a render node pointer, which is used to represent and pass render node objects in the APIs related to ArkUI_RenderNodeUtils. |
| [ArkUI_RenderContentModifier\*](capi-arkui-rendernodeutils-arkui-rendercontentmodifier8h.md) | ArkUI_RenderContentModifierHandle | Defines the pointer to a render content modifier, which is used to reference a content modifier. A content modifier can be attached to a render node to add render attributes or set the onDraw callback. |
| [ArkUI_FloatProperty\*](capi-arkui-rendernodeutils-arkui-floatproperty8h.md) | ArkUI_FloatPropertyHandle | Defines the pointer to an ArkUI native float rendering property, which is used to create, pass, and manage the floating-point property on the target content modifier. |
| [ArkUI_Vector2Property\*](capi-arkui-rendernodeutils-arkui-vector2property8h.md) | ArkUI_Vector2PropertyHandle | Defines a pointer to a two-dimensional vector property, used to create, attach, set, obtain, and release two-dimensional vector properties in the ArkUI native rendering property API. |
| [ArkUI_ColorProperty\*](capi-arkui-rendernodeutils-arkui-colorproperty8h.md) | ArkUI_ColorPropertyHandle | Defines a color property pointer, which is used to represent a color property in ArkUI. |
| [ArkUI_FloatAnimatableProperty\*](capi-arkui-rendernodeutils-arkui-floatanimatableproperty8h.md) | ArkUI_FloatAnimatablePropertyHandle | Defines an animatable float property pointer. |
| [ArkUI_Vector2AnimatableProperty\*](capi-arkui-rendernodeutils-arkui-vector2animatableproperty8h.md) | ArkUI_Vector2AnimatablePropertyHandle | Defines an animatable 2D vector property pointer. |
| [ArkUI_ColorAnimatableProperty\*](capi-arkui-rendernodeutils-arkui-coloranimatableproperty8h.md) | ArkUI_ColorAnimatablePropertyHandle | Defines an animatable color property pointer. |
| [ArkUI_RectShape](capi-arkui-rendernodeutils-arkui-rectshape.md) | ArkUI_RectShapeOption | Defines a rectangle shape option. It is used to describe the shape range of a rectangle or an ellipse in an ArkUI render node, and can be used as input for creating mask or clipping options. |
| [ArkUI_NodeBorderStyle](capi-arkui-rendernodeutils-arkui-nodeborderstyle.md) | ArkUI_NodeBorderStyleOption | Defines a border style configuration option, which is used to set the style type of a node border, including solid, dashed, dotted, and other styles. |
| [ArkUI_NodeBorderWidth](capi-arkui-rendernodeutils-arkui-nodeborderwidth.md) | ArkUI_NodeBorderWidthOption | Defines a border width configuration option, which is used to set the border width of each side of the render node. |
| [ArkUI_NodeBorderColor](capi-arkui-rendernodeutils-arkui-nodebordercolor.md) | ArkUI_NodeBorderColorOption | Defines a node border color configuration option, used to set the border color of a render node by edge direction. |
| [ArkUI_NodeBorderRadius](capi-arkui-rendernodeutils-arkui-nodeborderradius.md) | ArkUI_NodeBorderRadiusOption | Defines a node border radius option. |
| [ArkUI_CircleShape](capi-arkui-rendernodeutils-arkui-circleshape.md) | ArkUI_CircleShapeOption | Defines a circle shape option, which is used to create a circle shape in ArkUI_RenderNodeUtils and configure the center coordinates and radius, serving as a mask or clip shape for a RenderNode. |
| [ArkUI_RoundRectShape](capi-arkui-rendernodeutils-arkui-roundrectshape.md) | ArkUI_RoundRectShapeOption | Defines a rounded rectangle shape option, which can be used to create a mask or clipping for a render node. |
| [ArkUI_CommandPath](capi-arkui-rendernodeutils-arkui-commandpath.md) | ArkUI_CommandPathOption | Defines a custom path option, used to create path-based mask or clip effects for render nodes. |
| [ArkUI_RenderNodeMaskOption](capi-arkui-rendernodeutils-arkui-rendernodemaskoption.md) | ArkUI_RenderNodeMaskOption | Defines a render node mask option. It is used to describe the mask area of a render node through a rectangle, rounded rectangle, circle, ellipse, or custom path, and serves as the input parameter of [OH_ArkUI_RenderNodeUtils_SetMask](capi-native-render-h.md#oh_arkui_rendernodeutils_setmask) to apply a mask to the render node. |
| [ArkUI_RenderNodeClipOption](capi-arkui-rendernodeutils-arkui-rendernodeclipoption.md) | ArkUI_RenderNodeClipOption | Defines a clipping option for a render node. It is used to describe the clipping area of a render node through a rectangle, rounded rectangle, circle, ellipse, or custom path, and serves as the input parameter of [OH_ArkUI_RenderNodeUtils_SetClip](capi-native-render-h.md#oh_arkui_rendernodeutils_setclip) to apply clipping to the render node. |
| [ArkUI_RenderBlurStyleOption](capi-arkui-rendernodeutils-arkui-renderblurstyleoption.md) | ArkUI_RenderBlurStyleOption | Defines a blur style. |

### Enums

| Name | typedef keyword | Description |
| -- | -- | -- |
| [OH_ArkUI_RenderNodeAttachPolicy](#oh_arkui_rendernodeattachpolicy) | OH_ArkUI_RenderNodeAttachPolicy | Defines the attach policy for a child render node, which determines whether the child and it complete render node subtree inherit the parent render node's instance. |

### Functions

| Name | Description |
| -- | -- |
| [ArkUI_RenderBlurStyleOption\* OH_ArkUI_RenderNodeUtils_CreateBlurStyleOption()](#oh_arkui_rendernodeutils_createblurstyleoption) | Creates a blur style object.<br> After using the object, call [OH_ArkUI_RenderNodeUtils_DisposeBlurStyleOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposeblurstyleoption) to destroy it and release resources. |
| [void OH_ArkUI_RenderNodeUtils_DisposeBlurStyleOption(ArkUI_RenderBlurStyleOption\* option)](#oh_arkui_rendernodeutils_disposeblurstyleoption) | Dispose of a blur style object. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetBlurStyleOptionRadius(ArkUI_RenderBlurStyleOption\* option, float radius)](#oh_arkui_rendernodeutils_setblurstyleoptionradius) | Sets a blur radius for a target blur style.<br> The blur radius is used to control the blur density. A larger radius indicates a higher blur density. If the radius is set to 0, no blur processing is performed. For background blur, a radius of 80 px can achieve a good frosted glass effect. Avoid using a blur radius greater than 200 px, as this may cause performance degradation. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetBackgroundBlurOption(ArkUI_RenderNodeHandle node, ArkUI_RenderBlurStyleOption\* option)](#oh_arkui_rendernodeutils_setbackgroundbluroption) | Sets a background blur style for a render node. This API is applicable to scenarios where the background content of the node needs to be blurred. |
| [int32_t OH_ArkUI_RenderNodeUtils_ResetBackgroundBlurOption(ArkUI_RenderNodeHandle node)](#oh_arkui_rendernodeutils_resetbackgroundbluroption) | Resets a background blur style for a render node.<br> After the reset, there is no background blur style. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetForegroundBlurOption(ArkUI_RenderNodeHandle node, ArkUI_RenderBlurStyleOption\* option)](#oh_arkui_rendernodeutils_setforegroundbluroption) | Sets a foreground blur style for a render node. This API is applicable to scenarios where the foreground image layer of the node needs to be blurred. |
| [int32_t OH_ArkUI_RenderNodeUtils_ResetForegroundBlurOption(ArkUI_RenderNodeHandle node)](#oh_arkui_rendernodeutils_resetforegroundbluroption) | Resets a foreground blur style for a render node.<br> After the reset, there is no foreground blur style. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetContentBlurOption(ArkUI_RenderNodeHandle node, ArkUI_RenderBlurStyleOption\* option)](#oh_arkui_rendernodeutils_setcontentbluroption) | Sets a content blur style for a render node. This API is applicable to scenarios where the content drawn by the node needs to be blurred. |
| [int32_t OH_ArkUI_RenderNodeUtils_ResetContentBlurOption(ArkUI_RenderNodeHandle node)](#oh_arkui_rendernodeutils_resetcontentbluroption) | Resets a content blur style for a render node.<br> After the reset, there is no content blur style. |
| [int32_t OH_ArkUI_RenderNodeUtils_AddRenderNode(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle child)](#oh_arkui_rendernodeutils_addrendernode) | Adds a child render node to the parent custom node.<br> The parent node supports only the nodes of the **ARKUI_NODE_CUSTOM** type in [ArkUI_NodeType](capi-native-node-h.md#arkui_nodetype). By default, when the [OH_ARKUI_NODE_MOUNT_POLICY_SINGLE_IF_RENDER_NODE](capi-native-type-h.md#oh_arkui_nodemountpolicy) mount policy is used, a custom node can mount only one child render node and cannot mount child nodes of other types at the same time. Since API version 26.0.0, you can set the mount policy to **OH_ARKUI_NODE_MOUNT_POLICY_MIXED** using [OH_ArkUI_NativeModule_SetChildMountPolicy](capi-native-node-h.md#oh_arkui_nativemodule_setchildmountpolicy) to support mixed mounting of multiple child nodes. |
| [int32_t OH_ArkUI_RenderNodeUtils_RemoveRenderNode(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle child)](#oh_arkui_rendernodeutils_removerendernode) | Removes the specified child render node from the parent node.<br> The parent node supports only the nodes of the **ARKUI_NODE_CUSTOM** type in [ArkUI_NodeType](capi-native-node-h.md#arkui_nodetype). |
| [int32_t OH_ArkUI_RenderNodeUtils_ClearRenderNodeChildren(ArkUI_NodeHandle node)](#oh_arkui_rendernodeutils_clearrendernodechildren) | Clears child render nodes in the parent node.<br> The parent node supports only the nodes of the **ARKUI_NODE_CUSTOM** type in [ArkUI_NodeType](capi-native-node-h.md#arkui_nodetype). |
| [int32_t OH_ArkUI_RenderNodeUtils_Invalidate(ArkUI_NodeHandle node)](#oh_arkui_rendernodeutils_invalidate) | Marks the target node, triggering its lifecycle and child nodes to re-render. |
| [ArkUI_RenderNodeHandle OH_ArkUI_RenderNodeUtils_CreateNode()](#oh_arkui_rendernodeutils_createnode) | Creates a render node.<br> After using the render node, call [OH_ArkUI_RenderNodeUtils_DisposeNode](capi-native-render-h.md#oh_arkui_rendernodeutils_disposenode) to destroy it and release the resources. |
| [int32_t OH_ArkUI_RenderNodeUtils_DisposeNode(ArkUI_RenderNodeHandle node)](#oh_arkui_rendernodeutils_disposenode) | Destroys the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_AddChild(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child)](#oh_arkui_rendernodeutils_addchild) | Adds a child node to the target parent render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_InsertChildAfter(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child, ArkUI_RenderNodeHandle sibling)](#oh_arkui_rendernodeutils_insertchildafter) | Adds a child node after the target child node of the parent node. |
| [ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_AddChildWithPolicy(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child, OH_ArkUI_RenderNodeAttachPolicy policy)](#oh_arkui_rendernodeutils_addchildwithpolicy) | Adds a child render node to the target parent render node, when the policy requires, migrates the child and its render node subtree to the parent instance. |
| [ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_InsertChildAfterWithPolicy(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child, ArkUI_RenderNodeHandle sibling, OH_ArkUI_RenderNodeAttachPolicy policy)](#oh_arkui_rendernodeutils_insertchildafterwithpolicy) | Insert a child node after the target child node of the parent node, when the policy requires, migrates the child and its render node subtree to the parent instance. |
| [int32_t OH_ArkUI_RenderNodeUtils_RemoveChild(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child)](#oh_arkui_rendernodeutils_removechild) | Removes a child node from the specified render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_ClearChildren(ArkUI_RenderNodeHandle node)](#oh_arkui_rendernodeutils_clearchildren) | Clears all child nodes of the specified render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetChild(ArkUI_RenderNodeHandle node, int32_t index, ArkUI_RenderNodeHandle\* child)](#oh_arkui_rendernodeutils_getchild) | Obtains the child node at the specified index. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetFirstChild(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle\* child)](#oh_arkui_rendernodeutils_getfirstchild) | Obtains the first child node of the specified render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetNextSibling(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle\* sibling)](#oh_arkui_rendernodeutils_getnextsibling) | Obtains the next sibling node of the specified node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetPreviousSibling(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle\* sibling)](#oh_arkui_rendernodeutils_getprevioussibling) | Obtains the previous sibling node of the specified node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetChildren(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle\*\* children, int32_t\* count)](#oh_arkui_rendernodeutils_getchildren) | Obtains all child render nodes of the parent render node.<br> The caller is responsible for releasing the returned child node array. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetChildrenCount(ArkUI_RenderNodeHandle node, int32_t\* count)](#oh_arkui_rendernodeutils_getchildrencount) | Obtains the number of child render nodes of the specified render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetBackgroundColor(ArkUI_RenderNodeHandle node, uint32_t color)](#oh_arkui_rendernodeutils_setbackgroundcolor) | Sets the background color for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetBackgroundColor(ArkUI_RenderNodeHandle node, uint32_t\* color)](#oh_arkui_rendernodeutils_getbackgroundcolor) | Obtains the background color of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetClipToFrame(ArkUI_RenderNodeHandle node, int32_t clipToFrame)](#oh_arkui_rendernodeutils_setcliptoframe) | Sets whether to clip the render node based on the frame area.<br> The frame area is determined by the node size and position. Different from [OH_ArkUI_RenderNodeUtils_SetClipToBounds](capi-native-render-h.md#oh_arkui_rendernodeutils_setcliptobounds), which clips the render node based on the node bounds (rounded corner bounds are used when rounded corners are configured), this API always uses the frame rectangle. To clip the render node based on a custom shape, use [OH_ArkUI_RenderNodeUtils_SetClip](capi-native-render-h.md#oh_arkui_rendernodeutils_setclip). If this parameter is set to **1**, the content that exceeds the clipping area will be clipped. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetClipToFrame(ArkUI_RenderNodeHandle node, int32_t\* clipToFrame)](#oh_arkui_rendernodeutils_getcliptoframe) | Obtains whether the render node is clipped based on the frame area. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetClipToBounds(ArkUI_RenderNodeHandle node, int32_t clipToBounds)](#oh_arkui_rendernodeutils_setcliptobounds) | Sets whether to clip the render node based on its bounds.<br> When rounded corners are configured for a node, the rounded corner bounds are used. When this parameter is set to **1**, the content that exceeds the clipping area will be clipped. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetClipToBounds(ArkUI_RenderNodeHandle node, int32_t\* clipToBounds)](#oh_arkui_rendernodeutils_getcliptobounds) | Obtains whether the render node is clipped based on its bounds.<br> When rounded corners are configured for a node, the rounded corner bounds are used. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetOpacity(ArkUI_RenderNodeHandle node, float opacity)](#oh_arkui_rendernodeutils_setopacity) | Sets the opacity value for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetOpacity(ArkUI_RenderNodeHandle node, float\* opacity)](#oh_arkui_rendernodeutils_getopacity) | Obtains the opacity value of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetSize(ArkUI_RenderNodeHandle node, int32_t width, int32_t height)](#oh_arkui_rendernodeutils_setsize) | Sets the size for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetSize(ArkUI_RenderNodeHandle node, int32_t\* width, int32_t\* height)](#oh_arkui_rendernodeutils_getsize) | Obtains the size of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetPosition(ArkUI_RenderNodeHandle node, int32_t x, int32_t y)](#oh_arkui_rendernodeutils_setposition) | Sets the position coordinates for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetPosition(ArkUI_RenderNodeHandle node, int32_t\* x, int32_t\* y)](#oh_arkui_rendernodeutils_getposition) | Obtains the position coordinates of the render node. The coordinates are the position offset of the render node relative to its parent node after the parent node lays out the node. The unit is px. The **offset** attribute that takes effect after the layout and the **position** attribute that does not participate in the layout do not affect the coordinates. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetPivot(ArkUI_RenderNodeHandle node, float x, float y)](#oh_arkui_rendernodeutils_setpivot) | Sets the pivot point for the transformation of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetPivot(ArkUI_RenderNodeHandle node, float\* x, float\* y)](#oh_arkui_rendernodeutils_getpivot) | Obtains the pivot point coordinates of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetScale(ArkUI_RenderNodeHandle node, float x, float y)](#oh_arkui_rendernodeutils_setscale) | Sets the scale factors for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetScale(ArkUI_RenderNodeHandle node, float\* x, float\* y)](#oh_arkui_rendernodeutils_getscale) | Obtains the scale factors of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetTranslation(ArkUI_RenderNodeHandle node, float x, float y)](#oh_arkui_rendernodeutils_settranslation) | Sets the translation offset for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetTranslation(ArkUI_RenderNodeHandle node, float\* x, float\* y)](#oh_arkui_rendernodeutils_gettranslation) | Obtains the translation offset of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetRotation(ArkUI_RenderNodeHandle node, float x, float y, float z)](#oh_arkui_rendernodeutils_setrotation) | Sets the rotation angles for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetRotation(ArkUI_RenderNodeHandle node, float\* x, float\* y, float\* z)](#oh_arkui_rendernodeutils_getrotation) | Obtains the rotation angles of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetTransform(ArkUI_RenderNodeHandle node, float\* matrix)](#oh_arkui_rendernodeutils_settransform) | Sets the transformation matrix for the render node.<br> This API is used to control the scaling, rotation, translation, skewing, and perspective projection effects of a render node using a 4 x 4 matrix. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetShadowColor(ArkUI_RenderNodeHandle node, uint32_t color)](#oh_arkui_rendernodeutils_setshadowcolor) | Sets the shadow color for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetShadowColor(ArkUI_RenderNodeHandle node, uint32_t\* color)](#oh_arkui_rendernodeutils_getshadowcolor) | Obtains the shadow color of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetShadowOffset(ArkUI_RenderNodeHandle node, int32_t x, int32_t y)](#oh_arkui_rendernodeutils_setshadowoffset) | Sets the shadow offset for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetShadowOffset(ArkUI_RenderNodeHandle node, int32_t\* x, int32_t\* y)](#oh_arkui_rendernodeutils_getshadowoffset) | Obtains the shadow offset of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetShadowAlpha(ArkUI_RenderNodeHandle node, float alpha)](#oh_arkui_rendernodeutils_setshadowalpha) | Sets the shadow alpha (transparency) for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetShadowAlpha(ArkUI_RenderNodeHandle node, float\* alpha)](#oh_arkui_rendernodeutils_getshadowalpha) | Obtains the shadow alpha (transparency) of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetShadowElevation(ArkUI_RenderNodeHandle node, float elevation)](#oh_arkui_rendernodeutils_setshadowelevation) | Sets the shadow elevation for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetShadowElevation(ArkUI_RenderNodeHandle node, float\* elevation)](#oh_arkui_rendernodeutils_getshadowelevation) | Obtains the shadow elevation of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetShadowRadius(ArkUI_RenderNodeHandle node, float radius)](#oh_arkui_rendernodeutils_setshadowradius) | Sets the shadow radius for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetShadowRadius(ArkUI_RenderNodeHandle node, float\* radius)](#oh_arkui_rendernodeutils_getshadowradius) | Obtains the shadow radius of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetBorderStyle(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderStyleOption\* borderStyle)](#oh_arkui_rendernodeutils_setborderstyle) | Sets the border style for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetBorderStyle(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderStyleOption\*\* borderStyle)](#oh_arkui_rendernodeutils_getborderstyle) | Obtains the border style of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetBorderWidth(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderWidthOption\* borderWidth)](#oh_arkui_rendernodeutils_setborderwidth) | Sets the border width for the render node.<br> The border width must be less than the node size. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetBorderWidth(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderWidthOption\*\* borderWidth)](#oh_arkui_rendernodeutils_getborderwidth) | Obtains the border width of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetBorderColor(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderColorOption\* borderColor)](#oh_arkui_rendernodeutils_setbordercolor) | Sets the border color for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetBorderColor(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderColorOption\*\* borderColor)](#oh_arkui_rendernodeutils_getbordercolor) | Obtains the border color of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetBorderRadius(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderRadiusOption\* borderRadius)](#oh_arkui_rendernodeutils_setborderradius) | Sets the border corner radius for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetBorderRadius(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderRadiusOption\*\* borderRadius)](#oh_arkui_rendernodeutils_getborderradius) | Obtains the border corner radius of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetMask(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeMaskOption\* mask)](#oh_arkui_rendernodeutils_setmask) | Applies a mask to the render node using the mask configuration.<br> The mask layer range is determined by the node boundary. The part of the mask shape that exceeds the node boundary is not displayed. Calling [OH_ArkUI_RenderNodeUtils_SetDrawRegion](capi-native-render-h.md#oh_arkui_rendernodeutils_setdrawregion) will not expand the mask layer range.<br> The mask is created as follows: 1. Add brightness and a linear color filter to the mask layer. 2. Draw the mask graphic under this filter. 3. Use the original node image as the source color and the mask graphic as the target color, and blend them into a mask image using the [BlendMode.SRC_IN](../apis-arkgraphics2d/arkts-apis-graphics-drawing-e.md#blendmode) API. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetClip(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeClipOption\* clip)](#oh_arkui_rendernodeutils_setclip) | Applies clipping to the render node using the clipping configuration.<br> The clipping shape can exceed the node boundary. To display the drawing content outside the node boundary, call [OH_ArkUI_RenderNodeUtils_SetDrawRegion](capi-native-render-h.md#oh_arkui_rendernodeutils_setdrawregion) to set the drawing area that covers the content. The final display is still affected by other clipping conditions. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetMarkNodeGroup(ArkUI_RenderNodeHandle node, bool markNodeGroup)](#oh_arkui_rendernodeutils_setmarknodegroup) | Sets whether to form a render group with the target node and its subtree.<br> If the **markNodeGroup** parameter is set to **true**, the system generates an offscreen cache that contains the node and its subtree to reuse the drawing result. This is applicable to scenarios where the subtree content is fixed and only the overall application animation is required. When this API is used together with screenshot, blur, brightness adjustment, or blending operations, display exceptions or performance deterioration may occur. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetBounds(ArkUI_RenderNodeHandle node, int32_t x, int32_t y, int32_t width, int32_t height)](#oh_arkui_rendernodeutils_setbounds) | Sets the bounds for the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetBounds(ArkUI_RenderNodeHandle node, int32_t\* x, int32_t\* y, int32_t\* width, int32_t\* height)](#oh_arkui_rendernodeutils_getbounds) | Obtains the bounds of the render node. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetDrawRegion(ArkUI_RenderNodeHandle node, float x, float y, float w, float h)](#oh_arkui_rendernodeutils_setdrawregion) | Sets the drawing region for the render node.<br> The drawing area is defined by the x, y, w, and h coordinates in the local coordinate system of the node. This area is combined with the node's own range and is used to calculate the node's drawing range and dirty regions. If the drawing content exceeds the node's boundary, the area should cover the entire overflow. This API does not change the node's boundary or expand the mask layer's range. |
| [int32_t OH_ArkUI_RenderNodeUtils_AttachContentModifier(ArkUI_RenderNodeHandle node, ArkUI_RenderContentModifierHandle modifier)](#oh_arkui_rendernodeutils_attachcontentmodifier) | Attaches a content modifier to the render node.<br> This API is used to extend the custom drawing content of a node through the **onDraw** callback. |
| [ArkUI_RenderContentModifierHandle OH_ArkUI_RenderNodeUtils_CreateContentModifier()](#oh_arkui_rendernodeutils_createcontentmodifier) | Creates a content modifier.<br> This API is used to save the drawing attributes, set the **onDraw** callback, and attach the content modifier to the render node. After using the content modifier, call [OH_ArkUI_RenderNodeUtils_DisposeContentModifier](capi-native-render-h.md#oh_arkui_rendernodeutils_disposecontentmodifier) to release it. |
| [void OH_ArkUI_RenderNodeUtils_DisposeContentModifier(ArkUI_RenderContentModifierHandle modifier)](#oh_arkui_rendernodeutils_disposecontentmodifier) | Disposes of the content modifier. |
| [int32_t OH_ArkUI_RenderNodeUtils_AttachFloatProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_FloatPropertyHandle property)](#oh_arkui_rendernodeutils_attachfloatproperty) | Attaches a float property to the target content modifier.<br> This API is used to pass or update floating-point drawing parameters in the drawing callback. |
| [int32_t OH_ArkUI_RenderNodeUtils_AttachVector2Property(ArkUI_RenderContentModifierHandle modifier, ArkUI_Vector2PropertyHandle property)](#oh_arkui_rendernodeutils_attachvector2property) | Attaches a 2D vector property to the target content modifier.<br> This API is used to pass or update drawing parameters such as 2D coordinates and offsets in the drawing callback. |
| [int32_t OH_ArkUI_RenderNodeUtils_AttachColorProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_ColorPropertyHandle property)](#oh_arkui_rendernodeutils_attachcolorproperty) | Attaches a color property to the target content modifier.<br> This API is used to pass or update color drawing parameters in the drawing callback. |
| [int32_t OH_ArkUI_RenderNodeUtils_AttachFloatAnimatableProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_FloatAnimatablePropertyHandle property)](#oh_arkui_rendernodeutils_attachfloatanimatableproperty) | Attaches an animatable float property to the target content modifier.<br> This API is used to set floating-point drawing parameters that change with the animation in the drawing callback. |
| [int32_t OH_ArkUI_RenderNodeUtils_AttachVector2AnimatableProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_Vector2AnimatablePropertyHandle property)](#oh_arkui_rendernodeutils_attachvector2animatableproperty) | Attaches an animatable 2D vector property to the target content modifier.<br> This API is used to set drawing parameters such as 2D coordinates and offsets that change with the animation in the drawing callback. |
| [int32_t OH_ArkUI_RenderNodeUtils_AttachColorAnimatableProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_ColorAnimatablePropertyHandle property)](#oh_arkui_rendernodeutils_attachcoloranimatableproperty) | Attaches an animatable color property to the target content modifier.<br> This API is used to set color drawing parameters that change with the animation in the drawing callback. |
| [ArkUI_FloatPropertyHandle OH_ArkUI_RenderNodeUtils_CreateFloatProperty(float value)](#oh_arkui_rendernodeutils_createfloatproperty) | Creates a float property.<br> After using the property, call [OH_ArkUI_RenderNodeUtils_DisposeFloatProperty](capi-native-render-h.md#oh_arkui_rendernodeutils_disposefloatproperty) to release it. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetFloatPropertyValue(ArkUI_FloatPropertyHandle property, float value)](#oh_arkui_rendernodeutils_setfloatpropertyvalue) | Sets the value of the float property. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetFloatPropertyValue(ArkUI_FloatPropertyHandle property, float\* value)](#oh_arkui_rendernodeutils_getfloatpropertyvalue) | Obtains the value of the float property. |
| [void OH_ArkUI_RenderNodeUtils_DisposeFloatProperty(ArkUI_FloatPropertyHandle property)](#oh_arkui_rendernodeutils_disposefloatproperty) | Disposes of the float property. |
| [ArkUI_Vector2PropertyHandle OH_ArkUI_RenderNodeUtils_CreateVector2Property(float x, float y)](#oh_arkui_rendernodeutils_createvector2property) | Creates a 2D vector property.<br> After using the property, call [OH_ArkUI_RenderNodeUtils_DisposeVector2Property](capi-native-render-h.md#oh_arkui_rendernodeutils_disposevector2property) to release it. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetVector2PropertyValue(ArkUI_Vector2PropertyHandle property, float x, float y)](#oh_arkui_rendernodeutils_setvector2propertyvalue) | Sets the value of the 2D vector property. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetVector2PropertyValue(ArkUI_Vector2PropertyHandle property, float\* x, float\* y)](#oh_arkui_rendernodeutils_getvector2propertyvalue) | Obtains the value of the 2D vector property. |
| [void OH_ArkUI_RenderNodeUtils_DisposeVector2Property(ArkUI_Vector2PropertyHandle property)](#oh_arkui_rendernodeutils_disposevector2property) | Disposes of the 2D vector property. |
| [ArkUI_ColorPropertyHandle OH_ArkUI_RenderNodeUtils_CreateColorProperty(uint32_t value)](#oh_arkui_rendernodeutils_createcolorproperty) | Creates a color property.<br> After using the property, call [OH_ArkUI_RenderNodeUtils_DisposeColorProperty](capi-native-render-h.md#oh_arkui_rendernodeutils_disposecolorproperty) to release it. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetColorPropertyValue(ArkUI_ColorPropertyHandle property, uint32_t value)](#oh_arkui_rendernodeutils_setcolorpropertyvalue) | Sets the value of the color property. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetColorPropertyValue(ArkUI_ColorPropertyHandle property, uint32_t\* value)](#oh_arkui_rendernodeutils_getcolorpropertyvalue) | Obtains the value of the color property. |
| [void OH_ArkUI_RenderNodeUtils_DisposeColorProperty(ArkUI_ColorPropertyHandle property)](#oh_arkui_rendernodeutils_disposecolorproperty) | Disposes of the color property. |
| [ArkUI_FloatAnimatablePropertyHandle OH_ArkUI_RenderNodeUtils_CreateFloatAnimatableProperty(float value)](#oh_arkui_rendernodeutils_createfloatanimatableproperty) | Creates an animatable float property.<br> This API is used to save the float drawing parameters that can change with the animation. After using the property, call [OH_ArkUI_RenderNodeUtils_DisposeFloatAnimatableProperty](capi-native-render-h.md#oh_arkui_rendernodeutils_disposefloatanimatableproperty) to release it. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetFloatAnimatablePropertyValue(ArkUI_FloatAnimatablePropertyHandle property, float value)](#oh_arkui_rendernodeutils_setfloatanimatablepropertyvalue) | Sets the value of the animatable float property. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetFloatAnimatablePropertyValue(ArkUI_FloatAnimatablePropertyHandle property, float\* value)](#oh_arkui_rendernodeutils_getfloatanimatablepropertyvalue) | Obtains the value of the animatable float property. |
| [void OH_ArkUI_RenderNodeUtils_DisposeFloatAnimatableProperty(ArkUI_FloatAnimatablePropertyHandle property)](#oh_arkui_rendernodeutils_disposefloatanimatableproperty) | Disposes of the animatable float property. |
| [ArkUI_Vector2AnimatablePropertyHandle OH_ArkUI_RenderNodeUtils_CreateVector2AnimatableProperty(float x, float y)](#oh_arkui_rendernodeutils_createvector2animatableproperty) | Creates an animatable 2D vector property.<br> This API is used to save the drawing parameters such as 2D coordinates and offsets that can change with animation. After using the property, call [OH_ArkUI_RenderNodeUtils_DisposeVector2AnimatableProperty](capi-native-render-h.md#oh_arkui_rendernodeutils_disposevector2animatableproperty) to release it. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetVector2AnimatablePropertyValue(ArkUI_Vector2AnimatablePropertyHandle property, float x, float y)](#oh_arkui_rendernodeutils_setvector2animatablepropertyvalue) | Sets the value of the animatable 2D vector property. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetVector2AnimatablePropertyValue(ArkUI_Vector2AnimatablePropertyHandle property, float\* x, float\* y)](#oh_arkui_rendernodeutils_getvector2animatablepropertyvalue) | Obtains the value of the animatable 2D vector property. |
| [void OH_ArkUI_RenderNodeUtils_DisposeVector2AnimatableProperty(ArkUI_Vector2AnimatablePropertyHandle property)](#oh_arkui_rendernodeutils_disposevector2animatableproperty) | Disposes of the animatable 2D vector property. |
| [ArkUI_ColorAnimatablePropertyHandle OH_ArkUI_RenderNodeUtils_CreateColorAnimatableProperty(uint32_t value)](#oh_arkui_rendernodeutils_createcoloranimatableproperty) | Creates an animatable color property.<br> This API is used to save the color drawing parameters that can change with the animation. After using the property, call [OH_ArkUI_RenderNodeUtils_DisposeColorAnimatableProperty](capi-native-render-h.md#oh_arkui_rendernodeutils_disposecoloranimatableproperty) to release it. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetColorAnimatablePropertyValue(ArkUI_ColorAnimatablePropertyHandle property, uint32_t value)](#oh_arkui_rendernodeutils_setcoloranimatablepropertyvalue) | Sets the value of the animatable color property. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetColorAnimatablePropertyValue(ArkUI_ColorAnimatablePropertyHandle property, uint32_t\* value)](#oh_arkui_rendernodeutils_getcoloranimatablepropertyvalue) | Obtains the value of the animatable color property. |
| [void OH_ArkUI_RenderNodeUtils_DisposeColorAnimatableProperty(ArkUI_ColorAnimatablePropertyHandle property)](#oh_arkui_rendernodeutils_disposecoloranimatableproperty) | Disposes of the animatable color property. |
| [int32_t OH_ArkUI_RenderNodeUtils_SetContentModifierOnDraw(ArkUI_RenderContentModifierHandle modifier, void\* userData, void (\*callback)(ArkUI_DrawContext\* context, void\* userData))](#oh_arkui_rendernodeutils_setcontentmodifierondraw) | Sets the **onDraw** callback of the content modifier.<br> This callback is used to execute the custom drawing logic during the drawing phase of the content modifier. |
| [ArkUI_RectShapeOption\* OH_ArkUI_RenderNodeUtils_CreateRectShapeOption()](#oh_arkui_rendernodeutils_createrectshapeoption) | Creates a rectangle shape option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRectShapeOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerectshapeoption) to release it. |
| [void OH_ArkUI_RenderNodeUtils_DisposeRectShapeOption(ArkUI_RectShapeOption\* option)](#oh_arkui_rendernodeutils_disposerectshapeoption) | Disposes of the rectangle shape option. |
| [void OH_ArkUI_RenderNodeUtils_SetRectShapeOptionEdgeValue(ArkUI_RectShapeOption\* option, float edgeValue, ArkUI_EdgeDirection direction)](#oh_arkui_rendernodeutils_setrectshapeoptionedgevalue) | Sets the edge value for the rectangle shape option.<br> The left or top edge can be a negative value, indicating that the corresponding edge is on the left or above the node origin. When the shape is used for masking, the part that exceeds the node boundary is not displayed. When the shape is used for clipping and the content outside the node boundary needs to be displayed, you need to use [OH_ArkUI_RenderNodeUtils_SetDrawRegion](capi-native-render-h.md#oh_arkui_rendernodeutils_setdrawregion) to set the drawing area that covers the content. |
| [ArkUI_NodeBorderStyleOption\* OH_ArkUI_RenderNodeUtils_CreateNodeBorderStyleOption()](#oh_arkui_rendernodeutils_createnodeborderstyleoption) | Creates a node border style option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeNodeBorderStyleOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposenodeborderstyleoption) to release it. |
| [void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderStyleOption(ArkUI_NodeBorderStyleOption\* option)](#oh_arkui_rendernodeutils_disposenodeborderstyleoption) | Disposes of the node border style option. |
| [void OH_ArkUI_RenderNodeUtils_SetNodeBorderStyleOptionEdgeStyle(ArkUI_NodeBorderStyleOption\* option, ArkUI_BorderStyle edgeStyle, ArkUI_EdgeDirection direction)](#oh_arkui_rendernodeutils_setnodeborderstyleoptionedgestyle) | Sets the edge style of the node border. |
| [ArkUI_NodeBorderWidthOption\* OH_ArkUI_RenderNodeUtils_CreateNodeBorderWidthOption()](#oh_arkui_rendernodeutils_createnodeborderwidthoption) | Creates a node border width option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeNodeBorderWidthOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposenodeborderwidthoption) to release it. |
| [void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderWidthOption(ArkUI_NodeBorderWidthOption\* option)](#oh_arkui_rendernodeutils_disposenodeborderwidthoption) | Disposes of the node border width option. |
| [void OH_ArkUI_RenderNodeUtils_SetNodeBorderWidthOptionEdgeWidth(ArkUI_NodeBorderWidthOption\* option, float edgeWidth, ArkUI_EdgeDirection direction)](#oh_arkui_rendernodeutils_setnodeborderwidthoptionedgewidth) | Sets the edge width of the node border. |
| [ArkUI_NodeBorderColorOption\* OH_ArkUI_RenderNodeUtils_CreateNodeBorderColorOption()](#oh_arkui_rendernodeutils_createnodebordercoloroption) | Creates a node border color option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeNodeBorderColorOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposenodebordercoloroption) to release it. |
| [void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderColorOption(ArkUI_NodeBorderColorOption\* option)](#oh_arkui_rendernodeutils_disposenodebordercoloroption) | Disposes of the node border color option. |
| [void OH_ArkUI_RenderNodeUtils_SetNodeBorderColorOptionEdgeColor(ArkUI_NodeBorderColorOption\* option, uint32_t edgeColor, ArkUI_EdgeDirection direction)](#oh_arkui_rendernodeutils_setnodebordercoloroptionedgecolor) | Sets the edge color of the node border. |
| [ArkUI_NodeBorderRadiusOption\* OH_ArkUI_RenderNodeUtils_CreateNodeBorderRadiusOption()](#oh_arkui_rendernodeutils_createnodeborderradiusoption) | Creates a node border radius option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeNodeBorderRadiusOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposenodeborderradiusoption) to release it. |
| [void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderRadiusOption(ArkUI_NodeBorderRadiusOption\* option)](#oh_arkui_rendernodeutils_disposenodeborderradiusoption) | Disposes of the node border radius option. |
| [void OH_ArkUI_RenderNodeUtils_SetNodeBorderRadiusOptionCornerRadius(ArkUI_NodeBorderRadiusOption\* option, uint32_t cornerRadius, ArkUI_CornerDirection direction)](#oh_arkui_rendernodeutils_setnodeborderradiusoptioncornerradius) | Sets the border radius of a specified corner of a node. |
| [ArkUI_CircleShapeOption\* OH_ArkUI_RenderNodeUtils_CreateCircleShapeOption()](#oh_arkui_rendernodeutils_createcircleshapeoption) | Creates a circle shape option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeCircleShapeOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposecircleshapeoption) to release it. |
| [void OH_ArkUI_RenderNodeUtils_DisposeCircleShapeOption(ArkUI_CircleShapeOption\* option)](#oh_arkui_rendernodeutils_disposecircleshapeoption) | Disposes of the circle shape option. |
| [void OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionCenterX(ArkUI_CircleShapeOption\* option, float centerX)](#oh_arkui_rendernodeutils_setcircleshapeoptioncenterx) | Sets the X-coordinate of the center for the circle shape option. |
| [void OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionCenterY(ArkUI_CircleShapeOption\* option, float centerY)](#oh_arkui_rendernodeutils_setcircleshapeoptioncentery) | Sets the Y-coordinate of the center for the circle shape option. |
| [void OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionRadius(ArkUI_CircleShapeOption\* option, float radius)](#oh_arkui_rendernodeutils_setcircleshapeoptionradius) | Sets the radius value for the circle shape option. |
| [ArkUI_RoundRectShapeOption\* OH_ArkUI_RenderNodeUtils_CreateRoundRectShapeOption()](#oh_arkui_rendernodeutils_createroundrectshapeoption) | Creates a rounded rectangle shape option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRoundRectShapeOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposeroundrectshapeoption) to release it. |
| [void OH_ArkUI_RenderNodeUtils_DisposeRoundRectShapeOption(ArkUI_RoundRectShapeOption\* option)](#oh_arkui_rendernodeutils_disposeroundrectshapeoption) | Disposes of the rounded rectangle shape option. |
| [void OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionEdgeValue(ArkUI_RoundRectShapeOption\* option, float edgeValue, ArkUI_EdgeDirection direction)](#oh_arkui_rendernodeutils_setroundrectshapeoptionedgevalue) | Sets the edge value for the rounded rectangle shape option.<br> The left or top edge can be a negative value, indicating that the corresponding edge is on the left or above the node origin. When the shape is used for masking, the part that exceeds the node boundary is not displayed. When the shape is used for clipping and the content outside the node boundary needs to be displayed, you need to use [OH_ArkUI_RenderNodeUtils_SetDrawRegion](capi-native-render-h.md#oh_arkui_rendernodeutils_setdrawregion) to set the drawing area that covers the content. |
| [void OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionCornerXY(ArkUI_RoundRectShapeOption\* option, float x, float y, ArkUI_CornerDirection direction)](#oh_arkui_rendernodeutils_setroundrectshapeoptioncornerxy) | Sets the corner radius for the X and Y axes of a specified corner. |
| [ArkUI_CommandPathOption\* OH_ArkUI_RenderNodeUtils_CreateCommandPathOption()](#oh_arkui_rendernodeutils_createcommandpathoption) | Creates a custom drawing path option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeCommandPathOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposecommandpathoption) to release it. |
| [void OH_ArkUI_RenderNodeUtils_DisposeCommandPathOption(ArkUI_CommandPathOption\* option)](#oh_arkui_rendernodeutils_disposecommandpathoption) | Disposes of the custom drawing path option. |
| [void OH_ArkUI_RenderNodeUtils_SetCommandPathOptionCommands(ArkUI_CommandPathOption\* option, char\* commands)](#oh_arkui_rendernodeutils_setcommandpathoptioncommands) | Sets the command values for the custom drawing path option. |
| [ArkUI_RenderNodeMaskOption\* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromRectShape(ArkUI_RectShapeOption\* shape)](#oh_arkui_rendernodeutils_createrendernodemaskoptionfromrectshape) | Creates a mask from a rectangle shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodemaskoption) to release it. |
| [ArkUI_RenderNodeMaskOption\* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromRoundRectShape(ArkUI_RoundRectShapeOption\* shape)](#oh_arkui_rendernodeutils_createrendernodemaskoptionfromroundrectshape) | Creates a mask from a rounded rectangle shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodemaskoption) to release it. |
| [ArkUI_RenderNodeMaskOption\* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromCircleShape(ArkUI_CircleShapeOption\* shape)](#oh_arkui_rendernodeutils_createrendernodemaskoptionfromcircleshape) | Creates a mask from a circle shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodemaskoption) to release it. |
| [ArkUI_RenderNodeMaskOption\* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromOvalShape(ArkUI_RectShapeOption\* shape)](#oh_arkui_rendernodeutils_createrendernodemaskoptionfromovalshape) | Creates a mask from an oval shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodemaskoption) to release it. |
| [ArkUI_RenderNodeMaskOption\* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromCommandPath(ArkUI_CommandPathOption\* path)](#oh_arkui_rendernodeutils_createrendernodemaskoptionfromcommandpath) | Creates a mask from a custom drawing path.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodemaskoption) to release it. |
| [void OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption(ArkUI_RenderNodeMaskOption\* option)](#oh_arkui_rendernodeutils_disposerendernodemaskoption) | Disposes of the render node mask option. |
| [void OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionFillColor(ArkUI_RenderNodeMaskOption\* mask, uint32_t fillColor)](#oh_arkui_rendernodeutils_setrendernodemaskoptionfillcolor) | Sets the fill color for the render node mask option. |
| [void OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionStrokeColor(ArkUI_RenderNodeMaskOption\* mask, uint32_t strokeColor)](#oh_arkui_rendernodeutils_setrendernodemaskoptionstrokecolor) | Sets the stroke color for the render node mask option. |
| [void OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionStrokeWidth(ArkUI_RenderNodeMaskOption\* mask, float strokeWidth)](#oh_arkui_rendernodeutils_setrendernodemaskoptionstrokewidth) | Sets the stroke width for the render node mask option.<br> Drawing with the corresponding width is performed centered on the border path. |
| [ArkUI_RenderNodeClipOption\* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromRectShape(ArkUI_RectShapeOption\* shape)](#oh_arkui_rendernodeutils_createrendernodeclipoptionfromrectshape) | Creates a render node clip option from a rectangle shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodeclipoption) to release it. |
| [ArkUI_RenderNodeClipOption\* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromRoundRectShape(ArkUI_RoundRectShapeOption\* shape)](#oh_arkui_rendernodeutils_createrendernodeclipoptionfromroundrectshape) | Creates a render node clip option from a rounded rectangle shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodeclipoption) to release it. |
| [ArkUI_RenderNodeClipOption\* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromCircleShape(ArkUI_CircleShapeOption\* shape)](#oh_arkui_rendernodeutils_createrendernodeclipoptionfromcircleshape) | Creates a render node clip option from a circle shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodeclipoption) to release it. |
| [ArkUI_RenderNodeClipOption\* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromOvalShape(ArkUI_RectShapeOption\* shape)](#oh_arkui_rendernodeutils_createrendernodeclipoptionfromovalshape) | Creates a render node clip option from an oval shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodeclipoption) to release it. |
| [ArkUI_RenderNodeClipOption\* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromCommandPath(ArkUI_CommandPathOption\* path)](#oh_arkui_rendernodeutils_createrendernodeclipoptionfromcommandpath) | Creates a render node clip option from a custom drawing path.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodeclipoption) to release it. |
| [void OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption(ArkUI_RenderNodeClipOption\* option)](#oh_arkui_rendernodeutils_disposerendernodeclipoption) | Disposes of the render node clip option. |
| [int32_t OH_ArkUI_RenderNodeUtils_GetRenderNode(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle\* renderNode)](#oh_arkui_rendernodeutils_getrendernode) | Obtains the RenderNode of the target node that has been accepted as a child node. If a RenderNode is obtained through this API, when the [disposeNode](capi-arkui-nativemodule-arkui-nativenodeapi-1.md#disposenode) API of [ArkUI_NativeNodeAPI_1](capi-arkui-nativemodule-arkui-nativenodeapi-1.md) is invoked to destroy the FrameNode, the [OH_ArkUI_RenderNodeUtils_DisposeNode](capi-native-render-h.md#oh_arkui_rendernodeutils_disposenode) API needs to be invoked additionally to release the RenderNode. |
| [void OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionValue(ArkUI_RoundRectShapeOption\* option, float x, float y, float width, float height)](#oh_arkui_rendernodeutils_setroundrectshapeoptionvalue) | Sets the border range for a rounded rectangle shape option. |
| [void OH_ArkUI_RenderNodeUtils_SetRectShapeOptionValue(ArkUI_RectShapeOption\* option, float x, float y, float width, float height)](#oh_arkui_rendernodeutils_setrectshapeoptionvalue) | Sets the border range for a rectangle shape option. |
| [ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_InsertRenderNodeAt(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle child, int32_t position)](#oh_arkui_rendernodeutils_insertrendernodeat) | Inserts a child render node at a specified position under a parent custom node.<br> By default, the [OH_ARKUI_NODE_MOUNT_POLICY_SINGLE_IF_RENDER_NODE](capi-native-type-h.md#oh_arkui_nodemountpolicy) mount policy is used. The child render node to be inserted must be the only child node of the parent element. You can use [OH_ArkUI_NativeModule_SetChildMountPolicy](capi-native-node-h.md#oh_arkui_nativemodule_setchildmountpolicy) to set the mount policy to **OH_ARKUI_NODE_MOUNT_POLICY_MIXED** to mount multiple child nodes. |
| [ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_GetRenderNodeChildrenCount(ArkUI_NodeHandle node, int32_t\* count)](#oh_arkui_rendernodeutils_getrendernodechildrencount) | Obtains the number of all child nodes of a parent custom node in the mixed mount order.<br> The count includes both common nodes and render nodes. The parent node must be of the **ARKUI_NODE_CUSTOM** type and the **OH_ARKUI_NODE_MOUNT_POLICY_MIXED** policy must have been set using [OH_ArkUI_NativeModule_SetChildMountPolicy](capi-native-node-h.md#oh_arkui_nativemodule_setchildmountpolicy). Otherwise, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned. |
| [ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_GetRenderNodeAt(ArkUI_NodeHandle node, int32_t position, ArkUI_RenderNodeHandle\* child)](#oh_arkui_rendernodeutils_getrendernodeat) | Obtains the render node handle corresponding to the child node at a specified position of a parent custom node in the mixed mount order.<br> The parent node must be of the **ARKUI_NODE_CUSTOM** type and the **OH_ARKUI_NODE_MOUNT_POLICY_MIXED** policy must have been set using [OH_ArkUI_NativeModule_SetChildMountPolicy](capi-native-node-h.md#oh_arkui_nativemodule_setchildmountpolicy). Otherwise, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned. |

## Enum type description

### OH_ArkUI_RenderNodeAttachPolicy

```c
enum OH_ArkUI_RenderNodeAttachPolicy
```

**Description**

Defines the attach policy for a child render node, which determines whether the child and it complete render node subtree inherit the parent render node's instance.

<!--Device-enum OH_ArkUI_RenderNodeAttachPolicy--><!--Device-enum OH_ArkUI_RenderNodeAttachPolicy-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

| Enum item | Description |
| -- | -- |
| OH_ARKUI_RENDER_NODE_UTILS_ATTACH_POLICY_NOT_INHERIT_PARENT_INSTANCE = 0 | The child and its render node subtree not inherit the parent render node's instance.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_RENDER_NODE_UTILS_ATTACH_POLICY_NOT_INHERIT_PARENT_INSTANCE = 0--><!--Device-OH_ARKUI_RENDER_NODE_UTILS_ATTACH_POLICY_NOT_INHERIT_PARENT_INSTANCE = 0-End--> |
| OH_ARKUI_RENDER_NODE_UTILS_ATTACH_POLICY_INHERIT_PARENT_INSTANCE = 1 | The child and its render node subtree inherit the parent render node's instance.<br>**Since**: 26.1.0<br><!--Device-OH_ARKUI_RENDER_NODE_UTILS_ATTACH_POLICY_INHERIT_PARENT_INSTANCE = 1--><!--Device-OH_ARKUI_RENDER_NODE_UTILS_ATTACH_POLICY_INHERIT_PARENT_INSTANCE = 1-End--> |


## Function description

### OH_ArkUI_RenderNodeUtils_CreateBlurStyleOption()

```c
ArkUI_RenderBlurStyleOption* OH_ArkUI_RenderNodeUtils_CreateBlurStyleOption()
```

**Description**

Creates a blur style object.<br> After using the object, call [OH_ArkUI_RenderNodeUtils_DisposeBlurStyleOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposeblurstyleoption) to destroy it and release resources.

<!--Device-ArkUI_RenderBlurStyleOption* OH_ArkUI_RenderNodeUtils_CreateBlurStyleOption()--><!--Device-ArkUI_RenderBlurStyleOption* OH_ArkUI_RenderNodeUtils_CreateBlurStyleOption()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RenderBlurStyleOption\*](capi-arkui-rendernodeutils-arkui-renderblurstyleoption.md) | Pointer to a blur style object. The default blur radius is 0.0. |

### OH_ArkUI_RenderNodeUtils_DisposeBlurStyleOption()

```c
void OH_ArkUI_RenderNodeUtils_DisposeBlurStyleOption(ArkUI_RenderBlurStyleOption* option)
```

**Description**

Dispose of a blur style object.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeBlurStyleOption(ArkUI_RenderBlurStyleOption* option)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeBlurStyleOption(ArkUI_RenderBlurStyleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderBlurStyleOption](capi-arkui-rendernodeutils-arkui-renderblurstyleoption.md)\* option | [ArkUI_RenderBlurStyleOption](capi-arkui-rendernodeutils-arkui-renderblurstyleoption.md) pointer to the blur style object to be disposed of. |

### OH_ArkUI_RenderNodeUtils_SetBlurStyleOptionRadius()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetBlurStyleOptionRadius(ArkUI_RenderBlurStyleOption* option, float radius)
```

**Description**

Sets a blur radius for a target blur style.<br> The blur radius is used to control the blur density. A larger radius indicates a higher blur density. If the radius is set to 0, no blur processing is performed. For background blur, a radius of 80 px can achieve a good frosted glass effect. Avoid using a blur radius greater than 200 px, as this may cause performance degradation.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBlurStyleOptionRadius(ArkUI_RenderBlurStyleOption* option, float radius)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBlurStyleOptionRadius(ArkUI_RenderBlurStyleOption* option, float radius)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderBlurStyleOption](capi-arkui-rendernodeutils-arkui-renderblurstyleoption.md)\* option | [ArkUI_RenderBlurStyleOption](capi-arkui-rendernodeutils-arkui-renderblurstyleoption.md) pointer to the target blur style for which the blur radius is to be set. |
| float radius | Blur radius to be set.<br>The value range is [0, +∞).<br>Unit: px.<br>If a negative value is passed, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. |

### OH_ArkUI_RenderNodeUtils_SetBackgroundBlurOption()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetBackgroundBlurOption(ArkUI_RenderNodeHandle node, ArkUI_RenderBlurStyleOption* option)
```

**Description**

Sets a background blur style for a render node. This API is applicable to scenarios where the background content of the node needs to be blurred.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBackgroundBlurOption(ArkUI_RenderNodeHandle node, ArkUI_RenderBlurStyleOption* option)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBackgroundBlurOption(ArkUI_RenderNodeHandle node, ArkUI_RenderBlurStyleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | **ArkUI_RenderNodeHandle** pointer to the target render node for which the background blur style is to be set. |
| [ArkUI_RenderBlurStyleOption](capi-arkui-rendernodeutils-arkui-renderblurstyleoption.md)\* option | [ArkUI_RenderBlurStyleOption](capi-arkui-rendernodeutils-arkui-renderblurstyleoption.md) pointer to the blur style to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_ResetBackgroundBlurOption()

```c
int32_t OH_ArkUI_RenderNodeUtils_ResetBackgroundBlurOption(ArkUI_RenderNodeHandle node)
```

**Description**

Resets a background blur style for a render node.<br> After the reset, there is no background blur style.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_ResetBackgroundBlurOption(ArkUI_RenderNodeHandle node)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_ResetBackgroundBlurOption(ArkUI_RenderNodeHandle node)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | **ArkUI_RenderNodeHandle** pointer to the target render node for which the background blur style is to be reset. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_SetForegroundBlurOption()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetForegroundBlurOption(ArkUI_RenderNodeHandle node, ArkUI_RenderBlurStyleOption* option)
```

**Description**

Sets a foreground blur style for a render node. This API is applicable to scenarios where the foreground image layer of the node needs to be blurred.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetForegroundBlurOption(ArkUI_RenderNodeHandle node, ArkUI_RenderBlurStyleOption* option)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetForegroundBlurOption(ArkUI_RenderNodeHandle node, ArkUI_RenderBlurStyleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | **ArkUI_RenderNodeHandle** pointer to the target render node for which the foreground blur style is to be set. |
| [ArkUI_RenderBlurStyleOption](capi-arkui-rendernodeutils-arkui-renderblurstyleoption.md)\* option | [ArkUI_RenderBlurStyleOption](capi-arkui-rendernodeutils-arkui-renderblurstyleoption.md) pointer to the blur style to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_ResetForegroundBlurOption()

```c
int32_t OH_ArkUI_RenderNodeUtils_ResetForegroundBlurOption(ArkUI_RenderNodeHandle node)
```

**Description**

Resets a foreground blur style for a render node.<br> After the reset, there is no foreground blur style.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_ResetForegroundBlurOption(ArkUI_RenderNodeHandle node)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_ResetForegroundBlurOption(ArkUI_RenderNodeHandle node)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | **ArkUI_RenderNodeHandle** pointer to the target render node for which the foreground blur style is to be reset. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_SetContentBlurOption()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetContentBlurOption(ArkUI_RenderNodeHandle node, ArkUI_RenderBlurStyleOption* option)
```

**Description**

Sets a content blur style for a render node. This API is applicable to scenarios where the content drawn by the node needs to be blurred.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetContentBlurOption(ArkUI_RenderNodeHandle node, ArkUI_RenderBlurStyleOption* option)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetContentBlurOption(ArkUI_RenderNodeHandle node, ArkUI_RenderBlurStyleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | **ArkUI_RenderNodeHandle** pointer to the target render node for which the content blur style is to be set. |
| [ArkUI_RenderBlurStyleOption](capi-arkui-rendernodeutils-arkui-renderblurstyleoption.md)\* option | [ArkUI_RenderBlurStyleOption](capi-arkui-rendernodeutils-arkui-renderblurstyleoption.md) pointer to the blur style to be set. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_ResetContentBlurOption()

```c
int32_t OH_ArkUI_RenderNodeUtils_ResetContentBlurOption(ArkUI_RenderNodeHandle node)
```

**Description**

Resets a content blur style for a render node.<br> After the reset, there is no content blur style.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_ResetContentBlurOption(ArkUI_RenderNodeHandle node)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_ResetContentBlurOption(ArkUI_RenderNodeHandle node)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | **ArkUI_RenderNodeHandle** pointer to the target render node for which the content blur style is to be reset. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_AddRenderNode()

```c
int32_t OH_ArkUI_RenderNodeUtils_AddRenderNode(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle child)
```

**Description**

Adds a child render node to the parent custom node.<br> The parent node supports only the nodes of the **ARKUI_NODE_CUSTOM** type in [ArkUI_NodeType](capi-native-node-h.md#arkui_nodetype). By default, when the [OH_ARKUI_NODE_MOUNT_POLICY_SINGLE_IF_RENDER_NODE](capi-native-type-h.md#oh_arkui_nodemountpolicy) mount policy is used, a custom node can mount only one child render node and cannot mount child nodes of other types at the same time. Since API version 26.0.0, you can set the mount policy to **OH_ARKUI_NODE_MOUNT_POLICY_MIXED** using [OH_ArkUI_NativeModule_SetChildMountPolicy](capi-native-node-h.md#oh_arkui_nativemodule_setchildmountpolicy) to support mixed mounting of multiple child nodes.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_AddRenderNode(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle child)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_AddRenderNode(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle child)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_NodeHandle node | Target parent node. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) child | Child render node to be added. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_NOT_CUSTOM_NODE](capi-error-code-h.md#arkui_errorcode) if the target node is not a custom node. <br>Returns [ARKUI_ERROR_CODE_CHILD_EXISTED](capi-error-code-h.md#arkui_errorcode) if the parent node already has a child node when a non-**OH_ARKUI_NODE_MOUNT_POLICY_MIXED** mount policy is used. <br>Returns [ARKUI_ERROR_CODE_RENDER_PARENT_EXISTED](capi-error-code-h.md#arkui_errorcode) if the target render node has a parent node. <br>Returns [ARKUI_ERROR_CODE_RENDER_HAS_INVALID_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the current render node originates from a **FrameNode** that has been either detached as a child node or destroyed. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_RemoveRenderNode()

```c
int32_t OH_ArkUI_RenderNodeUtils_RemoveRenderNode(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle child)
```

**Description**

Removes the specified child render node from the parent node.<br> The parent node supports only the nodes of the **ARKUI_NODE_CUSTOM** type in [ArkUI_NodeType](capi-native-node-h.md#arkui_nodetype).

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_RemoveRenderNode(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle child)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_RemoveRenderNode(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle child)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_NodeHandle node | Target parent node. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) child | Child render node to be removed. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_NOT_CUSTOM_NODE](capi-error-code-h.md#arkui_errorcode) if the target node is not a custom node. |

### OH_ArkUI_RenderNodeUtils_ClearRenderNodeChildren()

```c
int32_t OH_ArkUI_RenderNodeUtils_ClearRenderNodeChildren(ArkUI_NodeHandle node)
```

**Description**

Clears child render nodes in the parent node.<br> The parent node supports only the nodes of the **ARKUI_NODE_CUSTOM** type in [ArkUI_NodeType](capi-native-node-h.md#arkui_nodetype).

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_ClearRenderNodeChildren(ArkUI_NodeHandle node)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_ClearRenderNodeChildren(ArkUI_NodeHandle node)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_NodeHandle node | Target parent node. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_NOT_CUSTOM_NODE](capi-error-code-h.md#arkui_errorcode) if the target node is not a custom node. |

### OH_ArkUI_RenderNodeUtils_Invalidate()

```c
int32_t OH_ArkUI_RenderNodeUtils_Invalidate(ArkUI_NodeHandle node)
```

**Description**

Marks the target node, triggering its lifecycle and child nodes to re-render.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_Invalidate(ArkUI_NodeHandle node)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_Invalidate(ArkUI_NodeHandle node)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_NodeHandle node | Target node. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_CreateNode()

```c
ArkUI_RenderNodeHandle OH_ArkUI_RenderNodeUtils_CreateNode()
```

**Description**

Creates a render node.<br> After using the render node, call [OH_ArkUI_RenderNodeUtils_DisposeNode](capi-native-render-h.md#oh_arkui_rendernodeutils_disposenode) to destroy it and release the resources.

<!--Device-ArkUI_RenderNodeHandle OH_ArkUI_RenderNodeUtils_CreateNode()--><!--Device-ArkUI_RenderNodeHandle OH_ArkUI_RenderNodeUtils_CreateNode()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) | Target render node. |

### OH_ArkUI_RenderNodeUtils_DisposeNode()

```c
int32_t OH_ArkUI_RenderNodeUtils_DisposeNode(ArkUI_RenderNodeHandle node)
```

**Description**

Destroys the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_DisposeNode(ArkUI_RenderNodeHandle node)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_DisposeNode(ArkUI_RenderNodeHandle node)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_AddChild()

```c
int32_t OH_ArkUI_RenderNodeUtils_AddChild(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child)
```

**Description**

Adds a child node to the target parent render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_AddChild(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_AddChild(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target parent render node. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) child | Child render node to be added. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. <br>Returns [ARKUI_ERROR_CODE_RENDER_HAS_INVALID_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the current render node originates from a **FrameNode** that has been either detached as a child node or destroyed. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_InsertChildAfter()

```c
int32_t OH_ArkUI_RenderNodeUtils_InsertChildAfter(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child, ArkUI_RenderNodeHandle sibling)
```

**Description**

Adds a child node after the target child node of the parent node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_InsertChildAfter(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child, ArkUI_RenderNodeHandle sibling)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_InsertChildAfter(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child, ArkUI_RenderNodeHandle sibling)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target parent render node. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) child | Child render node to be added. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) sibling | Target child node, which is used to determine the reference sibling render node of the insertion position. If the node is not in the current child node list of **node**, the node is appended to the end. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. <br>Returns [ARKUI_ERROR_CODE_RENDER_HAS_INVALID_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the current render node originates from a **FrameNode** that has been either detached as a child node or destroyed. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_AddChildWithPolicy()

```c
ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_AddChildWithPolicy(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child, OH_ArkUI_RenderNodeAttachPolicy policy)
```

**Description**

Adds a child render node to the target parent render node, when the policy requires, migrates the child and its render node subtree to the parent instance.

<!--Device-ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_AddChildWithPolicy(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child, OH_ArkUI_RenderNodeAttachPolicy policy)--><!--Device-ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_AddChildWithPolicy(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child, OH_ArkUI_RenderNodeAttachPolicy policy)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | [in] Target parent render node. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) child | [in] Child render node to be added. |
| [OH_ArkUI_RenderNodeAttachPolicy](capi-native-render-h.md#oh_arkui_rendernodeattachpolicy) policy | [in] Attach policy that determines whether the child inherits the parent render node's instance. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | Error code. <ul><li>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs.</li> <li>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed.</li> <li>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a FrameNode.</li> <li>Returns [ARKUI_ERROR_CODE_RENDER_HAS_INVALID_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the current render node originates from a FrameNode that has been either detached as a child node or destroyed.</li></ul> |

### OH_ArkUI_RenderNodeUtils_InsertChildAfterWithPolicy()

```c
ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_InsertChildAfterWithPolicy(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child, ArkUI_RenderNodeHandle sibling, OH_ArkUI_RenderNodeAttachPolicy policy)
```

**Description**

Insert a child node after the target child node of the parent node, when the policy requires, migrates the child and its render node subtree to the parent instance.

<!--Device-ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_InsertChildAfterWithPolicy(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child, ArkUI_RenderNodeHandle sibling, OH_ArkUI_RenderNodeAttachPolicy policy)--><!--Device-ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_InsertChildAfterWithPolicy(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child, ArkUI_RenderNodeHandle sibling, OH_ArkUI_RenderNodeAttachPolicy policy)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.1.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | [in] Target parent render node. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) child | [in] Child render node to be inserted. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) sibling | [in] Target child node, which is used to determine the reference sibling render node of the insertion position. If the node is not in the current child node list of **node**, the node is appended to the end. |
| [OH_ArkUI_RenderNodeAttachPolicy](capi-native-render-h.md#oh_arkui_rendernodeattachpolicy) policy | [in] Attach policy that determines whether the child inherits the parent render node's instance. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | Error code. <ul><li>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful.</li> <li>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs.</li> <li>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed.</li> <li>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node or child originates from a FrameNode.</li> <li>Returns [ARKUI_ERROR_CODE_RENDER_HAS_INVALID_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the current render node originates from a FrameNode that has been either detached as a child node or destroyed.</li></ul> |

### OH_ArkUI_RenderNodeUtils_RemoveChild()

```c
int32_t OH_ArkUI_RenderNodeUtils_RemoveChild(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child)
```

**Description**

Removes a child node from the specified render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_RemoveChild(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_RemoveChild(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle child)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target parent render node. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) child | Child render node to be removed. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_ClearChildren()

```c
int32_t OH_ArkUI_RenderNodeUtils_ClearChildren(ArkUI_RenderNodeHandle node)
```

**Description**

Clears all child nodes of the specified render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_ClearChildren(ArkUI_RenderNodeHandle node)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_ClearChildren(ArkUI_RenderNodeHandle node)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetChild()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetChild(ArkUI_RenderNodeHandle node, int32_t index, ArkUI_RenderNodeHandle* child)
```

**Description**

Obtains the child node at the specified index.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetChild(ArkUI_RenderNodeHandle node, int32_t index, ArkUI_RenderNodeHandle* child)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetChild(ArkUI_RenderNodeHandle node, int32_t index, ArkUI_RenderNodeHandle* child)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target parent render node. |
| int32_t index | Index of the child node. The value range is [0, Number of child nodes - 1]. If the index is less than 0, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned. If the index is greater than or equal to the number of child nodes, [ARKUI_ERROR_CODE_RENDER_CHILD_NOT_EXIST](capi-error-code-h.md#arkui_errorcode) is returned. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md)\* child | Render node pointer used to receive the child node. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_CHILD_NOT_EXIST](capi-error-code-h.md#arkui_errorcode) if the corresponding render child node is not found. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetFirstChild()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetFirstChild(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle* child)
```

**Description**

Obtains the first child node of the specified render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetFirstChild(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle* child)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetFirstChild(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle* child)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md)\* child | Render node pointer used to receive the first child node. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_CHILD_NOT_EXIST](capi-error-code-h.md#arkui_errorcode) if the corresponding render child node is not found. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetNextSibling()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetNextSibling(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle* sibling)
```

**Description**

Obtains the next sibling node of the specified node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetNextSibling(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle* sibling)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetNextSibling(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle* sibling)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Reference node. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md)\* sibling | Pointer to the render node, which is used to receive the next sibling node. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_CHILD_NOT_EXIST](capi-error-code-h.md#arkui_errorcode) if the corresponding render child node is not found. |

### OH_ArkUI_RenderNodeUtils_GetPreviousSibling()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetPreviousSibling(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle* sibling)
```

**Description**

Obtains the previous sibling node of the specified node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetPreviousSibling(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle* sibling)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetPreviousSibling(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle* sibling)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Reference node. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md)\* sibling | Pointer to the render node, which is used to receive the previous sibling node. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_CHILD_NOT_EXIST](capi-error-code-h.md#arkui_errorcode) if the corresponding render child node is not found. |

### OH_ArkUI_RenderNodeUtils_GetChildren()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetChildren(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle** children, int32_t* count)
```

**Description**

Obtains all child render nodes of the parent render node.<br> The caller is responsible for releasing the returned child node array.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetChildren(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle** children, int32_t* count)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetChildren(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeHandle** children, int32_t* count)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target parent render node. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md)\*\* children | Pointer array used to store all child render nodes. |
| int32_t\* count | Pointer used to store the number of obtained child nodes. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetChildrenCount()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetChildrenCount(ArkUI_RenderNodeHandle node, int32_t* count)
```

**Description**

Obtains the number of child render nodes of the specified render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetChildrenCount(ArkUI_RenderNodeHandle node, int32_t* count)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetChildrenCount(ArkUI_RenderNodeHandle node, int32_t* count)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target parent render node. |
| int32_t\* count | Pointer used to store the number of child nodes. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetBackgroundColor()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetBackgroundColor(ArkUI_RenderNodeHandle node, uint32_t color)
```

**Description**

Sets the background color for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBackgroundColor(ArkUI_RenderNodeHandle node, uint32_t color)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBackgroundColor(ArkUI_RenderNodeHandle node, uint32_t color)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| uint32_t color | ARGB color value (32-bit unsigned integer). <br>Default value: **0x00000000**. <br>**Description of color byte layout**: <br>- Bits 24-31: alpha channel (0x00 for fully transparent, 0xFF for fully opaque). <br>- Bits 16-23: red channel. <br>- Bits 8-15: green channel. <br>- Bits 0-7: blue channel. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetBackgroundColor()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetBackgroundColor(ArkUI_RenderNodeHandle node, uint32_t* color)
```

**Description**

Obtains the background color of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetBackgroundColor(ArkUI_RenderNodeHandle node, uint32_t* color)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetBackgroundColor(ArkUI_RenderNodeHandle node, uint32_t* color)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| uint32_t\* color | Integer pointer used to store the obtained ARGB color value. <br>Default value: **0x00000000**. <br>**Description of color byte layout**: <br>- Bits 24-31: alpha channel (0x00 for fully transparent, 0xFF for fully opaque). <br>- Bits 16-23: red channel. <br>- Bits 8-15: green channel. <br>- Bits 0-7: blue channel. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetClipToFrame()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetClipToFrame(ArkUI_RenderNodeHandle node, int32_t clipToFrame)
```

**Description**

Sets whether to clip the render node based on the frame area.<br> The frame area is determined by the node size and position. Different from [OH_ArkUI_RenderNodeUtils_SetClipToBounds](capi-native-render-h.md#oh_arkui_rendernodeutils_setcliptobounds), which clips the render node based on the node bounds (rounded corner bounds are used when rounded corners are configured), this API always uses the frame rectangle. To clip the render node based on a custom shape, use [OH_ArkUI_RenderNodeUtils_SetClip](capi-native-render-h.md#oh_arkui_rendernodeutils_setclip). If this parameter is set to **1**, the content that exceeds the clipping area will be clipped.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetClipToFrame(ArkUI_RenderNodeHandle node, int32_t clipToFrame)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetClipToFrame(ArkUI_RenderNodeHandle node, int32_t clipToFrame)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| int32_t clipToFrame | Whether to clip the render node based on the frame area. <br>**1**: yes; **0**: no. <br>Default value: **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) if the parameter value is out of range. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetClipToFrame()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetClipToFrame(ArkUI_RenderNodeHandle node, int32_t* clipToFrame)
```

**Description**

Obtains whether the render node is clipped based on the frame area.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetClipToFrame(ArkUI_RenderNodeHandle node, int32_t* clipToFrame)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetClipToFrame(ArkUI_RenderNodeHandle node, int32_t* clipToFrame)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| int32_t\* clipToFrame | Pointer used to receive the state value indicating whether the render node is clipped based on the frame area. <br>**1**: The render node is clipped based on the frame area; **0**: The render node is not clipped based on the frame area. <br>Default value: **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetClipToBounds()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetClipToBounds(ArkUI_RenderNodeHandle node, int32_t clipToBounds)
```

**Description**

Sets whether to clip the render node based on its bounds.<br> When rounded corners are configured for a node, the rounded corner bounds are used. When this parameter is set to **1**, the content that exceeds the clipping area will be clipped.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetClipToBounds(ArkUI_RenderNodeHandle node, int32_t clipToBounds)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetClipToBounds(ArkUI_RenderNodeHandle node, int32_t clipToBounds)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| int32_t clipToBounds | Whether to clip the render node based on its bounds. <br>**1**: yes; **0**: no. <br>Default value: **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) if the parameter value is out of range. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetClipToBounds()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetClipToBounds(ArkUI_RenderNodeHandle node, int32_t* clipToBounds)
```

**Description**

Obtains whether the render node is clipped based on its bounds.<br> When rounded corners are configured for a node, the rounded corner bounds are used.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetClipToBounds(ArkUI_RenderNodeHandle node, int32_t* clipToBounds)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetClipToBounds(ArkUI_RenderNodeHandle node, int32_t* clipToBounds)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| int32_t\* clipToBounds | Pointer used to receive the state value indicating whether the render node is clipped based on its bounds. <br>**1**: The render node is clipped based on its bounds; **0**: The render node is not clipped based on its bounds. <br>Default value: **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetOpacity()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetOpacity(ArkUI_RenderNodeHandle node, float opacity)
```

**Description**

Sets the opacity value for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetOpacity(ArkUI_RenderNodeHandle node, float opacity)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetOpacity(ArkUI_RenderNodeHandle node, float opacity)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float opacity | Opacity value (0.0–1.0). <br>Default value: **1**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) if the parameter value is out of range. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetOpacity()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetOpacity(ArkUI_RenderNodeHandle node, float* opacity)
```

**Description**

Obtains the opacity value of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetOpacity(ArkUI_RenderNodeHandle node, float* opacity)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetOpacity(ArkUI_RenderNodeHandle node, float* opacity)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float\* opacity | Pointer used to store the opacity value (0.0–1.0). <br>Default value: **1**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetSize()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetSize(ArkUI_RenderNodeHandle node, int32_t width, int32_t height)
```

**Description**

Sets the size for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetSize(ArkUI_RenderNodeHandle node, int32_t width, int32_t height)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetSize(ArkUI_RenderNodeHandle node, int32_t width, int32_t height)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| int32_t width | Width, in px. <br>Default value: **0**. The value must be greater than or equal to 0. If a negative value is passed, [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) is returned. |
| int32_t height | Height, in px. <br>Default value: **0**. The value must be greater than or equal to 0. If a negative value is passed, [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) is returned. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) if the parameter value is out of range. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetSize()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetSize(ArkUI_RenderNodeHandle node, int32_t* width, int32_t* height)
```

**Description**

Obtains the size of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetSize(ArkUI_RenderNodeHandle node, int32_t* width, int32_t* height)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetSize(ArkUI_RenderNodeHandle node, int32_t* width, int32_t* height)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| int32_t\* width | Pointer used to receive the width value, in px. The value range is [0, INT_MAX]. <br>Default value: **0**. |
| int32_t\* height | Pointer used to receive the height value, in px. The value range is [0, INT_MAX]. <br>Default value: **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetPosition()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetPosition(ArkUI_RenderNodeHandle node, int32_t x, int32_t y)
```

**Description**

Sets the position coordinates for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetPosition(ArkUI_RenderNodeHandle node, int32_t x, int32_t y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetPosition(ArkUI_RenderNodeHandle node, int32_t x, int32_t y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| int32_t x | X-coordinate (in px). <br>Default value: **0**, in px. |
| int32_t y | Y-coordinate (in px). <br>Default value: **0**, in px. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetPosition()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetPosition(ArkUI_RenderNodeHandle node, int32_t* x, int32_t* y)
```

**Description**

Obtains the position coordinates of the render node. The coordinates are the position offset of the render node relative to its parent node after the parent node lays out the node. The unit is px. The **offset** attribute that takes effect after the layout and the **position** attribute that does not participate in the layout do not affect the coordinates.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetPosition(ArkUI_RenderNodeHandle node, int32_t* x, int32_t* y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetPosition(ArkUI_RenderNodeHandle node, int32_t* x, int32_t* y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| int32_t\* x | Pointer used to store the x-coordinate (in px). <br>Default value: **0**, in px. |
| int32_t\* y | Pointer used to store the y-coordinate (in px). <br>Default value: **0**, in px. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetPivot()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetPivot(ArkUI_RenderNodeHandle node, float x, float y)
```

**Description**

Sets the pivot point for the transformation of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetPivot(ArkUI_RenderNodeHandle node, float x, float y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetPivot(ArkUI_RenderNodeHandle node, float x, float y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float x | Normalized X-coordinate of the pivot point. The value range is [0.0, 1.0]. The API does not verify this range. If the value is out of range, the input value is still used. <br>Default value: **0.5**. |
| float y | Normalized Y-coordinate of the pivot point. The value range is [0.0, 1.0]. The API does not verify this range. If the value is out of range, the input value is still used. <br>Default value: **0.5**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetPivot()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetPivot(ArkUI_RenderNodeHandle node, float* x, float* y)
```

**Description**

Obtains the pivot point coordinates of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetPivot(ArkUI_RenderNodeHandle node, float* x, float* y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetPivot(ArkUI_RenderNodeHandle node, float* x, float* y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float\* x | Pointer used to store the x-coordinate of the pivot point. <br>Default value: **0.5**. |
| float\* y | Pointer used to store the y-coordinate of the pivot point. <br>Default value: **0.5**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetScale()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetScale(ArkUI_RenderNodeHandle node, float x, float y)
```

**Description**

Sets the scale factors for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetScale(ArkUI_RenderNodeHandle node, float x, float y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetScale(ArkUI_RenderNodeHandle node, float x, float y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float x | Scale factor on the x-axis. <br>Default value: **1**. |
| float y | Scale factor on the y-axis. <br>Default value: **1**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetScale()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetScale(ArkUI_RenderNodeHandle node, float* x, float* y)
```

**Description**

Obtains the scale factors of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetScale(ArkUI_RenderNodeHandle node, float* x, float* y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetScale(ArkUI_RenderNodeHandle node, float* x, float* y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float\* x | Pointer used to store the scale factor on the x-axis. <br>Default value: **1**. |
| float\* y | Pointer used to store the scale factor on the y-axis. <br>Default value: **1**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetTranslation()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetTranslation(ArkUI_RenderNodeHandle node, float x, float y)
```

**Description**

Sets the translation offset for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetTranslation(ArkUI_RenderNodeHandle node, float x, float y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetTranslation(ArkUI_RenderNodeHandle node, float x, float y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float x | Horizontal translation offset (in pixels). <br>Default value: **0**. |
| float y | Vertical translation offset (in pixels). <br>Default value: **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetTranslation()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetTranslation(ArkUI_RenderNodeHandle node, float* x, float* y)
```

**Description**

Obtains the translation offset of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetTranslation(ArkUI_RenderNodeHandle node, float* x, float* y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetTranslation(ArkUI_RenderNodeHandle node, float* x, float* y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float\* x | Pointer used to receive the horizontal translation offset, in px. <br>Default value: **0**. |
| float\* y | Pointer used to receive the vertical translation offset, in px. <br>Default value: **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetRotation()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetRotation(ArkUI_RenderNodeHandle node, float x, float y, float z)
```

**Description**

Sets the rotation angles for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetRotation(ArkUI_RenderNodeHandle node, float x, float y, float z)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetRotation(ArkUI_RenderNodeHandle node, float x, float y, float z)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float x | Rotation angle around the x-axis (in degrees). <br>Default value: **0**. |
| float y | Rotation angle around the y-axis (in degrees). <br>Default value: **0**. |
| float z | Rotation angle around the z-axis (in degrees). <br>Default value: **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetRotation()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetRotation(ArkUI_RenderNodeHandle node, float* x, float* y, float* z)
```

**Description**

Obtains the rotation angles of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetRotation(ArkUI_RenderNodeHandle node, float* x, float* y, float* z)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetRotation(ArkUI_RenderNodeHandle node, float* x, float* y, float* z)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float\* x | Pointer used to store the rotation angle around the x-axis (in degrees). <br>Default value: **0**. |
| float\* y | Pointer used to store the rotation angle around the y-axis (in degrees). <br>Default value: **0**. |
| float\* z | Pointer used to store the rotation angle around the z-axis (in degrees). <br>Default value: **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetTransform()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetTransform(ArkUI_RenderNodeHandle node, float* matrix)
```

**Description**

Sets the transformation matrix for the render node.<br> This API is used to control the scaling, rotation, translation, skewing, and perspective projection effects of a render node using a 4 x 4 matrix.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetTransform(ArkUI_RenderNodeHandle node, float* matrix)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetTransform(ArkUI_RenderNodeHandle node, float* matrix)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float\* matrix | Float array of 4x4 transformation matrix (16 consecutive values). The transformation matrix must be provided as 16 consecutive float values in row-major order: [m00, m01, m02, m03, m10, m11, m12, m13, m20, m21, m22, m23, m30, m31, m32, m33] The matrix is represented as follows: \| m00 m01 m02 m03 \| \| m10 m11 m12 m13 \| \| m20 m21 m22 m23 \| \| m30 m31 m32 m33 \| Matrix components: \| m00  \| Scale value for the x-axis. The default value is **1** in the identity matrix.        \| \| m01  \| Second value, affected by rotation or skewing around x, y, z axes.                    \| \| m02  \| Third value, affected by rotation around x, y, z axes.                                \| \| m03  \| Fourth value, affected by perspective projection.                                     \| \| m10  \| Fifth value, affected by rotation or skewing around x, y, z axes.                     \| \| m11  \| Scale value for the y-axis. The default value is **1** in the identity matrix.        \| \| m12  \| Seventh value, affected by rotation around x, y, z axes.                              \| \| m13  \| Eighth value, affected by perspective projection.                                     \| \| m20  \| Ninth value, affected by rotation around x, y, z axes.                                \| \| m21  \| Tenth value, affected by rotation around x, y, z axes.                                \| \| m22  \| Scale value for the z-axis. The default value is **1** in the identity matrix.        \| \| m23  \| Twelfth value, affected by perspective projection.                                    \| \| m30  \| Translation value for the x-axis (in px). The default value is **0** in the identity   \| \|      \| matrix.                                                                                \| \| m31  \| Translation value for the y-axis (in px). The default value is **0** in the identity   \| \|      \| matrix.                                                                                \| \| m32  \| Translation value for the z-axis (in px). The default value is **0** in the identity   \| \|      \| matrix.                                                                                \| \| m33  \| Valid in homogeneous coordinates, producing perspective projection effects.            \| |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) if the parameter value is out of range. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetShadowColor()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetShadowColor(ArkUI_RenderNodeHandle node, uint32_t color)
```

**Description**

Sets the shadow color for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetShadowColor(ArkUI_RenderNodeHandle node, uint32_t color)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetShadowColor(ArkUI_RenderNodeHandle node, uint32_t color)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| uint32_t color | ARGB color value (32-bit unsigned integer). <br>Default value: **0x00000000**. <br>**Description of color byte layout**: <br>- Bits 24-31: alpha channel (0x00 for fully transparent, 0xFF for fully opaque). <br>- Bits 16-23: red channel. <br>- Bits 8-15: green channel. <br>- Bits 0-7: blue channel. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetShadowColor()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetShadowColor(ArkUI_RenderNodeHandle node, uint32_t* color)
```

**Description**

Obtains the shadow color of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetShadowColor(ArkUI_RenderNodeHandle node, uint32_t* color)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetShadowColor(ArkUI_RenderNodeHandle node, uint32_t* color)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| uint32_t\* color | Integer pointer used to receive the ARGB color value. If the shadow color is not set, the received value is **0x00000000** (fully transparent). <br>**Description of color byte layout**: <br>- Bits 24-31: alpha channel (0x00 for fully transparent, 0xFF for fully opaque). <br>- Bits 16-23: red channel. <br>- Bits 8-15: green channel. <br>- Bits 0-7: blue channel. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetShadowOffset()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetShadowOffset(ArkUI_RenderNodeHandle node, int32_t x, int32_t y)
```

**Description**

Sets the shadow offset for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetShadowOffset(ArkUI_RenderNodeHandle node, int32_t x, int32_t y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetShadowOffset(ArkUI_RenderNodeHandle node, int32_t x, int32_t y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| int32_t x | Horizontal offset (in pixels). <br>Default value: **0**. |
| int32_t y | Vertical offset (in pixels). <br>Default value: **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetShadowOffset()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetShadowOffset(ArkUI_RenderNodeHandle node, int32_t* x, int32_t* y)
```

**Description**

Obtains the shadow offset of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetShadowOffset(ArkUI_RenderNodeHandle node, int32_t* x, int32_t* y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetShadowOffset(ArkUI_RenderNodeHandle node, int32_t* x, int32_t* y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| int32_t\* x | Pointer used to store the horizontal offset. <br>Default value: **0**, in px. |
| int32_t\* y | Pointer used to store the vertical offset. <br>Default value: **0**, in px. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetShadowAlpha()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetShadowAlpha(ArkUI_RenderNodeHandle node, float alpha)
```

**Description**

Sets the shadow alpha (transparency) for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetShadowAlpha(ArkUI_RenderNodeHandle node, float alpha)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetShadowAlpha(ArkUI_RenderNodeHandle node, float alpha)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float alpha | Alpha channel of the shadow. The value range is [0.0, 1.0]. If a value beyond the range is passed, [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) is returned. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) if the parameter value is out of range. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetShadowAlpha()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetShadowAlpha(ArkUI_RenderNodeHandle node, float* alpha)
```

**Description**

Obtains the shadow alpha (transparency) of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetShadowAlpha(ArkUI_RenderNodeHandle node, float* alpha)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetShadowAlpha(ArkUI_RenderNodeHandle node, float* alpha)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float\* alpha | Pointer used to receive the alpha channel of the shadow. If no shadow-related attribute is set, the received value is **-1.0**, indicating that no attribute is configured. After a shadow-related attribute is set, the received value ranges from 0.0 to 1.0. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetShadowElevation()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetShadowElevation(ArkUI_RenderNodeHandle node, float elevation)
```

**Description**

Sets the shadow elevation for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetShadowElevation(ArkUI_RenderNodeHandle node, float elevation)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetShadowElevation(ArkUI_RenderNodeHandle node, float elevation)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float elevation | Shadow elevation, in px. The value range is [0, +∞). If a negative value is passed, [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) is returned. <br>Default value: **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) if the parameter value is out of range. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetShadowElevation()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetShadowElevation(ArkUI_RenderNodeHandle node, float* elevation)
```

**Description**

Obtains the shadow elevation of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetShadowElevation(ArkUI_RenderNodeHandle node, float* elevation)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetShadowElevation(ArkUI_RenderNodeHandle node, float* elevation)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float\* elevation | Pointer used to receive the shadow elevation value, in px. The value range is [0, +∞). If the shadow elevation is not set, the received value is **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetShadowRadius()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetShadowRadius(ArkUI_RenderNodeHandle node, float radius)
```

**Description**

Sets the shadow radius for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetShadowRadius(ArkUI_RenderNodeHandle node, float radius)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetShadowRadius(ArkUI_RenderNodeHandle node, float radius)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float radius | Shadow radius, in px. The value range is [0, +∞). If a negative value is passed, [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) is returned. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) if the parameter value is out of range. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetShadowRadius()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetShadowRadius(ArkUI_RenderNodeHandle node, float* radius)
```

**Description**

Obtains the shadow radius of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetShadowRadius(ArkUI_RenderNodeHandle node, float* radius)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetShadowRadius(ArkUI_RenderNodeHandle node, float* radius)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float\* radius | Pointer used to receive the shadow radius, in px. After the shadow radius is set, the received value range is [0, +∞). If the shadow radius is not set, the received value is **0** in versions earlier than API 26.0.0 and **-1** since API 26.0.0. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetBorderStyle()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetBorderStyle(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderStyleOption* borderStyle)
```

**Description**

Sets the border style for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBorderStyle(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderStyleOption* borderStyle)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBorderStyle(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderStyleOption* borderStyle)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| [ArkUI_NodeBorderStyleOption](capi-arkui-rendernodeutils-arkui-nodeborderstyle.md)\* borderStyle | Pointer to the border style. <br>Default value in the struct pointer: [ARKUI_BORDER_STYLE_SOLID](capi-native-type-h.md#arkui_borderstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetBorderStyle()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetBorderStyle(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderStyleOption** borderStyle)
```

**Description**

Obtains the border style of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetBorderStyle(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderStyleOption** borderStyle)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetBorderStyle(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderStyleOption** borderStyle)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| [ArkUI_NodeBorderStyleOption](capi-arkui-rendernodeutils-arkui-nodeborderstyle.md)\*\* borderStyle | Pointer used to store the border style. <br>Default value in the struct pointer: [ARKUI_BORDER_STYLE_SOLID](capi-native-type-h.md#arkui_borderstyle). |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetBorderWidth()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetBorderWidth(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderWidthOption* borderWidth)
```

**Description**

Sets the border width for the render node.<br> The border width must be less than the node size.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBorderWidth(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderWidthOption* borderWidth)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBorderWidth(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderWidthOption* borderWidth)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| [ArkUI_NodeBorderWidthOption](capi-arkui-rendernodeutils-arkui-nodeborderwidth.md)\* borderWidth | Pointer to the border width. <br>Default value in the struct pointer: **0**. Unit: px. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetBorderWidth()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetBorderWidth(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderWidthOption** borderWidth)
```

**Description**

Obtains the border width of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetBorderWidth(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderWidthOption** borderWidth)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetBorderWidth(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderWidthOption** borderWidth)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| [ArkUI_NodeBorderWidthOption](capi-arkui-rendernodeutils-arkui-nodeborderwidth.md)\*\* borderWidth | Pointer used to store the border width. <br>Default value in the struct pointer: **0**. Unit: px. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetBorderColor()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetBorderColor(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderColorOption* borderColor)
```

**Description**

Sets the border color for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBorderColor(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderColorOption* borderColor)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBorderColor(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderColorOption* borderColor)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| [ArkUI_NodeBorderColorOption](capi-arkui-rendernodeutils-arkui-nodebordercolor.md)\* borderColor | Pointer to the border color. <br>Default value in the struct pointer: **0x00000000**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetBorderColor()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetBorderColor(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderColorOption** borderColor)
```

**Description**

Obtains the border color of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetBorderColor(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderColorOption** borderColor)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetBorderColor(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderColorOption** borderColor)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| [ArkUI_NodeBorderColorOption](capi-arkui-rendernodeutils-arkui-nodebordercolor.md)\*\* borderColor | Pointer used to store the border color. <br>Default value in the struct pointer: **0x00000000**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetBorderRadius()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetBorderRadius(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderRadiusOption* borderRadius)
```

**Description**

Sets the border corner radius for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBorderRadius(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderRadiusOption* borderRadius)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBorderRadius(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderRadiusOption* borderRadius)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| [ArkUI_NodeBorderRadiusOption](capi-arkui-rendernodeutils-arkui-nodeborderradius.md)\* borderRadius | Pointer to the border radius. <br>The default radius of each corner is 0, in px. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetBorderRadius()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetBorderRadius(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderRadiusOption** borderRadius)
```

**Description**

Obtains the border corner radius of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetBorderRadius(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderRadiusOption** borderRadius)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetBorderRadius(ArkUI_RenderNodeHandle node, ArkUI_NodeBorderRadiusOption** borderRadius)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| [ArkUI_NodeBorderRadiusOption](capi-arkui-rendernodeutils-arkui-nodeborderradius.md)\*\* borderRadius | Pointer used to store the border corner radius. <br>The default radius of each corner is 0, in px. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetMask()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetMask(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeMaskOption* mask)
```

**Description**

Applies a mask to the render node using the mask configuration.<br> The mask layer range is determined by the node boundary. The part of the mask shape that exceeds the node boundary is not displayed. Calling [OH_ArkUI_RenderNodeUtils_SetDrawRegion](capi-native-render-h.md#oh_arkui_rendernodeutils_setdrawregion) will not expand the mask layer range.<br> The mask is created as follows:
1. Add brightness and a linear color filter to the mask layer.
2. Draw the mask graphic under this filter.
3. Use the original node image as the source color and the mask graphic as the target color, and blend them into a mask image using the [BlendMode.SRC_IN](../apis-arkgraphics2d/arkts-apis-graphics-drawing-e.md#blendmode) API.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetMask(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeMaskOption* mask)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetMask(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeMaskOption* mask)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| [ArkUI_RenderNodeMaskOption](capi-arkui-rendernodeutils-arkui-rendernodemaskoption.md)\* mask | Pointer to the mask configuration. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetClip()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetClip(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeClipOption* clip)
```

**Description**

Applies clipping to the render node using the clipping configuration.<br> The clipping shape can exceed the node boundary. To display the drawing content outside the node boundary, call [OH_ArkUI_RenderNodeUtils_SetDrawRegion](capi-native-render-h.md#oh_arkui_rendernodeutils_setdrawregion) to set the drawing area that covers the content. The final display is still affected by other clipping conditions.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetClip(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeClipOption* clip)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetClip(ArkUI_RenderNodeHandle node, ArkUI_RenderNodeClipOption* clip)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| [ArkUI_RenderNodeClipOption](capi-arkui-rendernodeutils-arkui-rendernodeclipoption.md)\* clip | Pointer to the clipping configuration. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetMarkNodeGroup()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetMarkNodeGroup(ArkUI_RenderNodeHandle node, bool markNodeGroup)
```

**Description**

Sets whether to form a render group with the target node and its subtree.<br> If the **markNodeGroup** parameter is set to **true**, the system generates an offscreen cache that contains the node and its subtree to reuse the drawing result. This is applicable to scenarios where the subtree content is fixed and only the overall application animation is required. When this API is used together with screenshot, blur, brightness adjustment, or blending operations, display exceptions or performance deterioration may occur.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetMarkNodeGroup(ArkUI_RenderNodeHandle node, bool markNodeGroup)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetMarkNodeGroup(ArkUI_RenderNodeHandle node, bool markNodeGroup)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| bool markNodeGroup | Whether to form a node group with the target node and its subtree. <br>**true**: form a node group and perform offscreen rendering; **false**: do not form a node group. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetBounds()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetBounds(ArkUI_RenderNodeHandle node, int32_t x, int32_t y, int32_t width, int32_t height)
```

**Description**

Sets the bounds for the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBounds(ArkUI_RenderNodeHandle node, int32_t x, int32_t y, int32_t width, int32_t height)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetBounds(ArkUI_RenderNodeHandle node, int32_t x, int32_t y, int32_t width, int32_t height)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| int32_t x | X-coordinate of the upper left corner of the bounds, in pixels. <br>Default value: **0**. |
| int32_t y | Y-coordinate of the upper left corner of the bounds, in pixels. <br>Default value: **0**. |
| int32_t width | Width of the bounds (in pixels). <br>Default value: **0**. The value must be greater than or equal to 0. If a negative value is passed, [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) is returned. |
| int32_t height | Height of the bounds (in pixels). <br>Default value: **0**. The value must be greater than or equal to 0. If a negative value is passed, [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) is returned. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_PARAM_OUT_OF_RANGE](capi-error-code-h.md#arkui_errorcode) if the parameter value is out of range. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_GetBounds()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetBounds(ArkUI_RenderNodeHandle node, int32_t* x, int32_t* y, int32_t* width, int32_t* height)
```

**Description**

Obtains the bounds of the render node.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetBounds(ArkUI_RenderNodeHandle node, int32_t* x, int32_t* y, int32_t* width, int32_t* height)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetBounds(ArkUI_RenderNodeHandle node, int32_t* x, int32_t* y, int32_t* width, int32_t* height)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| int32_t\* x | Pointer used to store the x-coordinate of the upper left corner of the bounds, in pixels. <br>Default value: **0**. |
| int32_t\* y | Pointer used to store the y-coordinate of the upper left corner of the bounds, in pixels. <br>Default value: **0**. |
| int32_t\* width | Pointer used to store the width of the bound, in pixels. The value range is [0, INT_MAX]. <br>Default value: **0**. |
| int32_t\* height | Pointer used to store the height of the bound, in pixels. The value range is [0, INT_MAX]. <br>Default value: **0**. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_SetDrawRegion()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetDrawRegion(ArkUI_RenderNodeHandle node, float x, float y, float w, float h)
```

**Description**

Sets the drawing region for the render node.<br> The drawing area is defined by the x, y, w, and h coordinates in the local coordinate system of the node. This area is combined with the node's own range and is used to calculate the node's drawing range and dirty regions. If the drawing content exceeds the node's boundary, the area should cover the entire overflow. This API does not change the node's boundary or expand the mask layer's range.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetDrawRegion(ArkUI_RenderNodeHandle node, float x, float y, float w, float h)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetDrawRegion(ArkUI_RenderNodeHandle node, float x, float y, float w, float h)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| float x | X-coordinate of the upper left corner of the drawing area relative to the origin of the local coordinate system of the node, in px. |
| float y | Y-coordinate of the upper left corner of the drawing area relative to the origin of the local coordinate system of the node, in px. |
| float w | Width of the drawing area, in px. |
| float h | Height of the drawing area, in px. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_AttachContentModifier()

```c
int32_t OH_ArkUI_RenderNodeUtils_AttachContentModifier(ArkUI_RenderNodeHandle node, ArkUI_RenderContentModifierHandle modifier)
```

**Description**

Attaches a content modifier to the render node.<br> This API is used to extend the custom drawing content of a node through the **onDraw** callback.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachContentModifier(ArkUI_RenderNodeHandle node, ArkUI_RenderContentModifierHandle modifier)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachContentModifier(ArkUI_RenderNodeHandle node, ArkUI_RenderContentModifierHandle modifier)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) node | Target render node. |
| [ArkUI_RenderContentModifierHandle](capi-arkui-rendernodeutils-arkui-rendercontentmodifier8h.md) modifier | Content modifier. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_IS_FROM_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the target node originates from a **FrameNode**. This specification is supported since API version 22. |

### OH_ArkUI_RenderNodeUtils_CreateContentModifier()

```c
ArkUI_RenderContentModifierHandle OH_ArkUI_RenderNodeUtils_CreateContentModifier()
```

**Description**

Creates a content modifier.<br> This API is used to save the drawing attributes, set the **onDraw** callback, and attach the content modifier to the render node. After using the content modifier, call [OH_ArkUI_RenderNodeUtils_DisposeContentModifier](capi-native-render-h.md#oh_arkui_rendernodeutils_disposecontentmodifier) to release it.

<!--Device-ArkUI_RenderContentModifierHandle OH_ArkUI_RenderNodeUtils_CreateContentModifier()--><!--Device-ArkUI_RenderContentModifierHandle OH_ArkUI_RenderNodeUtils_CreateContentModifier()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RenderContentModifierHandle](capi-arkui-rendernodeutils-arkui-rendercontentmodifier8h.md) | Content modifier. |

### OH_ArkUI_RenderNodeUtils_DisposeContentModifier()

```c
void OH_ArkUI_RenderNodeUtils_DisposeContentModifier(ArkUI_RenderContentModifierHandle modifier)
```

**Description**

Disposes of the content modifier.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeContentModifier(ArkUI_RenderContentModifierHandle modifier)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeContentModifier(ArkUI_RenderContentModifierHandle modifier)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderContentModifierHandle](capi-arkui-rendernodeutils-arkui-rendercontentmodifier8h.md) modifier | Content modifier. |

### OH_ArkUI_RenderNodeUtils_AttachFloatProperty()

```c
int32_t OH_ArkUI_RenderNodeUtils_AttachFloatProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_FloatPropertyHandle property)
```

**Description**

Attaches a float property to the target content modifier.<br> This API is used to pass or update floating-point drawing parameters in the drawing callback.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachFloatProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_FloatPropertyHandle property)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachFloatProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_FloatPropertyHandle property)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderContentModifierHandle](capi-arkui-rendernodeutils-arkui-rendercontentmodifier8h.md) modifier | Target content modifier to which the property is to be attached. |
| [ArkUI_FloatPropertyHandle](capi-arkui-rendernodeutils-arkui-floatproperty8h.md) property | Float property. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_AttachVector2Property()

```c
int32_t OH_ArkUI_RenderNodeUtils_AttachVector2Property(ArkUI_RenderContentModifierHandle modifier, ArkUI_Vector2PropertyHandle property)
```

**Description**

Attaches a 2D vector property to the target content modifier.<br> This API is used to pass or update drawing parameters such as 2D coordinates and offsets in the drawing callback.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachVector2Property(ArkUI_RenderContentModifierHandle modifier, ArkUI_Vector2PropertyHandle property)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachVector2Property(ArkUI_RenderContentModifierHandle modifier, ArkUI_Vector2PropertyHandle property)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderContentModifierHandle](capi-arkui-rendernodeutils-arkui-rendercontentmodifier8h.md) modifier | Target content modifier to which the property is to be attached. |
| [ArkUI_Vector2PropertyHandle](capi-arkui-rendernodeutils-arkui-vector2property8h.md) property | 2D vector property. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_AttachColorProperty()

```c
int32_t OH_ArkUI_RenderNodeUtils_AttachColorProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_ColorPropertyHandle property)
```

**Description**

Attaches a color property to the target content modifier.<br> This API is used to pass or update color drawing parameters in the drawing callback.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachColorProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_ColorPropertyHandle property)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachColorProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_ColorPropertyHandle property)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderContentModifierHandle](capi-arkui-rendernodeutils-arkui-rendercontentmodifier8h.md) modifier | Target content modifier to which the property is to be attached. |
| [ArkUI_ColorPropertyHandle](capi-arkui-rendernodeutils-arkui-colorproperty8h.md) property | Color property. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_AttachFloatAnimatableProperty()

```c
int32_t OH_ArkUI_RenderNodeUtils_AttachFloatAnimatableProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_FloatAnimatablePropertyHandle property)
```

**Description**

Attaches an animatable float property to the target content modifier.<br> This API is used to set floating-point drawing parameters that change with the animation in the drawing callback.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachFloatAnimatableProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_FloatAnimatablePropertyHandle property)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachFloatAnimatableProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_FloatAnimatablePropertyHandle property)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderContentModifierHandle](capi-arkui-rendernodeutils-arkui-rendercontentmodifier8h.md) modifier | Target content modifier to which the property is to be attached. |
| [ArkUI_FloatAnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-floatanimatableproperty8h.md) property | Animatable float property. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_AttachVector2AnimatableProperty()

```c
int32_t OH_ArkUI_RenderNodeUtils_AttachVector2AnimatableProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_Vector2AnimatablePropertyHandle property)
```

**Description**

Attaches an animatable 2D vector property to the target content modifier.<br> This API is used to set drawing parameters such as 2D coordinates and offsets that change with the animation in the drawing callback.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachVector2AnimatableProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_Vector2AnimatablePropertyHandle property)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachVector2AnimatableProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_Vector2AnimatablePropertyHandle property)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderContentModifierHandle](capi-arkui-rendernodeutils-arkui-rendercontentmodifier8h.md) modifier | Target content modifier to which the property is to be attached. |
| [ArkUI_Vector2AnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-vector2animatableproperty8h.md) property | Animatable 2D vector property. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_AttachColorAnimatableProperty()

```c
int32_t OH_ArkUI_RenderNodeUtils_AttachColorAnimatableProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_ColorAnimatablePropertyHandle property)
```

**Description**

Attaches an animatable color property to the target content modifier.<br> This API is used to set color drawing parameters that change with the animation in the drawing callback.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachColorAnimatableProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_ColorAnimatablePropertyHandle property)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_AttachColorAnimatableProperty(ArkUI_RenderContentModifierHandle modifier, ArkUI_ColorAnimatablePropertyHandle property)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderContentModifierHandle](capi-arkui-rendernodeutils-arkui-rendercontentmodifier8h.md) modifier | Target content modifier to which the property is to be attached. |
| [ArkUI_ColorAnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-coloranimatableproperty8h.md) property | Animatable color property. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_CreateFloatProperty()

```c
ArkUI_FloatPropertyHandle OH_ArkUI_RenderNodeUtils_CreateFloatProperty(float value)
```

**Description**

Creates a float property.<br> After using the property, call [OH_ArkUI_RenderNodeUtils_DisposeFloatProperty](capi-native-render-h.md#oh_arkui_rendernodeutils_disposefloatproperty) to release it.

<!--Device-ArkUI_FloatPropertyHandle OH_ArkUI_RenderNodeUtils_CreateFloatProperty(float value)--><!--Device-ArkUI_FloatPropertyHandle OH_ArkUI_RenderNodeUtils_CreateFloatProperty(float value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| float value | Property value. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_FloatPropertyHandle](capi-arkui-rendernodeutils-arkui-floatproperty8h.md) | Float property. |

### OH_ArkUI_RenderNodeUtils_SetFloatPropertyValue()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetFloatPropertyValue(ArkUI_FloatPropertyHandle property, float value)
```

**Description**

Sets the value of the float property.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetFloatPropertyValue(ArkUI_FloatPropertyHandle property, float value)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetFloatPropertyValue(ArkUI_FloatPropertyHandle property, float value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_FloatPropertyHandle](capi-arkui-rendernodeutils-arkui-floatproperty8h.md) property | Float property. |
| float value | Property value. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_GetFloatPropertyValue()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetFloatPropertyValue(ArkUI_FloatPropertyHandle property, float* value)
```

**Description**

Obtains the value of the float property.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetFloatPropertyValue(ArkUI_FloatPropertyHandle property, float* value)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetFloatPropertyValue(ArkUI_FloatPropertyHandle property, float* value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_FloatPropertyHandle](capi-arkui-rendernodeutils-arkui-floatproperty8h.md) property | Float property. |
| float\* value | Pointer used to store the property value. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_DisposeFloatProperty()

```c
void OH_ArkUI_RenderNodeUtils_DisposeFloatProperty(ArkUI_FloatPropertyHandle property)
```

**Description**

Disposes of the float property.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeFloatProperty(ArkUI_FloatPropertyHandle property)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeFloatProperty(ArkUI_FloatPropertyHandle property)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_FloatPropertyHandle](capi-arkui-rendernodeutils-arkui-floatproperty8h.md) property | Float property. |

### OH_ArkUI_RenderNodeUtils_CreateVector2Property()

```c
ArkUI_Vector2PropertyHandle OH_ArkUI_RenderNodeUtils_CreateVector2Property(float x, float y)
```

**Description**

Creates a 2D vector property.<br> After using the property, call [OH_ArkUI_RenderNodeUtils_DisposeVector2Property](capi-native-render-h.md#oh_arkui_rendernodeutils_disposevector2property) to release it.

<!--Device-ArkUI_Vector2PropertyHandle OH_ArkUI_RenderNodeUtils_CreateVector2Property(float x, float y)--><!--Device-ArkUI_Vector2PropertyHandle OH_ArkUI_RenderNodeUtils_CreateVector2Property(float x, float y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| float x | X-coordinate of the property. |
| float y | Y-coordinate of the property. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_Vector2PropertyHandle](capi-arkui-rendernodeutils-arkui-vector2property8h.md) | 2D vector property. |

### OH_ArkUI_RenderNodeUtils_SetVector2PropertyValue()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetVector2PropertyValue(ArkUI_Vector2PropertyHandle property, float x, float y)
```

**Description**

Sets the value of the 2D vector property.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetVector2PropertyValue(ArkUI_Vector2PropertyHandle property, float x, float y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetVector2PropertyValue(ArkUI_Vector2PropertyHandle property, float x, float y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Vector2PropertyHandle](capi-arkui-rendernodeutils-arkui-vector2property8h.md) property | 2D vector property. |
| float x | X-coordinate of the property. |
| float y | Y-coordinate of the property. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_GetVector2PropertyValue()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetVector2PropertyValue(ArkUI_Vector2PropertyHandle property, float* x, float* y)
```

**Description**

Obtains the value of the 2D vector property.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetVector2PropertyValue(ArkUI_Vector2PropertyHandle property, float* x, float* y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetVector2PropertyValue(ArkUI_Vector2PropertyHandle property, float* x, float* y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Vector2PropertyHandle](capi-arkui-rendernodeutils-arkui-vector2property8h.md) property | 2D vector property. |
| float\* x | Pointer used to store the x-coordinate of the property. |
| float\* y | Pointer used to store the y-coordinate of the property. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_DisposeVector2Property()

```c
void OH_ArkUI_RenderNodeUtils_DisposeVector2Property(ArkUI_Vector2PropertyHandle property)
```

**Description**

Disposes of the 2D vector property.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeVector2Property(ArkUI_Vector2PropertyHandle property)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeVector2Property(ArkUI_Vector2PropertyHandle property)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Vector2PropertyHandle](capi-arkui-rendernodeutils-arkui-vector2property8h.md) property | 2D vector property. |

### OH_ArkUI_RenderNodeUtils_CreateColorProperty()

```c
ArkUI_ColorPropertyHandle OH_ArkUI_RenderNodeUtils_CreateColorProperty(uint32_t value)
```

**Description**

Creates a color property.<br> After using the property, call [OH_ArkUI_RenderNodeUtils_DisposeColorProperty](capi-native-render-h.md#oh_arkui_rendernodeutils_disposecolorproperty) to release it.

<!--Device-ArkUI_ColorPropertyHandle OH_ArkUI_RenderNodeUtils_CreateColorProperty(uint32_t value)--><!--Device-ArkUI_ColorPropertyHandle OH_ArkUI_RenderNodeUtils_CreateColorProperty(uint32_t value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t value | ARGB color value used to initialize the color property. The value is in the format of 0xAARRGGBB, where A, R, G, and B indicate the alpha, red, green, and blue channels, respectively. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ColorPropertyHandle](capi-arkui-rendernodeutils-arkui-colorproperty8h.md) | Color property. |

### OH_ArkUI_RenderNodeUtils_SetColorPropertyValue()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetColorPropertyValue(ArkUI_ColorPropertyHandle property, uint32_t value)
```

**Description**

Sets the value of the color property.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetColorPropertyValue(ArkUI_ColorPropertyHandle property, uint32_t value)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetColorPropertyValue(ArkUI_ColorPropertyHandle property, uint32_t value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ColorPropertyHandle](capi-arkui-rendernodeutils-arkui-colorproperty8h.md) property | Color property. |
| uint32_t value | ARGB color value to be set. The value is in the format of 0xAARRGGBB, where A, R, G, and B indicate the alpha, red, green, and blue channels, respectively. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_GetColorPropertyValue()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetColorPropertyValue(ArkUI_ColorPropertyHandle property, uint32_t* value)
```

**Description**

Obtains the value of the color property.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetColorPropertyValue(ArkUI_ColorPropertyHandle property, uint32_t* value)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetColorPropertyValue(ArkUI_ColorPropertyHandle property, uint32_t* value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ColorPropertyHandle](capi-arkui-rendernodeutils-arkui-colorproperty8h.md) property | Color property. |
| uint32_t\* value | Pointer used to receive the ARGB color value. The color value is in the format of 0xAARRGGBB, where A, R, G, and B indicate the alpha, red, green, and blue channels, respectively. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_DisposeColorProperty()

```c
void OH_ArkUI_RenderNodeUtils_DisposeColorProperty(ArkUI_ColorPropertyHandle property)
```

**Description**

Disposes of the color property.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeColorProperty(ArkUI_ColorPropertyHandle property)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeColorProperty(ArkUI_ColorPropertyHandle property)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ColorPropertyHandle](capi-arkui-rendernodeutils-arkui-colorproperty8h.md) property | Color property. |

### OH_ArkUI_RenderNodeUtils_CreateFloatAnimatableProperty()

```c
ArkUI_FloatAnimatablePropertyHandle OH_ArkUI_RenderNodeUtils_CreateFloatAnimatableProperty(float value)
```

**Description**

Creates an animatable float property.<br> This API is used to save the float drawing parameters that can change with the animation. After using the property, call [OH_ArkUI_RenderNodeUtils_DisposeFloatAnimatableProperty](capi-native-render-h.md#oh_arkui_rendernodeutils_disposefloatanimatableproperty) to release it.

<!--Device-ArkUI_FloatAnimatablePropertyHandle OH_ArkUI_RenderNodeUtils_CreateFloatAnimatableProperty(float value)--><!--Device-ArkUI_FloatAnimatablePropertyHandle OH_ArkUI_RenderNodeUtils_CreateFloatAnimatableProperty(float value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| float value | Property value. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_FloatAnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-floatanimatableproperty8h.md) | Animatable float property. |

### OH_ArkUI_RenderNodeUtils_SetFloatAnimatablePropertyValue()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetFloatAnimatablePropertyValue(ArkUI_FloatAnimatablePropertyHandle property, float value)
```

**Description**

Sets the value of the animatable float property.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetFloatAnimatablePropertyValue(ArkUI_FloatAnimatablePropertyHandle property, float value)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetFloatAnimatablePropertyValue(ArkUI_FloatAnimatablePropertyHandle property, float value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_FloatAnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-floatanimatableproperty8h.md) property | Animatable float property. |
| float value | Property value. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_GetFloatAnimatablePropertyValue()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetFloatAnimatablePropertyValue(ArkUI_FloatAnimatablePropertyHandle property, float* value)
```

**Description**

Obtains the value of the animatable float property.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetFloatAnimatablePropertyValue(ArkUI_FloatAnimatablePropertyHandle property, float* value)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetFloatAnimatablePropertyValue(ArkUI_FloatAnimatablePropertyHandle property, float* value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_FloatAnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-floatanimatableproperty8h.md) property | Animatable float property. |
| float\* value | Pointer used to store the property value. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_DisposeFloatAnimatableProperty()

```c
void OH_ArkUI_RenderNodeUtils_DisposeFloatAnimatableProperty(ArkUI_FloatAnimatablePropertyHandle property)
```

**Description**

Disposes of the animatable float property.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeFloatAnimatableProperty(ArkUI_FloatAnimatablePropertyHandle property)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeFloatAnimatableProperty(ArkUI_FloatAnimatablePropertyHandle property)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_FloatAnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-floatanimatableproperty8h.md) property | Animatable float property. |

### OH_ArkUI_RenderNodeUtils_CreateVector2AnimatableProperty()

```c
ArkUI_Vector2AnimatablePropertyHandle OH_ArkUI_RenderNodeUtils_CreateVector2AnimatableProperty(float x, float y)
```

**Description**

Creates an animatable 2D vector property.<br> This API is used to save the drawing parameters such as 2D coordinates and offsets that can change with animation. After using the property, call [OH_ArkUI_RenderNodeUtils_DisposeVector2AnimatableProperty](capi-native-render-h.md#oh_arkui_rendernodeutils_disposevector2animatableproperty) to release it.

<!--Device-ArkUI_Vector2AnimatablePropertyHandle OH_ArkUI_RenderNodeUtils_CreateVector2AnimatableProperty(float x, float y)--><!--Device-ArkUI_Vector2AnimatablePropertyHandle OH_ArkUI_RenderNodeUtils_CreateVector2AnimatableProperty(float x, float y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| float x | X-coordinate of the property. |
| float y | Y-coordinate of the property. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_Vector2AnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-vector2animatableproperty8h.md) | Animatable 2D vector property. |

### OH_ArkUI_RenderNodeUtils_SetVector2AnimatablePropertyValue()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetVector2AnimatablePropertyValue(ArkUI_Vector2AnimatablePropertyHandle property, float x, float y)
```

**Description**

Sets the value of the animatable 2D vector property.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetVector2AnimatablePropertyValue(ArkUI_Vector2AnimatablePropertyHandle property, float x, float y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetVector2AnimatablePropertyValue(ArkUI_Vector2AnimatablePropertyHandle property, float x, float y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Vector2AnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-vector2animatableproperty8h.md) property | Animatable 2D vector property. |
| float x | X-coordinate of the property. |
| float y | Y-coordinate of the property. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_GetVector2AnimatablePropertyValue()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetVector2AnimatablePropertyValue(ArkUI_Vector2AnimatablePropertyHandle property, float* x, float* y)
```

**Description**

Obtains the value of the animatable 2D vector property.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetVector2AnimatablePropertyValue(ArkUI_Vector2AnimatablePropertyHandle property, float* x, float* y)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetVector2AnimatablePropertyValue(ArkUI_Vector2AnimatablePropertyHandle property, float* x, float* y)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Vector2AnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-vector2animatableproperty8h.md) property | Animatable 2D vector property. |
| float\* x | Pointer used to store the x-coordinate of the property. |
| float\* y | Pointer used to store the y-coordinate of the property. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_DisposeVector2AnimatableProperty()

```c
void OH_ArkUI_RenderNodeUtils_DisposeVector2AnimatableProperty(ArkUI_Vector2AnimatablePropertyHandle property)
```

**Description**

Disposes of the animatable 2D vector property.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeVector2AnimatableProperty(ArkUI_Vector2AnimatablePropertyHandle property)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeVector2AnimatableProperty(ArkUI_Vector2AnimatablePropertyHandle property)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_Vector2AnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-vector2animatableproperty8h.md) property | Animatable 2D vector property. |

### OH_ArkUI_RenderNodeUtils_CreateColorAnimatableProperty()

```c
ArkUI_ColorAnimatablePropertyHandle OH_ArkUI_RenderNodeUtils_CreateColorAnimatableProperty(uint32_t value)
```

**Description**

Creates an animatable color property.<br> This API is used to save the color drawing parameters that can change with the animation. After using the property, call [OH_ArkUI_RenderNodeUtils_DisposeColorAnimatableProperty](capi-native-render-h.md#oh_arkui_rendernodeutils_disposecoloranimatableproperty) to release it.

<!--Device-ArkUI_ColorAnimatablePropertyHandle OH_ArkUI_RenderNodeUtils_CreateColorAnimatableProperty(uint32_t value)--><!--Device-ArkUI_ColorAnimatablePropertyHandle OH_ArkUI_RenderNodeUtils_CreateColorAnimatableProperty(uint32_t value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| uint32_t value | ARGB color value used to initialize the animatable color property. The value is in the format of 0xAARRGGBB, where A, R, G, and B indicate the alpha, red, green, and blue channels, respectively. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_ColorAnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-coloranimatableproperty8h.md) | Animatable color property. |

### OH_ArkUI_RenderNodeUtils_SetColorAnimatablePropertyValue()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetColorAnimatablePropertyValue(ArkUI_ColorAnimatablePropertyHandle property, uint32_t value)
```

**Description**

Sets the value of the animatable color property.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetColorAnimatablePropertyValue(ArkUI_ColorAnimatablePropertyHandle property, uint32_t value)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetColorAnimatablePropertyValue(ArkUI_ColorAnimatablePropertyHandle property, uint32_t value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ColorAnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-coloranimatableproperty8h.md) property | Animatable color property. |
| uint32_t value | ARGB color value to be set. The value is in the format of 0xAARRGGBB, where A, R, G, and B indicate the alpha, red, green, and blue channels, respectively. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_GetColorAnimatablePropertyValue()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetColorAnimatablePropertyValue(ArkUI_ColorAnimatablePropertyHandle property, uint32_t* value)
```

**Description**

Obtains the value of the animatable color property.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetColorAnimatablePropertyValue(ArkUI_ColorAnimatablePropertyHandle property, uint32_t* value)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetColorAnimatablePropertyValue(ArkUI_ColorAnimatablePropertyHandle property, uint32_t* value)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ColorAnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-coloranimatableproperty8h.md) property | Animatable color property. |
| uint32_t\* value | Pointer used to receive the ARGB color value. The color value is in the format of 0xAARRGGBB, where A, R, G, and B indicate the alpha, red, green, and blue channels, respectively. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_DisposeColorAnimatableProperty()

```c
void OH_ArkUI_RenderNodeUtils_DisposeColorAnimatableProperty(ArkUI_ColorAnimatablePropertyHandle property)
```

**Description**

Disposes of the animatable color property.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeColorAnimatableProperty(ArkUI_ColorAnimatablePropertyHandle property)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeColorAnimatableProperty(ArkUI_ColorAnimatablePropertyHandle property)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_ColorAnimatablePropertyHandle](capi-arkui-rendernodeutils-arkui-coloranimatableproperty8h.md) property | Animatable color property. |

### OH_ArkUI_RenderNodeUtils_SetContentModifierOnDraw()

```c
int32_t OH_ArkUI_RenderNodeUtils_SetContentModifierOnDraw(ArkUI_RenderContentModifierHandle modifier, void* userData, void (*callback)(ArkUI_DrawContext* context, void* userData))
```

**Description**

Sets the **onDraw** callback of the content modifier.<br> This callback is used to execute the custom drawing logic during the drawing phase of the content modifier.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetContentModifierOnDraw(ArkUI_RenderContentModifierHandle modifier, void* userData, void (*callback)(ArkUI_DrawContext* context, void* userData))--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_SetContentModifierOnDraw(ArkUI_RenderContentModifierHandle modifier, void* userData, void (*callback)(ArkUI_DrawContext* context, void* userData))-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderContentModifierHandle](capi-arkui-rendernodeutils-arkui-rendercontentmodifier8h.md) modifier | Target content modifier. |
| void\* userData | Pointer to the custom data to be passed to the callback. |
| void (\*callback)(ArkUI_DrawContext\* context, void\* userData) | Pointer to the callback for receiving drawing events. **context** indicates the drawing context, and **userData** indicates the custom data passed when this API is called. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_CreateRectShapeOption()

```c
ArkUI_RectShapeOption* OH_ArkUI_RenderNodeUtils_CreateRectShapeOption()
```

**Description**

Creates a rectangle shape option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRectShapeOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerectshapeoption) to release it.

<!--Device-ArkUI_RectShapeOption* OH_ArkUI_RenderNodeUtils_CreateRectShapeOption()--><!--Device-ArkUI_RectShapeOption* OH_ArkUI_RenderNodeUtils_CreateRectShapeOption()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RectShapeOption\*](capi-arkui-rendernodeutils-arkui-rectshape.md) | Pointer to the rectangle shape option. |

### OH_ArkUI_RenderNodeUtils_DisposeRectShapeOption()

```c
void OH_ArkUI_RenderNodeUtils_DisposeRectShapeOption(ArkUI_RectShapeOption* option)
```

**Description**

Disposes of the rectangle shape option.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeRectShapeOption(ArkUI_RectShapeOption* option)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeRectShapeOption(ArkUI_RectShapeOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RectShapeOption](capi-arkui-rendernodeutils-arkui-rectshape.md)\* option | Pointer to the rectangle shape option. |

### OH_ArkUI_RenderNodeUtils_SetRectShapeOptionEdgeValue()

```c
void OH_ArkUI_RenderNodeUtils_SetRectShapeOptionEdgeValue(ArkUI_RectShapeOption* option, float edgeValue, ArkUI_EdgeDirection direction)
```

**Description**

Sets the edge value for the rectangle shape option.<br> The left or top edge can be a negative value, indicating that the corresponding edge is on the left or above the node origin. When the shape is used for masking, the part that exceeds the node boundary is not displayed. When the shape is used for clipping and the content outside the node boundary needs to be displayed, you need to use [OH_ArkUI_RenderNodeUtils_SetDrawRegion](capi-native-render-h.md#oh_arkui_rendernodeutils_setdrawregion) to set the drawing area that covers the content.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetRectShapeOptionEdgeValue(ArkUI_RectShapeOption* option, float edgeValue, ArkUI_EdgeDirection direction)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetRectShapeOptionEdgeValue(ArkUI_RectShapeOption* option, float edgeValue, ArkUI_EdgeDirection direction)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RectShapeOption](capi-arkui-rendernodeutils-arkui-rectshape.md)\* option | Pointer to the rectangle shape option. |
| float edgeValue | Edge value of the rectangle shape option, in px. |
| [ArkUI_EdgeDirection](capi-native-type-h.md#arkui_edgedirection) direction | Edge direction to apply the value. |

### OH_ArkUI_RenderNodeUtils_CreateNodeBorderStyleOption()

```c
ArkUI_NodeBorderStyleOption* OH_ArkUI_RenderNodeUtils_CreateNodeBorderStyleOption()
```

**Description**

Creates a node border style option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeNodeBorderStyleOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposenodeborderstyleoption) to release it.

<!--Device-ArkUI_NodeBorderStyleOption* OH_ArkUI_RenderNodeUtils_CreateNodeBorderStyleOption()--><!--Device-ArkUI_NodeBorderStyleOption* OH_ArkUI_RenderNodeUtils_CreateNodeBorderStyleOption()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_NodeBorderStyleOption\*](capi-arkui-rendernodeutils-arkui-nodeborderstyle.md) | Pointer to the node border style option. |

### OH_ArkUI_RenderNodeUtils_DisposeNodeBorderStyleOption()

```c
void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderStyleOption(ArkUI_NodeBorderStyleOption* option)
```

**Description**

Disposes of the node border style option.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderStyleOption(ArkUI_NodeBorderStyleOption* option)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderStyleOption(ArkUI_NodeBorderStyleOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_NodeBorderStyleOption](capi-arkui-rendernodeutils-arkui-nodeborderstyle.md)\* option | Pointer to the node border style option. |

### OH_ArkUI_RenderNodeUtils_SetNodeBorderStyleOptionEdgeStyle()

```c
void OH_ArkUI_RenderNodeUtils_SetNodeBorderStyleOptionEdgeStyle(ArkUI_NodeBorderStyleOption* option, ArkUI_BorderStyle edgeStyle, ArkUI_EdgeDirection direction)
```

**Description**

Sets the edge style of the node border.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetNodeBorderStyleOptionEdgeStyle(ArkUI_NodeBorderStyleOption* option, ArkUI_BorderStyle edgeStyle, ArkUI_EdgeDirection direction)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetNodeBorderStyleOptionEdgeStyle(ArkUI_NodeBorderStyleOption* option, ArkUI_BorderStyle edgeStyle, ArkUI_EdgeDirection direction)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_NodeBorderStyleOption](capi-arkui-rendernodeutils-arkui-nodeborderstyle.md)\* option | Pointer to the node border style option. |
| [ArkUI_BorderStyle](capi-native-type-h.md#arkui_borderstyle) edgeStyle | Edge style of the node border. |
| [ArkUI_EdgeDirection](capi-native-type-h.md#arkui_edgedirection) direction | Edge direction. |

### OH_ArkUI_RenderNodeUtils_CreateNodeBorderWidthOption()

```c
ArkUI_NodeBorderWidthOption* OH_ArkUI_RenderNodeUtils_CreateNodeBorderWidthOption()
```

**Description**

Creates a node border width option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeNodeBorderWidthOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposenodeborderwidthoption) to release it.

<!--Device-ArkUI_NodeBorderWidthOption* OH_ArkUI_RenderNodeUtils_CreateNodeBorderWidthOption()--><!--Device-ArkUI_NodeBorderWidthOption* OH_ArkUI_RenderNodeUtils_CreateNodeBorderWidthOption()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_NodeBorderWidthOption\*](capi-arkui-rendernodeutils-arkui-nodeborderwidth.md) | Pointer to the node border width option. |

### OH_ArkUI_RenderNodeUtils_DisposeNodeBorderWidthOption()

```c
void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderWidthOption(ArkUI_NodeBorderWidthOption* option)
```

**Description**

Disposes of the node border width option.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderWidthOption(ArkUI_NodeBorderWidthOption* option)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderWidthOption(ArkUI_NodeBorderWidthOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_NodeBorderWidthOption](capi-arkui-rendernodeutils-arkui-nodeborderwidth.md)\* option | Pointer to the node border width option. |

### OH_ArkUI_RenderNodeUtils_SetNodeBorderWidthOptionEdgeWidth()

```c
void OH_ArkUI_RenderNodeUtils_SetNodeBorderWidthOptionEdgeWidth(ArkUI_NodeBorderWidthOption* option, float edgeWidth, ArkUI_EdgeDirection direction)
```

**Description**

Sets the edge width of the node border.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetNodeBorderWidthOptionEdgeWidth(ArkUI_NodeBorderWidthOption* option, float edgeWidth, ArkUI_EdgeDirection direction)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetNodeBorderWidthOptionEdgeWidth(ArkUI_NodeBorderWidthOption* option, float edgeWidth, ArkUI_EdgeDirection direction)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_NodeBorderWidthOption](capi-arkui-rendernodeutils-arkui-nodeborderwidth.md)\* option | Pointer to the node border width option. |
| float edgeWidth | Edge width of the node border, in px. The value range is [0, +∞). If a negative value is passed, the width of the corresponding edge remains unchanged. |
| [ArkUI_EdgeDirection](capi-native-type-h.md#arkui_edgedirection) direction | Edge direction. |

### OH_ArkUI_RenderNodeUtils_CreateNodeBorderColorOption()

```c
ArkUI_NodeBorderColorOption* OH_ArkUI_RenderNodeUtils_CreateNodeBorderColorOption()
```

**Description**

Creates a node border color option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeNodeBorderColorOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposenodebordercoloroption) to release it.

<!--Device-ArkUI_NodeBorderColorOption* OH_ArkUI_RenderNodeUtils_CreateNodeBorderColorOption()--><!--Device-ArkUI_NodeBorderColorOption* OH_ArkUI_RenderNodeUtils_CreateNodeBorderColorOption()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_NodeBorderColorOption\*](capi-arkui-rendernodeutils-arkui-nodebordercolor.md) | Pointer to the node border color option. |

### OH_ArkUI_RenderNodeUtils_DisposeNodeBorderColorOption()

```c
void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderColorOption(ArkUI_NodeBorderColorOption* option)
```

**Description**

Disposes of the node border color option.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderColorOption(ArkUI_NodeBorderColorOption* option)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderColorOption(ArkUI_NodeBorderColorOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_NodeBorderColorOption](capi-arkui-rendernodeutils-arkui-nodebordercolor.md)\* option | Pointer to the node border color option. |

### OH_ArkUI_RenderNodeUtils_SetNodeBorderColorOptionEdgeColor()

```c
void OH_ArkUI_RenderNodeUtils_SetNodeBorderColorOptionEdgeColor(ArkUI_NodeBorderColorOption* option, uint32_t edgeColor, ArkUI_EdgeDirection direction)
```

**Description**

Sets the edge color of the node border.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetNodeBorderColorOptionEdgeColor(ArkUI_NodeBorderColorOption* option, uint32_t edgeColor, ArkUI_EdgeDirection direction)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetNodeBorderColorOptionEdgeColor(ArkUI_NodeBorderColorOption* option, uint32_t edgeColor, ArkUI_EdgeDirection direction)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_NodeBorderColorOption](capi-arkui-rendernodeutils-arkui-nodebordercolor.md)\* option | Pointer to the node border color option. |
| uint32_t edgeColor | Edge color of the node border, in 0xAARRGGBB format, where A, R, G, and B indicate the alpha, red, green, and blue channels, respectively. |
| [ArkUI_EdgeDirection](capi-native-type-h.md#arkui_edgedirection) direction | Edge direction. |

### OH_ArkUI_RenderNodeUtils_CreateNodeBorderRadiusOption()

```c
ArkUI_NodeBorderRadiusOption* OH_ArkUI_RenderNodeUtils_CreateNodeBorderRadiusOption()
```

**Description**

Creates a node border radius option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeNodeBorderRadiusOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposenodeborderradiusoption) to release it.

<!--Device-ArkUI_NodeBorderRadiusOption* OH_ArkUI_RenderNodeUtils_CreateNodeBorderRadiusOption()--><!--Device-ArkUI_NodeBorderRadiusOption* OH_ArkUI_RenderNodeUtils_CreateNodeBorderRadiusOption()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_NodeBorderRadiusOption\*](capi-arkui-rendernodeutils-arkui-nodeborderradius.md) | Pointer to the node border radius option. |

### OH_ArkUI_RenderNodeUtils_DisposeNodeBorderRadiusOption()

```c
void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderRadiusOption(ArkUI_NodeBorderRadiusOption* option)
```

**Description**

Disposes of the node border radius option.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderRadiusOption(ArkUI_NodeBorderRadiusOption* option)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeNodeBorderRadiusOption(ArkUI_NodeBorderRadiusOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_NodeBorderRadiusOption](capi-arkui-rendernodeutils-arkui-nodeborderradius.md)\* option | Pointer to the node border radius option. |

### OH_ArkUI_RenderNodeUtils_SetNodeBorderRadiusOptionCornerRadius()

```c
void OH_ArkUI_RenderNodeUtils_SetNodeBorderRadiusOptionCornerRadius(ArkUI_NodeBorderRadiusOption* option, uint32_t cornerRadius, ArkUI_CornerDirection direction)
```

**Description**

Sets the border radius of a specified corner of a node.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetNodeBorderRadiusOptionCornerRadius(ArkUI_NodeBorderRadiusOption* option, uint32_t cornerRadius, ArkUI_CornerDirection direction)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetNodeBorderRadiusOptionCornerRadius(ArkUI_NodeBorderRadiusOption* option, uint32_t cornerRadius, ArkUI_CornerDirection direction)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_NodeBorderRadiusOption](capi-arkui-rendernodeutils-arkui-nodeborderradius.md)\* option | Pointer to the node border radius option. |
| uint32_t cornerRadius | Border radius of a specified corner of a node, in px. The value is a non-negative integer. |
| [ArkUI_CornerDirection](capi-native-type-h.md#arkui_cornerdirection) direction | Direction of the target corner. |

### OH_ArkUI_RenderNodeUtils_CreateCircleShapeOption()

```c
ArkUI_CircleShapeOption* OH_ArkUI_RenderNodeUtils_CreateCircleShapeOption()
```

**Description**

Creates a circle shape option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeCircleShapeOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposecircleshapeoption) to release it.

<!--Device-ArkUI_CircleShapeOption* OH_ArkUI_RenderNodeUtils_CreateCircleShapeOption()--><!--Device-ArkUI_CircleShapeOption* OH_ArkUI_RenderNodeUtils_CreateCircleShapeOption()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_CircleShapeOption\*](capi-arkui-rendernodeutils-arkui-circleshape.md) | Pointer to the circle shape option. |

### OH_ArkUI_RenderNodeUtils_DisposeCircleShapeOption()

```c
void OH_ArkUI_RenderNodeUtils_DisposeCircleShapeOption(ArkUI_CircleShapeOption* option)
```

**Description**

Disposes of the circle shape option.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeCircleShapeOption(ArkUI_CircleShapeOption* option)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeCircleShapeOption(ArkUI_CircleShapeOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_CircleShapeOption](capi-arkui-rendernodeutils-arkui-circleshape.md)\* option | Pointer to the circle shape option. |

### OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionCenterX()

```c
void OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionCenterX(ArkUI_CircleShapeOption* option, float centerX)
```

**Description**

Sets the X-coordinate of the center for the circle shape option.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionCenterX(ArkUI_CircleShapeOption* option, float centerX)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionCenterX(ArkUI_CircleShapeOption* option, float centerX)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_CircleShapeOption](capi-arkui-rendernodeutils-arkui-circleshape.md)\* option | Pointer to the circle shape option. |
| float centerX | X-coordinate of the center, in px. |

### OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionCenterY()

```c
void OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionCenterY(ArkUI_CircleShapeOption* option, float centerY)
```

**Description**

Sets the Y-coordinate of the center for the circle shape option.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionCenterY(ArkUI_CircleShapeOption* option, float centerY)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionCenterY(ArkUI_CircleShapeOption* option, float centerY)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_CircleShapeOption](capi-arkui-rendernodeutils-arkui-circleshape.md)\* option | Pointer to the circle shape option. |
| float centerY | Y-coordinate of the center, in px. |

### OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionRadius()

```c
void OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionRadius(ArkUI_CircleShapeOption* option, float radius)
```

**Description**

Sets the radius value for the circle shape option.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionRadius(ArkUI_CircleShapeOption* option, float radius)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetCircleShapeOptionRadius(ArkUI_CircleShapeOption* option, float radius)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_CircleShapeOption](capi-arkui-rendernodeutils-arkui-circleshape.md)\* option | Pointer to the circle shape option. |
| float radius | Radius, in pixels. |

### OH_ArkUI_RenderNodeUtils_CreateRoundRectShapeOption()

```c
ArkUI_RoundRectShapeOption* OH_ArkUI_RenderNodeUtils_CreateRoundRectShapeOption()
```

**Description**

Creates a rounded rectangle shape option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRoundRectShapeOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposeroundrectshapeoption) to release it.

<!--Device-ArkUI_RoundRectShapeOption* OH_ArkUI_RenderNodeUtils_CreateRoundRectShapeOption()--><!--Device-ArkUI_RoundRectShapeOption* OH_ArkUI_RenderNodeUtils_CreateRoundRectShapeOption()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RoundRectShapeOption\*](capi-arkui-rendernodeutils-arkui-roundrectshape.md) | Pointer to the rounded rectangle shape option. |

### OH_ArkUI_RenderNodeUtils_DisposeRoundRectShapeOption()

```c
void OH_ArkUI_RenderNodeUtils_DisposeRoundRectShapeOption(ArkUI_RoundRectShapeOption* option)
```

**Description**

Disposes of the rounded rectangle shape option.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeRoundRectShapeOption(ArkUI_RoundRectShapeOption* option)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeRoundRectShapeOption(ArkUI_RoundRectShapeOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RoundRectShapeOption](capi-arkui-rendernodeutils-arkui-roundrectshape.md)\* option | Pointer to the rounded rectangle shape option. |

### OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionEdgeValue()

```c
void OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionEdgeValue(ArkUI_RoundRectShapeOption* option, float edgeValue, ArkUI_EdgeDirection direction)
```

**Description**

Sets the edge value for the rounded rectangle shape option.<br> The left or top edge can be a negative value, indicating that the corresponding edge is on the left or above the node origin. When the shape is used for masking, the part that exceeds the node boundary is not displayed. When the shape is used for clipping and the content outside the node boundary needs to be displayed, you need to use [OH_ArkUI_RenderNodeUtils_SetDrawRegion](capi-native-render-h.md#oh_arkui_rendernodeutils_setdrawregion) to set the drawing area that covers the content.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionEdgeValue(ArkUI_RoundRectShapeOption* option, float edgeValue, ArkUI_EdgeDirection direction)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionEdgeValue(ArkUI_RoundRectShapeOption* option, float edgeValue, ArkUI_EdgeDirection direction)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RoundRectShapeOption](capi-arkui-rendernodeutils-arkui-roundrectshape.md)\* option | Pointer to the rounded rectangle shape option. |
| float edgeValue | Edge value of the rounded rectangle shape option, in px. |
| [ArkUI_EdgeDirection](capi-native-type-h.md#arkui_edgedirection) direction | Edge direction to apply the value. |

### OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionCornerXY()

```c
void OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionCornerXY(ArkUI_RoundRectShapeOption* option, float x, float y, ArkUI_CornerDirection direction)
```

**Description**

Sets the corner radius for the X and Y axes of a specified corner.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionCornerXY(ArkUI_RoundRectShapeOption* option, float x, float y, ArkUI_CornerDirection direction)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionCornerXY(ArkUI_RoundRectShapeOption* option, float x, float y, ArkUI_CornerDirection direction)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RoundRectShapeOption](capi-arkui-rendernodeutils-arkui-roundrectshape.md)\* option | Pointer to the rounded rectangle shape option. |
| float x | Corner radius of the X axis of the specified corner, in px. |
| float y | Corner radius of the Y axis of the specified corner, in px. |
| [ArkUI_CornerDirection](capi-native-type-h.md#arkui_cornerdirection) direction | Direction of the target corner. |

### OH_ArkUI_RenderNodeUtils_CreateCommandPathOption()

```c
ArkUI_CommandPathOption* OH_ArkUI_RenderNodeUtils_CreateCommandPathOption()
```

**Description**

Creates a custom drawing path option.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeCommandPathOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposecommandpathoption) to release it.

<!--Device-ArkUI_CommandPathOption* OH_ArkUI_RenderNodeUtils_CreateCommandPathOption()--><!--Device-ArkUI_CommandPathOption* OH_ArkUI_RenderNodeUtils_CreateCommandPathOption()-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_CommandPathOption\*](capi-arkui-rendernodeutils-arkui-commandpath.md) | Pointer to the custom drawing path option. |

### OH_ArkUI_RenderNodeUtils_DisposeCommandPathOption()

```c
void OH_ArkUI_RenderNodeUtils_DisposeCommandPathOption(ArkUI_CommandPathOption* option)
```

**Description**

Disposes of the custom drawing path option.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeCommandPathOption(ArkUI_CommandPathOption* option)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeCommandPathOption(ArkUI_CommandPathOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_CommandPathOption](capi-arkui-rendernodeutils-arkui-commandpath.md)\* option | Pointer to the custom drawing path option. |

### OH_ArkUI_RenderNodeUtils_SetCommandPathOptionCommands()

```c
void OH_ArkUI_RenderNodeUtils_SetCommandPathOptionCommands(ArkUI_CommandPathOption* option, char* commands)
```

**Description**

Sets the command values for the custom drawing path option.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetCommandPathOptionCommands(ArkUI_CommandPathOption* option, char* commands)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetCommandPathOptionCommands(ArkUI_CommandPathOption* option, char* commands)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_CommandPathOption](capi-arkui-rendernodeutils-arkui-commandpath.md)\* option | Pointer to the custom drawing path option. |
| char\* commands | Command values. The input parameter format is the \<path> shape label in Basic Shapes of SVG. |

### OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromRectShape()

```c
ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromRectShape(ArkUI_RectShapeOption* shape)
```

**Description**

Creates a mask from a rectangle shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodemaskoption) to release it.

<!--Device-ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromRectShape(ArkUI_RectShapeOption* shape)--><!--Device-ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromRectShape(ArkUI_RectShapeOption* shape)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RectShapeOption](capi-arkui-rendernodeutils-arkui-rectshape.md)\* shape | Pointer to the rectangle shape option. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RenderNodeMaskOption\*](capi-arkui-rendernodeutils-arkui-rendernodemaskoption.md) | Pointer to the render node mask. |

### OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromRoundRectShape()

```c
ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromRoundRectShape(ArkUI_RoundRectShapeOption* shape)
```

**Description**

Creates a mask from a rounded rectangle shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodemaskoption) to release it.

<!--Device-ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromRoundRectShape(ArkUI_RoundRectShapeOption* shape)--><!--Device-ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromRoundRectShape(ArkUI_RoundRectShapeOption* shape)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RoundRectShapeOption](capi-arkui-rendernodeutils-arkui-roundrectshape.md)\* shape | Pointer to the rounded rectangle shape option. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RenderNodeMaskOption\*](capi-arkui-rendernodeutils-arkui-rendernodemaskoption.md) | Pointer to the render node mask. |

### OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromCircleShape()

```c
ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromCircleShape(ArkUI_CircleShapeOption* shape)
```

**Description**

Creates a mask from a circle shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodemaskoption) to release it.

<!--Device-ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromCircleShape(ArkUI_CircleShapeOption* shape)--><!--Device-ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromCircleShape(ArkUI_CircleShapeOption* shape)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_CircleShapeOption](capi-arkui-rendernodeutils-arkui-circleshape.md)\* shape | Pointer to the circle shape option. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RenderNodeMaskOption\*](capi-arkui-rendernodeutils-arkui-rendernodemaskoption.md) | Pointer to the render node mask. |

### OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromOvalShape()

```c
ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromOvalShape(ArkUI_RectShapeOption* shape)
```

**Description**

Creates a mask from an oval shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodemaskoption) to release it.

<!--Device-ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromOvalShape(ArkUI_RectShapeOption* shape)--><!--Device-ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromOvalShape(ArkUI_RectShapeOption* shape)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RectShapeOption](capi-arkui-rendernodeutils-arkui-rectshape.md)\* shape | Pointer to the oval shape option. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RenderNodeMaskOption\*](capi-arkui-rendernodeutils-arkui-rendernodemaskoption.md) | Pointer to the render node mask. |

### OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromCommandPath()

```c
ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromCommandPath(ArkUI_CommandPathOption* path)
```

**Description**

Creates a mask from a custom drawing path.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodemaskoption) to release it.

<!--Device-ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromCommandPath(ArkUI_CommandPathOption* path)--><!--Device-ArkUI_RenderNodeMaskOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeMaskOptionFromCommandPath(ArkUI_CommandPathOption* path)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_CommandPathOption](capi-arkui-rendernodeutils-arkui-commandpath.md)\* path | Pointer to the custom drawing path option. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RenderNodeMaskOption\*](capi-arkui-rendernodeutils-arkui-rendernodemaskoption.md) | Pointer to the render node mask. |

### OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption()

```c
void OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption(ArkUI_RenderNodeMaskOption* option)
```

**Description**

Disposes of the render node mask option.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption(ArkUI_RenderNodeMaskOption* option)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeRenderNodeMaskOption(ArkUI_RenderNodeMaskOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeMaskOption](capi-arkui-rendernodeutils-arkui-rendernodemaskoption.md)\* option | Pointer to the render node mask. |

### OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionFillColor()

```c
void OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionFillColor(ArkUI_RenderNodeMaskOption* mask, uint32_t fillColor)
```

**Description**

Sets the fill color for the render node mask option.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionFillColor(ArkUI_RenderNodeMaskOption* mask, uint32_t fillColor)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionFillColor(ArkUI_RenderNodeMaskOption* mask, uint32_t fillColor)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeMaskOption](capi-arkui-rendernodeutils-arkui-rendernodemaskoption.md)\* mask | Pointer to the render node mask. |
| uint32_t fillColor | Fill color of the mask, in 0xAARRGGBB format, where A, R, G, and B indicate the alpha, red, green, and blue channels, respectively. |

### OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionStrokeColor()

```c
void OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionStrokeColor(ArkUI_RenderNodeMaskOption* mask, uint32_t strokeColor)
```

**Description**

Sets the stroke color for the render node mask option.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionStrokeColor(ArkUI_RenderNodeMaskOption* mask, uint32_t strokeColor)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionStrokeColor(ArkUI_RenderNodeMaskOption* mask, uint32_t strokeColor)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeMaskOption](capi-arkui-rendernodeutils-arkui-rendernodemaskoption.md)\* mask | Pointer to the render node mask. |
| uint32_t strokeColor | Stroke color of the mask, in 0xAARRGGBB format, where A, R, G, and B indicate the alpha, red, green, and blue channels, respectively. |

### OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionStrokeWidth()

```c
void OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionStrokeWidth(ArkUI_RenderNodeMaskOption* mask, float strokeWidth)
```

**Description**

Sets the stroke width for the render node mask option.<br> Drawing with the corresponding width is performed centered on the border path.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionStrokeWidth(ArkUI_RenderNodeMaskOption* mask, float strokeWidth)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetRenderNodeMaskOptionStrokeWidth(ArkUI_RenderNodeMaskOption* mask, float strokeWidth)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeMaskOption](capi-arkui-rendernodeutils-arkui-rendernodemaskoption.md)\* mask | Pointer to the render node mask. |
| float strokeWidth | Stroke width of the mask, in px. If the value is greater than 0, the stroke is drawn based on the specified width. If the value is 0 or a negative number, the stroke is drawn as a thin line with a width of 1 px on the device. |

### OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromRectShape()

```c
ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromRectShape(ArkUI_RectShapeOption* shape)
```

**Description**

Creates a render node clip option from a rectangle shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodeclipoption) to release it.

<!--Device-ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromRectShape(ArkUI_RectShapeOption* shape)--><!--Device-ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromRectShape(ArkUI_RectShapeOption* shape)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RectShapeOption](capi-arkui-rendernodeutils-arkui-rectshape.md)\* shape | Pointer to the rectangle shape option. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RenderNodeClipOption\*](capi-arkui-rendernodeutils-arkui-rendernodeclipoption.md) | Pointer to the render node clip. |

### OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromRoundRectShape()

```c
ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromRoundRectShape(ArkUI_RoundRectShapeOption* shape)
```

**Description**

Creates a render node clip option from a rounded rectangle shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodeclipoption) to release it.

<!--Device-ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromRoundRectShape(ArkUI_RoundRectShapeOption* shape)--><!--Device-ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromRoundRectShape(ArkUI_RoundRectShapeOption* shape)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RoundRectShapeOption](capi-arkui-rendernodeutils-arkui-roundrectshape.md)\* shape | Pointer to the rounded rectangle shape option. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RenderNodeClipOption\*](capi-arkui-rendernodeutils-arkui-rendernodeclipoption.md) | Pointer to the render node clip. |

### OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromCircleShape()

```c
ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromCircleShape(ArkUI_CircleShapeOption* shape)
```

**Description**

Creates a render node clip option from a circle shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodeclipoption) to release it.

<!--Device-ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromCircleShape(ArkUI_CircleShapeOption* shape)--><!--Device-ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromCircleShape(ArkUI_CircleShapeOption* shape)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_CircleShapeOption](capi-arkui-rendernodeutils-arkui-circleshape.md)\* shape | Pointer to the circle shape option. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RenderNodeClipOption\*](capi-arkui-rendernodeutils-arkui-rendernodeclipoption.md) | Pointer to the render node clip. |

### OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromOvalShape()

```c
ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromOvalShape(ArkUI_RectShapeOption* shape)
```

**Description**

Creates a render node clip option from an oval shape.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodeclipoption) to release it.

<!--Device-ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromOvalShape(ArkUI_RectShapeOption* shape)--><!--Device-ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromOvalShape(ArkUI_RectShapeOption* shape)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RectShapeOption](capi-arkui-rendernodeutils-arkui-rectshape.md)\* shape | Pointer to the oval shape option. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RenderNodeClipOption\*](capi-arkui-rendernodeutils-arkui-rendernodeclipoption.md) | Pointer to the render node clip. |

### OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromCommandPath()

```c
ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromCommandPath(ArkUI_CommandPathOption* path)
```

**Description**

Creates a render node clip option from a custom drawing path.<br> After using the option, call [OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption](capi-native-render-h.md#oh_arkui_rendernodeutils_disposerendernodeclipoption) to release it.

<!--Device-ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromCommandPath(ArkUI_CommandPathOption* path)--><!--Device-ArkUI_RenderNodeClipOption* OH_ArkUI_RenderNodeUtils_CreateRenderNodeClipOptionFromCommandPath(ArkUI_CommandPathOption* path)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_CommandPathOption](capi-arkui-rendernodeutils-arkui-commandpath.md)\* path | Pointer to the custom drawing path option. |

**Returns**:

| Type | Description |
| -- | -- |
| [ArkUI_RenderNodeClipOption\*](capi-arkui-rendernodeutils-arkui-rendernodeclipoption.md) | Pointer to the render node clip. |

### OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption()

```c
void OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption(ArkUI_RenderNodeClipOption* option)
```

**Description**

Disposes of the render node clip option.

<!--Device-void OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption(ArkUI_RenderNodeClipOption* option)--><!--Device-void OH_ArkUI_RenderNodeUtils_DisposeRenderNodeClipOption(ArkUI_RenderNodeClipOption* option)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 20

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RenderNodeClipOption](capi-arkui-rendernodeutils-arkui-rendernodeclipoption.md)\* option | Pointer to the render node clip. |

### OH_ArkUI_RenderNodeUtils_GetRenderNode()

```c
int32_t OH_ArkUI_RenderNodeUtils_GetRenderNode(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle* renderNode)
```

**Description**

Obtains the RenderNode of the target node that has been accepted as a child node. If a RenderNode is obtained through this API, when the [disposeNode](capi-arkui-nativemodule-arkui-nativenodeapi-1.md#disposenode) API of [ArkUI_NativeNodeAPI_1](capi-arkui-nativemodule-arkui-nativenodeapi-1.md) is invoked to destroy the FrameNode, the [OH_ArkUI_RenderNodeUtils_DisposeNode](capi-native-render-h.md#oh_arkui_rendernodeutils_disposenode) API needs to be invoked additionally to release the RenderNode.

<!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetRenderNode(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle* renderNode)--><!--Device-int32_t OH_ArkUI_RenderNodeUtils_GetRenderNode(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle* renderNode)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 22

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_NodeHandle node | Pointer to **ArkUI_NodeHandle**, which specifies the target node. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md)\* renderNode | Pointer to **ArkUI_RenderNodeHandle**, which specifies the RenderNode of the target node. |

**Returns**:

| Type | Description |
| -- | -- |
| int32_t | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_RENDER_NOT_ADOPTED_NODE](capi-error-code-h.md#arkui_errorcode) if this node is not accepted as a child node. |

### OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionValue()

```c
void OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionValue(ArkUI_RoundRectShapeOption* option, float x, float y, float width, float height)
```

**Description**

Sets the border range for a rounded rectangle shape option.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionValue(ArkUI_RoundRectShapeOption* option, float x, float y, float width, float height)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetRoundRectShapeOptionValue(ArkUI_RoundRectShapeOption* option, float x, float y, float width, float height)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RoundRectShapeOption](capi-arkui-rendernodeutils-arkui-roundrectshape.md)\* option | Pointer to the rounded rectangle shape option to be configured. |
| float x | X coordinate of the upper left corner of the rectangle, which is used to determine the position of the left boundary. |
| float y | Y coordinate of the upper left corner of the rectangle, which is used to determine the position of the upper boundary. |
| float width | Width of the rectangle, which indicates the horizontal span starting from the X coordinate and is used to determine the position of the right boundary. That is, the X coordinate of the lower right corner of the rectangle is equal to **x** + **width**. |
| float height | Height of the rectangle, which indicates the vertical span starting from the Y coordinate and is used to determine the position of the bottom boundary. That is, the Y coordinate of the lower right corner of the rectangle is equal to **y** + **height**. |

### OH_ArkUI_RenderNodeUtils_SetRectShapeOptionValue()

```c
void OH_ArkUI_RenderNodeUtils_SetRectShapeOptionValue(ArkUI_RectShapeOption* option, float x, float y, float width, float height)
```

**Description**

Sets the border range for a rectangle shape option.

<!--Device-void OH_ArkUI_RenderNodeUtils_SetRectShapeOptionValue(ArkUI_RectShapeOption* option, float x, float y, float width, float height)--><!--Device-void OH_ArkUI_RenderNodeUtils_SetRectShapeOptionValue(ArkUI_RectShapeOption* option, float x, float y, float width, float height)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| [ArkUI_RectShapeOption](capi-arkui-rendernodeutils-arkui-rectshape.md)\* option | Pointer to the rectangle shape option to be configured. |
| float x | X coordinate of the upper left corner of the rectangle, which is used to determine the position of the left boundary. |
| float y | Y coordinate of the upper left corner of the rectangle, which is used to determine the position of the upper boundary. |
| float width | Width of the rectangle, which indicates the horizontal span starting from the X coordinate and is used to determine the position of the right boundary. That is, the X coordinate of the lower right corner of the rectangle is equal to **x** + **width**. |
| float height | Height of the rectangle, which indicates the vertical span starting from the Y coordinate and is used to determine the position of the bottom boundary. That is, the Y coordinate of the lower right corner of the rectangle is equal to **y** + **height**. |

### OH_ArkUI_RenderNodeUtils_InsertRenderNodeAt()

```c
ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_InsertRenderNodeAt(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle child, int32_t position)
```

**Description**

Inserts a child render node at a specified position under a parent custom node.<br> By default, the [OH_ARKUI_NODE_MOUNT_POLICY_SINGLE_IF_RENDER_NODE](capi-native-type-h.md#oh_arkui_nodemountpolicy) mount policy is used. The child render node to be inserted must be the only child node of the parent element. You can use [OH_ArkUI_NativeModule_SetChildMountPolicy](capi-native-node-h.md#oh_arkui_nativemodule_setchildmountpolicy) to set the mount policy to **OH_ARKUI_NODE_MOUNT_POLICY_MIXED** to mount multiple child nodes.

<!--Device-ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_InsertRenderNodeAt(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle child, int32_t position)--><!--Device-ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_InsertRenderNodeAt(ArkUI_NodeHandle node, ArkUI_RenderNodeHandle child, int32_t position)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_NodeHandle node | Target parent node. Only the **ARKUI_NODE_CUSTOM** type in [ArkUI_NodeType](capi-native-node-h.md#arkui_nodetype) is supported. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md) child | Child render node to be inserted. |
| int32_t position | Index of the child render node to be inserted. The value range is [0, Number of current child nodes]. If the value is equal to the number of current child nodes, the operation is equivalent to adding a child render node. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. <br>Returns [ARKUI_ERROR_CODE_NOT_CUSTOM_NODE](capi-error-code-h.md#arkui_errorcode) if the target node is not a custom node. <br>Returns [ARKUI_ERROR_CODE_CHILD_EXISTED](capi-error-code-h.md#arkui_errorcode) if the parent node already has a child node when a non-**OH_ARKUI_NODE_MOUNT_POLICY_MIXED** mount policy is used. <br>Returns [ARKUI_ERROR_CODE_RENDER_PARENT_EXISTED](capi-error-code-h.md#arkui_errorcode) if the target render node has a parent node. <br>Returns [ARKUI_ERROR_CODE_RENDER_HAS_INVALID_FRAME_NODE](capi-error-code-h.md#arkui_errorcode) if the current render node originates from a **FrameNode** that has been either detached as a child node or destroyed. |

### OH_ArkUI_RenderNodeUtils_GetRenderNodeChildrenCount()

```c
ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_GetRenderNodeChildrenCount(ArkUI_NodeHandle node, int32_t* count)
```

**Description**

Obtains the number of all child nodes of a parent custom node in the mixed mount order.<br> The count includes both common nodes and render nodes. The parent node must be of the **ARKUI_NODE_CUSTOM** type and the **OH_ARKUI_NODE_MOUNT_POLICY_MIXED** policy must have been set using [OH_ArkUI_NativeModule_SetChildMountPolicy](capi-native-node-h.md#oh_arkui_nativemodule_setchildmountpolicy). Otherwise, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned.

<!--Device-ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_GetRenderNodeChildrenCount(ArkUI_NodeHandle node, int32_t* count)--><!--Device-ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_GetRenderNodeChildrenCount(ArkUI_NodeHandle node, int32_t* count)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_NodeHandle node | Parent node to be queried. |
| int32_t\* count | Pointer used to receive the number of child nodes. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |

### OH_ArkUI_RenderNodeUtils_GetRenderNodeAt()

```c
ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_GetRenderNodeAt(ArkUI_NodeHandle node, int32_t position, ArkUI_RenderNodeHandle* child)
```

**Description**

Obtains the render node handle corresponding to the child node at a specified position of a parent custom node in the mixed mount order.<br> The parent node must be of the **ARKUI_NODE_CUSTOM** type and the **OH_ARKUI_NODE_MOUNT_POLICY_MIXED** policy must have been set using [OH_ArkUI_NativeModule_SetChildMountPolicy](capi-native-node-h.md#oh_arkui_nativemodule_setchildmountpolicy). Otherwise, [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) is returned.

<!--Device-ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_GetRenderNodeAt(ArkUI_NodeHandle node, int32_t position, ArkUI_RenderNodeHandle* child)--><!--Device-ArkUI_ErrorCode OH_ArkUI_RenderNodeUtils_GetRenderNodeAt(ArkUI_NodeHandle node, int32_t position, ArkUI_RenderNodeHandle* child)-End-->

**System capability**: SystemCapability.ArkUI.ArkUI.Full

**Since**: 26.0.0

**Parameters**:

| Parameter | Description |
| -- | -- |
| ArkUI_NodeHandle node | Target parent node. |
| int32_t position | Index of a child node. The value range is [0, Number of current child nodes - 1]. |
| [ArkUI_RenderNodeHandle](capi-arkui-rendernodeutils-arkui-rendernode8h.md)\* child | Pointer used to receive the render node handle corresponding to the child node at the specified position. The value cannot be null. |

**Returns**:

| Type | Description |
| -- | -- |
| ArkUI_ErrorCode | Result code. <br>Returns [ARKUI_ERROR_CODE_NO_ERROR](capi-error-code-h.md#arkui_errorcode) if the operation is successful. <br>Returns [ARKUI_ERROR_CODE_PARAM_INVALID](capi-error-code-h.md#arkui_errorcode) if a parameter error occurs. <br>Returns [ARKUI_ERROR_CODE_CAPI_INIT_ERROR](capi-error-code-h.md#arkui_errorcode) if C API initialization failed. |


