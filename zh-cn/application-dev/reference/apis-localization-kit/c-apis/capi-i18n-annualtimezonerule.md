# AnnualTimeZoneRule

```c
typedef struct AnnualTimeZoneRule {...} AnnualTimeZoneRule
```

## 概述

每年生效的时区规则。

<!--Device-struct AnnualTimeZoneRule {...}--><!--Device-struct AnnualTimeZoneRule {...}-End-->

**系统能力：** SystemCapability.Global.I18n

**起始版本：** 22

**相关模块：** [i18n](capi-localization-kit-i18n.md)

**所在头文件：** [timezone.h](capi-timezone-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char\* name | 时区规则的名称。<br><!--Device-char* name--><!--Device-char* name-End--> |
| int32_t startYear | 时区规则生效的起始年份。<br><!--Device-int32_t startYear--><!--Device-int32_t startYear-End--> |
| int32_t endYear | 时区规则生效的终止年份。<br><!--Device-int32_t endYear--><!--Device-int32_t endYear-End--> |
| int32_t rawOffset | 时区的原始偏移量，单位为毫秒（ms）。<br><!--Device-int32_t rawOffset--><!--Device-int32_t rawOffset-End--> |
| int32_t dstSavings | 夏令时的偏移量，单位为毫秒（ms）。<br><!--Device-int32_t dstSavings--><!--Device-int32_t dstSavings-End--> |
| [DateTimeRule](capi-i18n-datetimerule.md) dateTimeRule | 时间日期规则。<br><!--Device-DateTimeRule dateTimeRule--><!--Device-DateTimeRule dateTimeRule-End--> |


