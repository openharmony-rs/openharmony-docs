# Scan_ScannerDevice

```c
typedef struct Scan_ScannerDevice {...} Scan_ScannerDevice
```

## 概述

Scan_ScannerDevice表示扫描仪设备信息，包含扫描仪ID、制造商、型号、发现模式和序列号等属性，用于在扫描仪发现流程中获取设备详情， 开发者可通过扫描仪发现相关接口获取该结构体以选择目标扫描仪设备进行扫描操作。相关模块设计逻辑请参见OH_Scan。

<!--Device-typedef struct Scan_ScannerDevice {...} Scan_ScannerDevice--><!--Device-typedef struct Scan_ScannerDevice {...} Scan_ScannerDevice-End-->

**系统能力：** SystemCapability.Print.PrintFramework

**起始版本：** 12

**相关模块：** [OH_Scan](capi-basic-services-kit-oh-scan.md)

**所在头文件：** [ohscan.h](capi-ohscan-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| const char \*scannerId | 扫描仪ID。<br><!--Device-const char *scannerId--><!--Device-const char *scannerId-End--> |
| const char \*manufacturer | 扫描仪制造商。<br><!--Device-const char *manufacturer--><!--Device-const char *manufacturer-End--> |
| const char \*model | 扫描仪型号。<br><!--Device-const char *model--><!--Device-const char *model-End--> |
| const char \*discoverMode | 扫描仪发现模式，表示扫描仪设备被系统发现的方式。值为"TCP"时，表示扫描仪通过网络发现；值为"USB"时，表示扫描仪通过USB连接发现。<br><!--Device-const char *discoverMode--><!--Device-const char *discoverMode-End--> |
| const char \*serialNumber | 扫描仪序列号。<br><!--Device-const char *serialNumber--><!--Device-const char *serialNumber-End--> |


