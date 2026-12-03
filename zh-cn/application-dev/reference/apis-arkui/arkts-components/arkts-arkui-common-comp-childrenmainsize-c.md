# ChildrenMainSize

```TypeScript
declare class ChildrenMainSize
```

维护List组件或ListItemGroup组件的子组件在主轴方向的大小信息，仅支持一对一绑定到List组件或ListItemGroup组件。

> **说明：** 
> 
> - 提供的主轴方向大小信息必须与子组件实际在主轴方向的大小一致，子组件在主轴方向大小变化或者增删子组件时都必须通过ChildrenMainSize对象方法通知List组件或ListItemGroup组件。

**起始版本：** 12

<!--Device-unnamed-declare class ChildrenMainSize--><!--Device-unnamed-declare class ChildrenMainSize-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

## constructor

```TypeScript
constructor(childDefaultSize: number)
```

ChildrenMainSize有参构造函数。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-ChildrenMainSize-constructor(childDefaultSize: number)--><!--Device-ChildrenMainSize-constructor(childDefaultSize: number)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| childDefaultSize | number | 是 | 子组件在主轴方向的默认大小。<br>单位：vp<br>**说明：** <br>必须是有限的非负数值，否则抛出异常。 |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [401](../../errorcode-universal.md#401-函数参数数量或参数类型不匹配) | Parameter error. Possible causes: <br> 1. Mandatory parameters are left unspecified. <br> 2. Incorrect parameters types. <br> 3. Parameter verification failed. |

## splice

```TypeScript
splice(start: number, deleteCount?: number, childrenSize?: Array<number>): void
```

批量增删改子组件在主轴方向的大小信息。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-ChildrenMainSize-splice(start: number, deleteCount?: number, childrenSize?: Array<number>): void--><!--Device-ChildrenMainSize-splice(start: number, deleteCount?: number, childrenSize?: Array<number>): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| start | number | 是 | 从0开始计算的索引值，表示要开始修改子组件在主轴方向大小信息的位置。<br>**说明：** <br>1. 必须是有限的非负数值，否则抛出异常。<br>2. 非整数会被截断为整数。<br>3. 超过最大索引值不生效。<br>取值范围：[0, +∞) @param { number } [deleteCount] - 从start开始删除的大小信息的数量。<br>**说明：** <br>1. 必须是有限的非负数值，否则处理为0。<br>2. 非整数会被截断为整数。<br>3. start + deleteCount - 1可以超过最大索引值，会删除索引值start开始之后的所有子组件的大小信息。<br>默认值为+∞。 <br>取值范围：[0, +∞) @param { Array<number> } [childrenSize] - 要在start位置插入的所有子组件的主轴方向的大小。<br>Array中各个数值单位：vp <br>**说明：** <br>1.数组中数值如果是有限的非负值，则认为是指定的大小，后续不随默认大小的变化而变化。<br>2. 数组中数值如果不是有限的非负值，会被处理成默认大小，后续会随默认大小的变化而变化。<br>默认值为空数组。 <br>取值范围：[0, +∞) @throws { BusinessError } 401 - Parameter error. Possible causes: <br> 1. Mandatory parameters are left unspecified. <br> 2. Incorrect parameters types. <br> 3. Parameter verification failed. @syscap SystemCapability.ArkUI.ArkUI.Full @stagemodelonly @crossplatform @atomicservice @since 12 dynamic @example splice(1, 0, [100]), Insert a child after first child, the child's main size is 100vp. splice(1, 1), Delete the second child. splice(1, 2, [100, 100]), Change the main size of the second and third children to 100vp. |
| deleteCount | number | 否 |  |
| childrenSize | Array&lt;number&gt; | 否 |  |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [401](../../errorcode-universal.md#401-函数参数数量或参数类型不匹配) |  |

## update

```TypeScript
update(index: number, childSize: number): void
```

修改指定索引值对应的子组件的主轴方向的大小信息。

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-ChildrenMainSize-update(index: number, childSize: number): void--><!--Device-ChildrenMainSize-update(index: number, childSize: number): void-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 从0开始计算的索引值，表示要开始修改子组件在主轴方向大小信息的位置。<br>**说明：** <br>1. 必须是有限的非负数值，否则抛出异常。<br>2. 非整数会被截断为整数。<br>3. 超过最大索引值不生效。 <br>取值范围：[0, +∞) @param { number } childSize - 要更新成的大小。<br>单位：vp <br>**说明：** <br>1.数值如果是有限的非负值，则认为是指定的大小，后续不随默认大小的变化而变化。<br>2. 数值如果不是有限的非负值，会被处理成默认大小，后续会随默认大小的变化而变化。 <br>取值范围：[0, +∞) @throws { BusinessError } 401 - Parameter error. Possible causes: <br> 1. Mandatory parameters are left unspecified. <br> 2. Incorrect parameters types. <br> 3. Parameter verification failed. @syscap SystemCapability.ArkUI.ArkUI.Full @stagemodelonly @crossplatform @atomicservice @since 12 dynamic |
| childSize | number | 是 |  |

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [401](../../errorcode-universal.md#401-函数参数数量或参数类型不匹配) |  |

## childDefaultSize

```TypeScript
set childDefaultSize(value: number)
```

修改子组件在主轴方向的默认大小。

**类型：** number

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-ChildrenMainSize-set childDefaultSize(value: number)--><!--Device-ChildrenMainSize-set childDefaultSize(value: number)-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**错误码：**

| 错误码ID | 错误信息 |
| --- | --- |
| [401](../../errorcode-universal.md#401-函数参数数量或参数类型不匹配) | Parameter error. Possible causes: <br> 1. Mandatory parameters are left unspecified. <br> 2. Incorrect parameters types. <br> 3. Parameter verification failed. |

```TypeScript
get childDefaultSize(): number
```

Get default size

**类型：** number

**起始版本：** 12

**模型约束：** 此接口仅可在Stage模型下使用。

**原子化服务API：** 从API版本12开始，该接口支持在原子化服务中使用。

<!--Device-ChildrenMainSize-get childDefaultSize(): number--><!--Device-ChildrenMainSize-get childDefaultSize(): number-End-->

**系统能力：** SystemCapability.ArkUI.ArkUI.Full
