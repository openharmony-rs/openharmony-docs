# OH_Rdb_Config

```c
typedef struct OH_Rdb_Config {...} OH_Rdb_Config
```

## 概述

管理关系型数据库配置。

<!--Device-typedef struct OH_Rdb_Config {...} OH_Rdb_Config--><!--Device-typedef struct OH_Rdb_Config {...} OH_Rdb_Config-End-->

**系统能力：** SystemCapability.DistributedDataManager.RelationalStore.Core

**起始版本：** 10

**相关模块：** [RDB](capi-arkdata-rdb.md)

**所在头文件：** [relational_store.h](capi-relational-store-h.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| -- | -- |
| int selfSize | 该结构体的大小。<br><!--Device-int selfSize--><!--Device-int selfSize-End--> |
| const char \*dataBaseDir | 数据库文件路径，包含数据库名称在内的全路径长度不超过1024个字符。不能为空。<br><!--Device-const char *dataBaseDir--><!--Device-const char *dataBaseDir-End--> |
| const char \*storeName | 数据库名称，不能为空且不能包含路径分隔符/。<br><!--Device-const char *storeName--><!--Device-const char *storeName-End--> |
| const char \*bundleName | 应用包名，不能为空。<br><!--Device-const char *bundleName--><!--Device-const char *bundleName-End--> |
| const char \*moduleName | 应用模块名，不能为空。<br><!--Device-const char *moduleName--><!--Device-const char *moduleName-End--> |
| bool isEncrypt | 指定数据库是否加密。true表示加密，false表示不加密。<br><!--Device-bool isEncrypt--><!--Device-bool isEncrypt-End--> |
| int securityLevel | 数据库安全级别[OH_Rdb_SecurityLevel](capi-relational-store-h.md#oh_rdb_securitylevel)。<br><!--Device-int securityLevel--><!--Device-int securityLevel-End--> |
| int area | 数据库安全区域等级[Rdb_SecurityArea](capi-relational-store-h.md#rdb_securityarea)。<br>**起始版本：** 11<br><!--Device-int area--><!--Device-int area-End--> |


