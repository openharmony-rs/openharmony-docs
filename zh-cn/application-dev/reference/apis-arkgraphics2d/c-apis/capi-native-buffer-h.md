# native_buffer.h

## 概述

定义获取和使用NativeBuffer的相关函数。

**库：** libnative_buffer.so

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 9

**相关模块：** [OH_NativeBuffer](capi-arkgraphics2d-oh-nativebuffer.md)

## 汇总

### 结构体

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md) | OH_NativeBuffer_Config | OH_NativeBuffer的属性配置，用于申请新的OH_NativeBuffer实例或查询现有实例的相关属性。 |
| [OH_NativeBuffer_Plane](capi-oh-nativebuffer-oh-nativebuffer-plane.md) | OH_NativeBuffer_Plane | 单个图像平面格式信息。 |
| [OH_NativeBuffer_Planes](capi-oh-nativebuffer-oh-nativebuffer-planes.md) | OH_NativeBuffer_Planes | OH_NativeBuffer的图像平面格式信息。 |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) | OH_NativeBuffer |  |
| [OHIPCParcel](capi-oh-nativebuffer-ohipcparcel.md) | OHIPCParcel | 提供OHIPCParcel结构体声明，用于进程间通信。 |

### 枚举

| 名称 | typedef关键字 | 描述 |
| -- | -- | -- |
| [OH_NativeBuffer_Usage](#oh_nativebuffer_usage) | OH_NativeBuffer_Usage | OH_NativeBuffer的用途。 |
| [OH_NativeBuffer_ColorGamut](#oh_nativebuffer_colorgamut) | OH_NativeBuffer_ColorGamut | OH_NativeBuffer的色域。 |

### 函数

| 名称 | 描述 |
| -- | -- |
| [OH_NativeBuffer\* OH_NativeBuffer_Alloc(const OH_NativeBuffer_Config\* config)](#oh_nativebuffer_alloc) | 通过OH_NativeBuffer_Config创建OH_NativeBuffer实例，每次调用都会产生一个新的OH_NativeBuffer实例。 本接口需要与OH_NativeBuffer_Unreference接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_Reference(OH_NativeBuffer \*buffer)](#oh_nativebuffer_reference) | 将OH_NativeBuffer对象的引用计数加1。 本接口需要与OH_NativeBuffer_Unreference接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_Unreference(OH_NativeBuffer \*buffer)](#oh_nativebuffer_unreference) | 将OH_NativeBuffer对象的引用计数减1，当引用计数为0的时候，该NativeBuffer对象会被析构掉。 本接口为非线程安全类型接口。 |
| [void OH_NativeBuffer_GetConfig(OH_NativeBuffer \*buffer, OH_NativeBuffer_Config\* config)](#oh_nativebuffer_getconfig) | 用于获取OH_NativeBuffer的属性。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_Map(OH_NativeBuffer \*buffer, void \*\*virAddr)](#oh_nativebuffer_map) | 将OH_NativeBuffer对应的ION内存映射到进程空间。 需注意调用该接口的OH_NativeBuffer的usage必须带有CPU_READ属性，否则可能导致稳定性问题。 通过OH_NativeBuffer_Alloc申请的OH_NativeBuffer，需保证参数config.usage带有NATIVEBUFFER_USAGE_CPU_READ。 通过OH_NativeBuffer_FromNativeWindowBuffer转换来的OH_NativeBuffer，需保证原OH_NativeWindowBuffer申请前， 通过OH_NativeWindow_NativeWindowHandleOpt接口设置的USAGE带有NATIVEBUFFER_USAGE_CPU_READ。 本接口需要与OH_NativeBuffer_Unmap接口配合使用。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_Unmap(OH_NativeBuffer \*buffer)](#oh_nativebuffer_unmap) | 将OH_NativeBuffer对应的ION内存从进程空间移除。 本接口为非线程安全类型接口。 |
| [uint32_t OH_NativeBuffer_GetSeqNum(OH_NativeBuffer \*buffer)](#oh_nativebuffer_getseqnum) | 获取OH_NativeBuffer的序列号。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_MapPlanes(OH_NativeBuffer \*buffer, void \*\*virAddr, OH_NativeBuffer_Planes \*outPlanes)](#oh_nativebuffer_mapplanes) | 将OH_NativeBuffer对应的多通道ION内存映射到进程空间。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_FromNativeWindowBuffer(OHNativeWindowBuffer \*nativeWindowBuffer, OH_NativeBuffer \*\*buffer)](#oh_nativebuffer_fromnativewindowbuffer) | 将OHNativeWindowBuffer实例转换为OH_NativeBuffer实例。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_SetColorSpace(OH_NativeBuffer \*buffer, OH_NativeBuffer_ColorSpace colorSpace)](#oh_nativebuffer_setcolorspace) | 为OH_NativeBuffer设置颜色空间属性。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_GetColorSpace(OH_NativeBuffer \*buffer, OH_NativeBuffer_ColorSpace \*colorSpace)](#oh_nativebuffer_getcolorspace) | 获取OH_NativeBuffer颜色空间属性。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_SetMetadataValue(OH_NativeBuffer \*buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t \*metadata)](#oh_nativebuffer_setmetadatavalue) | 为OH_NativeBuffer设置元数据属性值。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_GetMetadataValue(OH_NativeBuffer \*buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t \*size, uint8_t \*\*metadata)](#oh_nativebuffer_getmetadatavalue) | 获取OH_NativeBuffer元数据属性值。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_MapWaitFence(OH_NativeBuffer \*buffer, int32_t fenceFd, void \*\*virAddr)](#oh_nativebuffer_mapwaitfence) | 将OH_NativeBuffer对应的ION内存映射到进程空间，永久阻塞传入的fenceFd。 如果接口返回OK，系统会将fenceFd关闭，无需用户close，否则，用户需要自行关闭fenceFd。 本接口需要与OH_NativeBuffer_Unmap接口配合使用。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_WriteToParcel(OH_NativeBuffer\* buffer, OHIPCParcel\* parcel)](#oh_nativebuffer_writetoparcel) | 将OH_NativeBuffer对象写入IPC序列化对象中。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_ReadFromParcel(OHIPCParcel\* parcel, OH_NativeBuffer\*\* buffer)](#oh_nativebuffer_readfromparcel) | 从IPC序列化对象中读取OH_NativeBuffer对象。 本接口将会创建一个OH_NativeBuffer，当OH_NativeBuffer对象使用完，开发者需要与OH_NativeBuffer_Unreference接口配合使用，否则会存在内存泄漏。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_IsSupported(OH_NativeBuffer_Config config, bool\* isSupported)](#oh_nativebuffer_issupported) | 检查系统是否支持传入的OH_NativeBuffer_Config配置信息。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_MapAndGetConfig(OH_NativeBuffer\* buffer, void\*\* virAddr, OH_NativeBuffer_Config\* config)](#oh_nativebuffer_mapandgetconfig) | 将OH_NativeBuffer对应的多通道ION内存映射到进程空间，并获取OH_NativeBuffer对应的OH_NativeBuffer_Config。 本接口为非线程安全类型接口。 |
| [int32_t OH_NativeBuffer_SetDmaBufferName(OH_NativeBuffer \*buffer, const char \*name)](#oh_nativebuffer_setdmabuffername) | 设置OH_NativeBuffer的DMA buffer名称。 |

## 枚举类型说明

### OH_NativeBuffer_Usage

```c
enum OH_NativeBuffer_Usage
```

**描述：**

OH_NativeBuffer的用途。

<!--Device-enum OH_NativeBuffer_Usage--><!--Device-enum OH_NativeBuffer_Usage-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 10

| 枚举项 | 描述 |
| -- | -- |
| NATIVEBUFFER_USAGE_CPU_READ = (1ULL << 0) | CPU可读<br><!--Device-NATIVEBUFFER_USAGE_CPU_READ = (1ULL << 0)--><!--Device-NATIVEBUFFER_USAGE_CPU_READ = (1ULL << 0)-End--> |
| NATIVEBUFFER_USAGE_CPU_WRITE = (1ULL << 1) | CPU可写<br><!--Device-NATIVEBUFFER_USAGE_CPU_WRITE = (1ULL << 1)--><!--Device-NATIVEBUFFER_USAGE_CPU_WRITE = (1ULL << 1)-End--> |
| NATIVEBUFFER_USAGE_MEM_DMA = (1ULL << 3) | 直接内存访问缓冲区<br><!--Device-NATIVEBUFFER_USAGE_MEM_DMA = (1ULL << 3)--><!--Device-NATIVEBUFFER_USAGE_MEM_DMA = (1ULL << 3)-End--> |
| NATIVEBUFFER_USAGE_MEM_MMZ_CACHE = (1ULL << 5) | 媒体内存区域缓存<br>**起始版本：** 20<br><!--Device-NATIVEBUFFER_USAGE_MEM_MMZ_CACHE = (1ULL << 5)--><!--Device-NATIVEBUFFER_USAGE_MEM_MMZ_CACHE = (1ULL << 5)-End--> |
| NATIVEBUFFER_USAGE_HW_RENDER = (1ULL << 8) | GPU可写<br>**起始版本：** 12<br><!--Device-NATIVEBUFFER_USAGE_HW_RENDER = (1ULL << 8)--><!--Device-NATIVEBUFFER_USAGE_HW_RENDER = (1ULL << 8)-End--> |
| NATIVEBUFFER_USAGE_HW_TEXTURE = (1ULL << 9) | GPU可读<br>**起始版本：** 12<br><!--Device-NATIVEBUFFER_USAGE_HW_TEXTURE = (1ULL << 9)--><!--Device-NATIVEBUFFER_USAGE_HW_TEXTURE = (1ULL << 9)-End--> |
| NATIVEBUFFER_USAGE_CPU_READ_OFTEN = (1ULL << 16) | CPU可直接映射<br>**起始版本：** 12<br><!--Device-NATIVEBUFFER_USAGE_CPU_READ_OFTEN = (1ULL << 16)--><!--Device-NATIVEBUFFER_USAGE_CPU_READ_OFTEN = (1ULL << 16)-End--> |
| NATIVEBUFFER_USAGE_ALIGNMENT_512 = (1ULL << 18) | 512字节对齐<br>**起始版本：** 12<br><!--Device-NATIVEBUFFER_USAGE_ALIGNMENT_512 = (1ULL << 18)--><!--Device-NATIVEBUFFER_USAGE_ALIGNMENT_512 = (1ULL << 18)-End--> |

### OH_NativeBuffer_ColorGamut

```c
enum OH_NativeBuffer_ColorGamut
```

**描述：**

OH_NativeBuffer的色域。

<!--Device-enum OH_NativeBuffer_ColorGamut--><!--Device-enum OH_NativeBuffer_ColorGamut-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 12

| 枚举项 | 描述 |
| -- | -- |
| NATIVEBUFFER_COLOR_GAMUT_NATIVE = 0 | 默认色域格式<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_NATIVE = 0--><!--Device-NATIVEBUFFER_COLOR_GAMUT_NATIVE = 0-End--> |
| NATIVEBUFFER_COLOR_GAMUT_STANDARD_BT601 = 1 | Standard BT601色域格式<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_STANDARD_BT601 = 1--><!--Device-NATIVEBUFFER_COLOR_GAMUT_STANDARD_BT601 = 1-End--> |
| NATIVEBUFFER_COLOR_GAMUT_STANDARD_BT709 = 2 | Standard BT709色域格式<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_STANDARD_BT709 = 2--><!--Device-NATIVEBUFFER_COLOR_GAMUT_STANDARD_BT709 = 2-End--> |
| NATIVEBUFFER_COLOR_GAMUT_DCI_P3 = 3 | DCI P3色域格式<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_DCI_P3 = 3--><!--Device-NATIVEBUFFER_COLOR_GAMUT_DCI_P3 = 3-End--> |
| NATIVEBUFFER_COLOR_GAMUT_SRGB = 4 | SRGB色域格式<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_SRGB = 4--><!--Device-NATIVEBUFFER_COLOR_GAMUT_SRGB = 4-End--> |
| NATIVEBUFFER_COLOR_GAMUT_ADOBE_RGB = 5 | Adobe RGB色域格式<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_ADOBE_RGB = 5--><!--Device-NATIVEBUFFER_COLOR_GAMUT_ADOBE_RGB = 5-End--> |
| NATIVEBUFFER_COLOR_GAMUT_DISPLAY_P3 = 6 | Display P3色域格式<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_DISPLAY_P3 = 6--><!--Device-NATIVEBUFFER_COLOR_GAMUT_DISPLAY_P3 = 6-End--> |
| NATIVEBUFFER_COLOR_GAMUT_BT2020 = 7 | BT2020色域格式<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_BT2020 = 7--><!--Device-NATIVEBUFFER_COLOR_GAMUT_BT2020 = 7-End--> |
| NATIVEBUFFER_COLOR_GAMUT_BT2100_PQ = 8 | BT2100 PQ色域格式<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_BT2100_PQ = 8--><!--Device-NATIVEBUFFER_COLOR_GAMUT_BT2100_PQ = 8-End--> |
| NATIVEBUFFER_COLOR_GAMUT_BT2100_HLG = 9 | BT2100 HLG色域格式<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_BT2100_HLG = 9--><!--Device-NATIVEBUFFER_COLOR_GAMUT_BT2100_HLG = 9-End--> |
| NATIVEBUFFER_COLOR_GAMUT_DISPLAY_BT2020 = 10 | Display BT2020色域格式<br><!--Device-NATIVEBUFFER_COLOR_GAMUT_DISPLAY_BT2020 = 10--><!--Device-NATIVEBUFFER_COLOR_GAMUT_DISPLAY_BT2020 = 10-End--> |


## 函数说明

### OH_NativeBuffer_Alloc()

```c
OH_NativeBuffer* OH_NativeBuffer_Alloc(const OH_NativeBuffer_Config* config)
```

**描述：**

通过OH_NativeBuffer_Config创建OH_NativeBuffer实例，每次调用都会产生一个新的OH_NativeBuffer实例。 本接口需要与OH_NativeBuffer_Unreference接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。

<!--Device-OH_NativeBuffer* OH_NativeBuffer_Alloc(const OH_NativeBuffer_Config* config)--><!--Device-OH_NativeBuffer* OH_NativeBuffer_Alloc(const OH_NativeBuffer_Config* config)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [const OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md)\* config | 一个指向OH_NativeBuffer_Config类型的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| [OH_NativeBuffer\*](capi-oh-nativebuffer-oh-nativebuffer.md) | 创建成功则返回一个指向OH_NativeBuffer结构体实例的指针，否则返回NULL。 |

### OH_NativeBuffer_Reference()

```c
int32_t OH_NativeBuffer_Reference(OH_NativeBuffer *buffer)
```

**描述：**

将OH_NativeBuffer对象的引用计数加1。 本接口需要与OH_NativeBuffer_Unreference接口配合使用，否则会存在内存泄露。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_Reference(OH_NativeBuffer *buffer)--><!--Device-int32_t OH_NativeBuffer_Reference(OH_NativeBuffer *buffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*buffer | 一个指向OH_NativeBuffer实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_Unreference()

```c
int32_t OH_NativeBuffer_Unreference(OH_NativeBuffer *buffer)
```

**描述：**

将OH_NativeBuffer对象的引用计数减1，当引用计数为0的时候，该NativeBuffer对象会被析构掉。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_Unreference(OH_NativeBuffer *buffer)--><!--Device-int32_t OH_NativeBuffer_Unreference(OH_NativeBuffer *buffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*buffer | 一个指向OH_NativeBuffer实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_GetConfig()

```c
void OH_NativeBuffer_GetConfig(OH_NativeBuffer *buffer, OH_NativeBuffer_Config* config)
```

**描述：**

用于获取OH_NativeBuffer的属性。 本接口为非线程安全类型接口。

<!--Device-void OH_NativeBuffer_GetConfig(OH_NativeBuffer *buffer, OH_NativeBuffer_Config* config)--><!--Device-void OH_NativeBuffer_GetConfig(OH_NativeBuffer *buffer, OH_NativeBuffer_Config* config)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*buffer | 一个指向OH_NativeBuffer实例的指针。 |
| [OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md)\* config | 一个指向OH_NativeBuffer_Config的指针，用于接收OH_NativeBuffer的属性。 |

### OH_NativeBuffer_Map()

```c
int32_t OH_NativeBuffer_Map(OH_NativeBuffer *buffer, void **virAddr)
```

**描述：**

将OH_NativeBuffer对应的ION内存映射到进程空间。 需注意调用该接口的OH_NativeBuffer的usage必须带有CPU_READ属性，否则可能导致稳定性问题。 通过OH_NativeBuffer_Alloc申请的OH_NativeBuffer，需保证参数config.usage带有NATIVEBUFFER_USAGE_CPU_READ。 通过OH_NativeBuffer_FromNativeWindowBuffer转换来的OH_NativeBuffer，需保证原OH_NativeWindowBuffer申请前， 通过OH_NativeWindow_NativeWindowHandleOpt接口设置的USAGE带有NATIVEBUFFER_USAGE_CPU_READ。 本接口需要与OH_NativeBuffer_Unmap接口配合使用。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_Map(OH_NativeBuffer *buffer, void **virAddr)--><!--Device-int32_t OH_NativeBuffer_Map(OH_NativeBuffer *buffer, void **virAddr)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*buffer | 一个指向OH_NativeBuffer实例的指针。 |
| void \*\*virAddr | 一个二级指针，二级指针指向映射到当前进程的虚拟内存的地址。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_Unmap()

```c
int32_t OH_NativeBuffer_Unmap(OH_NativeBuffer *buffer)
```

**描述：**

将OH_NativeBuffer对应的ION内存从进程空间移除。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_Unmap(OH_NativeBuffer *buffer)--><!--Device-int32_t OH_NativeBuffer_Unmap(OH_NativeBuffer *buffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*buffer | 一个指向OH_NativeBuffer实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_GetSeqNum()

```c
uint32_t OH_NativeBuffer_GetSeqNum(OH_NativeBuffer *buffer)
```

**描述：**

获取OH_NativeBuffer的序列号。 本接口为非线程安全类型接口。

<!--Device-uint32_t OH_NativeBuffer_GetSeqNum(OH_NativeBuffer *buffer)--><!--Device-uint32_t OH_NativeBuffer_GetSeqNum(OH_NativeBuffer *buffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 9

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*buffer | 一个指向OH_NativeBuffer实例的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| uint32_t | 返回对应OH_NativeBuffer的唯一序列号。 |

### OH_NativeBuffer_MapPlanes()

```c
int32_t OH_NativeBuffer_MapPlanes(OH_NativeBuffer *buffer, void **virAddr, OH_NativeBuffer_Planes *outPlanes)
```

**描述：**

将OH_NativeBuffer对应的多通道ION内存映射到进程空间。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_MapPlanes(OH_NativeBuffer *buffer, void **virAddr, OH_NativeBuffer_Planes *outPlanes)--><!--Device-int32_t OH_NativeBuffer_MapPlanes(OH_NativeBuffer *buffer, void **virAddr, OH_NativeBuffer_Planes *outPlanes)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*buffer | 一个指向OH_NativeBuffer实例的指针。 |
| void \*\*virAddr | 一个二级指针，二级指针指向映射到当前进程的虚拟内存的地址。 |
| [OH_NativeBuffer_Planes](capi-oh-nativebuffer-oh-nativebuffer-planes.md) \*outPlanes | 一个指向所有图像平面格式信息的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_FromNativeWindowBuffer()

```c
int32_t OH_NativeBuffer_FromNativeWindowBuffer(OHNativeWindowBuffer *nativeWindowBuffer, OH_NativeBuffer **buffer)
```

**描述：**

将OHNativeWindowBuffer实例转换为OH_NativeBuffer实例。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_FromNativeWindowBuffer(OHNativeWindowBuffer *nativeWindowBuffer, OH_NativeBuffer **buffer)--><!--Device-int32_t OH_NativeBuffer_FromNativeWindowBuffer(OHNativeWindowBuffer *nativeWindowBuffer, OH_NativeBuffer **buffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| OHNativeWindowBuffer \*nativeWindowBuffer | 一个指向OHNativeWindowBuffer实例的指针。 |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*\*buffer | 一个指向OH_NativeBuffer实例的二级指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_SetColorSpace()

```c
int32_t OH_NativeBuffer_SetColorSpace(OH_NativeBuffer *buffer, OH_NativeBuffer_ColorSpace colorSpace)
```

**描述：**

为OH_NativeBuffer设置颜色空间属性。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_SetColorSpace(OH_NativeBuffer *buffer, OH_NativeBuffer_ColorSpace colorSpace)--><!--Device-int32_t OH_NativeBuffer_SetColorSpace(OH_NativeBuffer *buffer, OH_NativeBuffer_ColorSpace colorSpace)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 11

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*buffer | 一个指向OH_NativeBuffer实例的指针。 |
| OH_NativeBuffer_ColorSpace colorSpace | 为OH_NativeBuffer设置的颜色空间，其值从OH_NativeBuffer_ColorSpace获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_GetColorSpace()

```c
int32_t OH_NativeBuffer_GetColorSpace(OH_NativeBuffer *buffer, OH_NativeBuffer_ColorSpace *colorSpace)
```

**描述：**

获取OH_NativeBuffer颜色空间属性。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_GetColorSpace(OH_NativeBuffer *buffer, OH_NativeBuffer_ColorSpace *colorSpace)--><!--Device-int32_t OH_NativeBuffer_GetColorSpace(OH_NativeBuffer *buffer, OH_NativeBuffer_ColorSpace *colorSpace)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*buffer | 一个指向OH_NativeBuffer实例的指针。 |
| OH_NativeBuffer_ColorSpace \*colorSpace | 为OH_NativeBuffer设置的颜色空间，其值从OH_NativeBuffer_ColorSpace获取。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_SetMetadataValue()

```c
int32_t OH_NativeBuffer_SetMetadataValue(OH_NativeBuffer *buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t *metadata)
```

**描述：**

为OH_NativeBuffer设置元数据属性值。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_SetMetadataValue(OH_NativeBuffer *buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t *metadata)--><!--Device-int32_t OH_NativeBuffer_SetMetadataValue(OH_NativeBuffer *buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t size, uint8_t *metadata)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*buffer | 一个指向OH_NativeBuffer实例的指针。 |
| OH_NativeBuffer_MetadataKey metadataKey | OH_NativeBuffer的元数据类型，其值从OH_NativeBuffer_MetadataKey获取。 |
| int32_t size | uint8_t向量的大小，其取值范围参考OH_NativeBuffer_MetadataKey。 |
| uint8_t \*metadata | 指向uint8_t向量的指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_GetMetadataValue()

```c
int32_t OH_NativeBuffer_GetMetadataValue(OH_NativeBuffer *buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)
```

**描述：**

获取OH_NativeBuffer元数据属性值。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_GetMetadataValue(OH_NativeBuffer *buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)--><!--Device-int32_t OH_NativeBuffer_GetMetadataValue(OH_NativeBuffer *buffer, OH_NativeBuffer_MetadataKey metadataKey, int32_t *size, uint8_t **metadata)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 12

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*buffer | 一个指向OH_NativeBuffer实例的指针。 |
| OH_NativeBuffer_MetadataKey metadataKey | OH_NativeBuffer的元数据类型，其值从OH_NativeBuffer_MetadataKey获取。 |
| int32_t \*size | uint8_t向量的大小，其取值范围参考OH_NativeBuffer_MetadataKey。 |
| uint8_t \*\*metadata | 指向uint8_t向量的二级指针。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 返回值为0表示执行成功，其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_MapWaitFence()

```c
int32_t OH_NativeBuffer_MapWaitFence(OH_NativeBuffer *buffer, int32_t fenceFd, void **virAddr)
```

**描述：**

将OH_NativeBuffer对应的ION内存映射到进程空间，永久阻塞传入的fenceFd。 如果接口返回OK，系统会将fenceFd关闭，无需用户close，否则，用户需要自行关闭fenceFd。 本接口需要与OH_NativeBuffer_Unmap接口配合使用。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_MapWaitFence(OH_NativeBuffer *buffer, int32_t fenceFd, void **virAddr)--><!--Device-int32_t OH_NativeBuffer_MapWaitFence(OH_NativeBuffer *buffer, int32_t fenceFd, void **virAddr)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*buffer | 一个指向OH_NativeBuffer实例的指针。 |
| int32_t fenceFd | 指向文件描述符句柄，用于并发同步控制。 |
| void \*\*virAddr | 一个二级指针，二级指针指向映射到当前进程的虚拟内存的地址。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 执行成功时返回NATIVE_ERROR_OK。\n buffer、virAddr是空指针或fenceFd小于0时返回NATIVE_ERROR_INVALID_ARGUMENTS。\n映射失败时返回NATIVE_ERROR_UNKNOWN。\n其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_WriteToParcel()

```c
int32_t OH_NativeBuffer_WriteToParcel(OH_NativeBuffer* buffer, OHIPCParcel* parcel)
```

**描述：**

将OH_NativeBuffer对象写入IPC序列化对象中。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_WriteToParcel(OH_NativeBuffer* buffer, OHIPCParcel* parcel)--><!--Device-int32_t OH_NativeBuffer_WriteToParcel(OH_NativeBuffer* buffer, OHIPCParcel* parcel)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md)\* buffer | 一个指向OH_NativeBuffer实例的指针。 |
| [OHIPCParcel](capi-oh-nativebuffer-ohipcparcel.md)\* parcel | 一个指向OHIPCParcel结构体实例的指针，作为出参使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 执行成功时返回NATIVE_ERROR_OK。\n buffer或parcel为空指针时返回NATIVE_ERROR_INVALID_ARGUMENTS。\n IPC发送失败返回NATIVE_ERROR_BINDER_ERROR。\n其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_ReadFromParcel()

```c
int32_t OH_NativeBuffer_ReadFromParcel(OHIPCParcel* parcel, OH_NativeBuffer** buffer)
```

**描述：**

从IPC序列化对象中读取OH_NativeBuffer对象。 本接口将会创建一个OH_NativeBuffer，当OH_NativeBuffer对象使用完，开发者需要与OH_NativeBuffer_Unreference接口配合使用，否则会存在内存泄漏。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_ReadFromParcel(OHIPCParcel* parcel, OH_NativeBuffer** buffer)--><!--Device-int32_t OH_NativeBuffer_ReadFromParcel(OHIPCParcel* parcel, OH_NativeBuffer** buffer)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OHIPCParcel](capi-oh-nativebuffer-ohipcparcel.md)\* parcel | 一个指向OHIPCParcel的结构体实例的指针。 |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md)\*\* buffer | 一个指向OH_NativeBuffer结构体实例的二级指针，作为出参使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 执行成功时返回NATIVE_ERROR_OK。\n parcel或buffer为空指针时返回NATIVE_ERROR_INVALID_ARGUMENTS。\n parcel反序列化失败返回NATIVE_ERROR_UNKNOWN。\n其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_IsSupported()

```c
int32_t OH_NativeBuffer_IsSupported(OH_NativeBuffer_Config config, bool* isSupported)
```

**描述：**

检查系统是否支持传入的OH_NativeBuffer_Config配置信息。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_IsSupported(OH_NativeBuffer_Config config, bool* isSupported)--><!--Device-int32_t OH_NativeBuffer_IsSupported(OH_NativeBuffer_Config config, bool* isSupported)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md) config | OH_NativeBuffer_Config结构体实例。 |
| bool\* isSupported | 为true代表系统支持传入的OH_NativeBuffer_Config配置信息，为false表示系统不支持传入的OH_NativeBuffer_Config配置信息，作为出参使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 执行成功时返回NATIVE_ERROR_OK。\n isSupported为空指针时返回NATIVE_ERROR_INVALID_ARGUMENTS。\n其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_MapAndGetConfig()

```c
int32_t OH_NativeBuffer_MapAndGetConfig(OH_NativeBuffer* buffer, void** virAddr, OH_NativeBuffer_Config* config)
```

**描述：**

将OH_NativeBuffer对应的多通道ION内存映射到进程空间，并获取OH_NativeBuffer对应的OH_NativeBuffer_Config。 本接口为非线程安全类型接口。

<!--Device-int32_t OH_NativeBuffer_MapAndGetConfig(OH_NativeBuffer* buffer, void** virAddr, OH_NativeBuffer_Config* config)--><!--Device-int32_t OH_NativeBuffer_MapAndGetConfig(OH_NativeBuffer* buffer, void** virAddr, OH_NativeBuffer_Config* config)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 23

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md)\* buffer | 一个指向OH_NativeBuffer的结构体实例的指针。 |
| void\*\* virAddr | 一个指向映射到当前进程的虚拟内存的地址的二级指针，作为出参使用。 |
| [OH_NativeBuffer_Config](capi-oh-nativebuffer-oh-nativebuffer-config.md)\* config | 一个指向OH_NativeBuffer_Config的结构体实例的指针，作为出参使用。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 执行成功时返回NATIVE_ERROR_OK。\n buffer、virAddr或config为空指针时返回NATIVE_ERROR_INVALID_ARGUMENTS。\n映射失败时返回NATIVE_ERROR_UNKNOWN。\n其他返回值可参考OHNativeErrorCode。 |

### OH_NativeBuffer_SetDmaBufferName()

```c
int32_t OH_NativeBuffer_SetDmaBufferName(OH_NativeBuffer *buffer, const char *name)
```

**描述：**

设置OH_NativeBuffer的DMA buffer名称。

<!--Device-int32_t OH_NativeBuffer_SetDmaBufferName(OH_NativeBuffer *buffer, const char *name)--><!--Device-int32_t OH_NativeBuffer_SetDmaBufferName(OH_NativeBuffer *buffer, const char *name)-End-->

**系统能力：** SystemCapability.Graphic.Graphic2D.NativeBuffer

**起始版本：** 26.0.1

**参数：**

| 参数项 | 描述 |
| -- | -- |
| [OH_NativeBuffer](capi-oh-nativebuffer-oh-nativebuffer.md) \*buffer | 一个指向OH_NativeBuffer的结构体实例的指针。 |
| const char \*name | 传入的DMA buffer名称字符串。名称必须以字母开头，只能包含字母或数字，且长度不超过64字节。 |

**返回值：**

| 类型 | 说明 |
| -- | -- |
| int32_t | 执行成功时返回NATIVE_ERROR_OK。\n buffer为空指针或name非法时返回NATIVE_ERROR_INVALID_ARGUMENTS。\n其他返回值可参考OHNativeErrorCode。 |


