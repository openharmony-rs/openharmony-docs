# @ohos.arkui.advanced.SegmentButtonV2

分段按钮组件用于创建页签型、单选或多选的胶囊型分段按钮，支持文本、图标、Symbol等多种选项类型及图文混合配置，可自定义字体、颜色、圆角等样式。页签型分段按钮适用于页签切换场景，单选胶囊型分段按钮适用于单选切换场景，多选胶囊型分段按
 钮适用于多选筛选场景。

## 子组件

无

## 属性

不支持[通用属性](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md)。

## 事件

不支持[通用事件](../arkts-components/arkts-arkui-common-comp-commonmethod-c.md)。

## 导入模块

```TypeScript
import { SegmentButtonV2ItemOptions, OnSelectedIndexChange, OnSelectedIndexesChange, SegmentButtonV2Item, SegmentButtonV2Items, TabSegmentButtonV2, CapsuleSegmentButtonV2, SegmentButtonV2InteractionMode, MultiCapsuleSegmentButtonV2 } from '@kit.ArkUI';
```

## 汇总

### 类

| 名称 | 说明 |
| --- | --- |
| [SegmentButtonV2Item](arkts-arkui-arkui-advanced-segmentbuttonv2-segmentbuttonv2item-c.md) | 分段按钮选项类，用于定义单个分段按钮的文本、图标等属性。 |
| [SegmentButtonV2Items](arkts-arkui-arkui-advanced-segmentbuttonv2-segmentbuttonv2items-c.md) | 分段按钮选项集合。 |

### 结构体

| 名称 | 说明 |
| --- | --- |
| [CapsuleSegmentButtonV2](arkts-arkui-arkui-advanced-segmentbuttonv2-capsulesegmentbuttonv2-s.md) | 创建单选胶囊型分段按钮。 |
| [MultiCapsuleSegmentButtonV2](arkts-arkui-arkui-advanced-segmentbuttonv2-multicapsulesegmentbuttonv2-s.md) | 创建多选胶囊型分段按钮。 |
| [TabSegmentButtonV2](arkts-arkui-arkui-advanced-segmentbuttonv2-tabsegmentbuttonv2-s.md) | 创建页签型分段按钮。 |

<!--Del-->
### 结构体（系统接口）

| 名称 | 说明 |
| --- | --- |
| [CapsuleSegmentButtonV2](arkts-arkui-arkui-advanced-segmentbuttonv2-capsulesegmentbuttonv2-s-sys.md) | 创建单选胶囊型分段按钮。 |
| [MultiCapsuleSegmentButtonV2](arkts-arkui-arkui-advanced-segmentbuttonv2-multicapsulesegmentbuttonv2-s-sys.md) | 创建多选胶囊型分段按钮。 |
| [TabSegmentButtonV2](arkts-arkui-arkui-advanced-segmentbuttonv2-tabsegmentbuttonv2-s-sys.md) | 创建页签型分段按钮。 |
<!--DelEnd-->

### 接口

| 名称 | 说明 |
| --- | --- |
| [SegmentButtonV2ItemOptions](arkts-arkui-arkui-advanced-segmentbuttonv2-segmentbuttonv2itemoptions-i.md) | 配置分段按钮选项参数。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [OnSelectedIndexChange](arkts-arkui-onselectedindexchange-t.md) | 单选分段按钮选中项变更时调用的回调函数类型。 |
| [OnSelectedIndexesChange](arkts-arkui-onselectedindexeschange-t.md) | 多选分段按钮选中项变更时调用的回调函数类型。 |

### 枚举

| 名称 | 说明 |
| --- | --- |
| [SegmentButtonV2InteractionMode](arkts-arkui-arkui-advanced-segmentbuttonv2-segmentbuttonv2interactionmode-e.md) | 定义分段按钮的拖拽交互模式。 |
