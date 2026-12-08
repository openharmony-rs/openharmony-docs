# Print_PrinterInfo

```c
typedef struct Print_PrinterInfo {...} Print_PrinterInfo
```

## 概述

Print_PrinterInfo表示打印机信息，包含打印机的状态、能力、默认属性以及标识信息（如打印机ID、名称、描述、位置、品牌型号、URI等），适用于应用在打印场景中获取和展示打印机详细信息的场景， 帮助开发者根据打印机能力与属性选择合适的打印设备。可通过 [OH_Print_StartPrinterDiscovery](capi-ohprint-h.md#oh_print_startprinterdiscovery) 或 [OH_Print_QueryPrinterInfo](capi-ohprint-h.md#oh_print_queryprinterinfo) 获取。

<!--Device-typedef struct Print_PrinterInfo {...} Print_PrinterInfo--><!--Device-typedef struct Print_PrinterInfo {...} Print_PrinterInfo-End-->

**系统能力：** SystemCapability.Print.PrintFramework

**起始版本：** 12

**相关模块：** [Print](capi-basic-services-kit-print.md)

**所在头文件：** [ohprint.h](capi-ohprint-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| [Print_PrinterState](capi-ohprint-h.md#print_printerstate) printerState | 打印机的当前运行状态。<br><!--Device-Print_PrinterState printerState--><!--Device-Print_PrinterState printerState-End--> |
| [Print_PrinterCapability](capi-print-print-printercapability.md) capability | 打印机支持的能力集合，如支持的纸张尺寸、色彩模式等。<br><!--Device-Print_PrinterCapability capability--><!--Device-Print_PrinterCapability capability-End--> |
| [Print_DefaultValue](capi-print-print-defaultvalue.md) defaultValue | 打印机默认属性，如默认纸张尺寸、色彩模式等。<br><!--Device-Print_DefaultValue defaultValue--><!--Device-Print_DefaultValue defaultValue-End--> |
| bool isDefaultPrinter | 是否为默认打印机。true表示是默认打印机，false表示不是默认打印机。<br><!--Device-bool isDefaultPrinter--><!--Device-bool isDefaultPrinter-End--> |
| char \*printerId | 打印机ID。<br><!--Device-char *printerId--><!--Device-char *printerId-End--> |
| char \*printerName | 打印机名称。<br><!--Device-char *printerName--><!--Device-char *printerName-End--> |
| char \*description | 打印机描述。<br><!--Device-char *description--><!--Device-char *description-End--> |
| char \*location | 打印机位置。<br><!--Device-char *location--><!--Device-char *location-End--> |
| char \*makeAndModel | 打印机品牌和型号信息。<br><!--Device-char *makeAndModel--><!--Device-char *makeAndModel-End--> |
| char \*printerUri | 打印机URI，用于定位和访问打印机。格式形如scheme://[user@]host[:port]/resource。<br><!--Device-char *printerUri--><!--Device-char *printerUri-End--> |
| char \*detailInfo | JSON格式的详细信息。 <br>支持的键包括： <br>- **printerAlias**：string类型，表示打印机别名，**起始版本：** 24。 <br>- **vendorId**：int类型，表示USB打印机的VID，取值范围 [0, 65535]，**起始版本：** 12。 <br>- **productId**：int类型，表示USB打印机的PID，取值范围 [0, 65535]，**起始版本：** 12。 <br>- **protocol**：string数组，表示探测到的打印机支持的协议列表，取值包括ipp、ipps、lpd、socket，**起始版本：** 24。 <br>- **ipp**：string类型，表示探测到的IPP协议对应的打印机URI，**起始版本：** 24。 <br>- **ipps**：string类型，表示探测到的IPPS协议对应的打印机URI，**起始版本：** 24。 <br>- **lpd**：string类型，表示探测到的LPD协议对应的打印机URI，**起始版本：** 24。 <br>- **socket**：string类型，表示探测到的Socket协议对应的打印机URI，**起始版本：** 24。<br><!--Device-char *detailInfo--><!--Device-char *detailInfo-End--> |


