# Container

```TypeScript
export interface Container<T>
```

定义场景对象的容器。容器提供了一种将场景对象分组到层次结构中的方法。

**起始版本：** 12

<!--Device-unnamed-export interface Container<T>--><!--Device-unnamed-export interface Container<T>-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## append

```TypeScript
append(item: T): void
```

追加一个对象到容器。如果待追加的对象已存在于当前容器中，容器中对象数量与位置保持不变。如果待追加的对象已存在于同一场景中的其他父节点中，则会先从原父节点中移除，再插入到当前容器。待追加的对象与容器必须属于同一场景，否则该操作无效。

**起始版本：** 12

<!--Device-Container-append(item: T): void--><!--Device-Container-append(item: T): void-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| item | T | 是 | T类型对象。 |

## clear

```TypeScript
clear(): void
```

清空容器内的所有对象。

**起始版本：** 12

<!--Device-Container-clear(): void--><!--Device-Container-clear(): void-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

## count

```TypeScript
count(): number
```

获取容器中对象的数量。

**起始版本：** 12

<!--Device-Container-count(): int--><!--Device-Container-count(): int-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

**返回值：**

| 类型 | 说明 |
| --- | --- |
| number | 返回容器中对象个数，取值范围是非负整数。 |

## get

```TypeScript
get(index: number): T | null
```

获取特定下标对象，获取不到则返回空。

**起始版本：** 12

<!--Device-Container-get(index: int): T | null--><!--Device-Container-get(index: int): T | null-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| index | number | 是 | 要获取对象的下标，取值范围是大于等于0的整数。 |

**返回值：**

| 类型 | 说明 |
| --- | --- |
| T &#124; null | 返回获取到的对象，获取不到则返回空值。 |

## insertAfter

```TypeScript
insertAfter(item: T, sibling: T | null): void
```

在兄弟节点后面插入对象。如果待插入的对象已存在于当前容器中，容器中对象数量与位置保持不变。如果待插入的对象已存在于同一场景中的其他父节点中，则会先从原父节点中移除，再插入到当前容器。待插入的对象与容器必须属于同一场景，否则该操作无效。

**起始版本：** 12

<!--Device-Container-insertAfter(item: T, sibling: T | null): void--><!--Device-Container-insertAfter(item: T, sibling: T | null): void-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| item | T | 是 | 要插入节点。 |
| sibling | T &#124; null | 是 | 兄弟节点。当为null时，表示插入到容器的开头位置。 |

## remove

```TypeScript
remove(item: T): void
```

移除指定对象。

**起始版本：** 12

<!--Device-Container-remove(item: T): void--><!--Device-Container-remove(item: T): void-End-->

**系统能力：** SystemCapability.ArkUi.Graphics3D

**参数：**

| 参数名 | 类型 | 必填 | 说明 |
| --- | --- | --- | --- |
| item | T | 是 | 要移除的对象。 |
