# Print_PrintJob

```c
typedef struct Print_PrintJob {...} Print_PrintJob
```

## 概述

表示打印任务结构体，用于配置打印任务的各项属性参数（如打印份数、纸张来源、色彩模式、双面模式、分辨率、边距、方向模式、打印质量、文档格式及高级选项等）。开发者通过填充该结构体并向打印模块接口提交以发起打印任务。

<!--Device-typedef struct Print_PrintJob {...} Print_PrintJob--><!--Device-typedef struct Print_PrintJob {...} Print_PrintJob-End-->

**系统能力：** SystemCapability.Print.PrintFramework

**起始版本：** 12

**相关模块：** [Print](capi-basic-services-kit-print.md)

**所在头文件：** [ohprint.h](capi-ohprint-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| char \*jobName | 任务名称，用于标识和区分不同的打印任务。<br><!--Device-char *jobName--><!--Device-char *jobName-End--> |
| uint32_t \*fdList | 待打印的文件描述符数组。需与fdListCount配合使用，fdListCount应等于该数组的元素数量。<br><!--Device-uint32_t *fdList--><!--Device-uint32_t *fdList-End--> |
| uint32_t fdListCount | 待打印的文件描述符数量。取值原则：大于等于1，且需与fdList数组长度一致。<br><!--Device-uint32_t fdListCount--><!--Device-uint32_t fdListCount-End--> |
| char \*printerId | 打印机ID。<br><!--Device-char *printerId--><!--Device-char *printerId-End--> |
| uint32_t copyNumber | 打印份数。取值原则：大于等于1。<br><!--Device-uint32_t copyNumber--><!--Device-uint32_t copyNumber-End--> |
| char \*paperSource | 纸张来源，用于指定打印纸张的进纸方式。具体可选取值取决于打印机支持的纸张来源选项。<br><!--Device-char *paperSource--><!--Device-char *paperSource-End--> |
| char \*mediaType | 介质类型，用于指定打印介质的种类，如普通纸、光面纸、照片纸等。具体可选取值取决于打印机支持的介质类型选项。<br><!--Device-char *mediaType--><!--Device-char *mediaType-End--> |
| char \*pageSizeId | 纸张尺寸ID，用于指定打印纸张的尺寸规格，如ISO A4、Letter、A3等。具体可选取值取决于打印机支持的尺寸选项。<br><!--Device-char *pageSizeId--><!--Device-char *pageSizeId-End--> |
| [Print_ColorMode](capi-ohprint-h.md#print_colormode) colorMode | 彩色模式。<br><!--Device-Print_ColorMode colorMode--><!--Device-Print_ColorMode colorMode-End--> |
| [Print_DuplexMode](capi-ohprint-h.md#print_duplexmode) duplexMode | 双面模式。单面模式适合单面打印需求，长边翻转双面适合纵向翻页文档（如书籍），短边翻转双面适合横向翻页文档（如日历）。<br><!--Device-Print_DuplexMode duplexMode--><!--Device-Print_DuplexMode duplexMode-End--> |
| [Print_Resolution](capi-print-print-resolution.md) resolution | 以dpi为单位的打印分辨率。高分辨率适合图片等精细内容，较低分辨率适合纯文本或草稿打印以节省耗材与打印时间。<br><!--Device-Print_Resolution resolution--><!--Device-Print_Resolution resolution-End--> |
| [Print_Margin](capi-print-print-margin.md) printMargin | 以毫米为单位的打印边距。建议根据文档类型和打印机支持的最小边距合理设置，过小的边距可能导致打印内容被裁切。<br><!--Device-Print_Margin printMargin--><!--Device-Print_Margin printMargin-End--> |
| bool borderless | 是否无边距打印。true表示无边距打印，false表示有边距打印。<br><!--Device-bool borderless--><!--Device-bool borderless-End--> |
| [Print_OrientationMode](capi-ohprint-h.md#print_orientationmode) orientationMode | 方向模式。纵向模式适合常规文档打印，横向模式适合表格、图表等宽幅内容，反向横向模式适合需要镜像翻转的横向内容，反向纵向模式适合需要镜像翻转的纵向内容，未指定表示由系统自动选择方向。<br><!--Device-Print_OrientationMode orientationMode--><!--Device-Print_OrientationMode orientationMode-End--> |
| [Print_Quality](capi-ohprint-h.md#print_quality) printQuality | 打印质量。高质量模式适合最终输出或正式文档，正常模式适合日常打印，草稿模式适合快速预览以节省耗材。<br><!--Device-Print_Quality printQuality--><!--Device-Print_Quality printQuality-End--> |
| [Print_DocumentFormat](capi-ohprint-h.md#print_documentformat) documentFormat | 文档的MIME媒体类型，如PDF（application/pdf）、JPEG（image/jpeg）等。<br><!--Device-Print_DocumentFormat documentFormat--><!--Device-Print_DocumentFormat documentFormat-End--> |
| char \*advancedOptions | JSON格式的高级选项。 <br>支持的键为以下几种： <br>- **isReverse**：布尔类型，表示是否逆序打印。 <br>- **isCollate**：布尔类型，表示是否逐份打印。 <br>- **printPages**：整数类型，表示实际打印的页数。取值必须大于等于1，默认值为1。<br><!--Device-char *advancedOptions--><!--Device-char *advancedOptions-End--> |


