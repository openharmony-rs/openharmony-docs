# colorSpaceManager Error Codes

<!--Kit: ArkGraphics 2D-->
<!--Subsystem: Graphics-->
<!--Owner: @xiaojianfeng_jeffery-->
<!--Designer: @dizuo1-->
<!--Tester: @zhaoxiaoguang2-->
<!--Adviser: @ge-yafang-->
<!-- md-trans-meta sourceCommit=153ecdd63513fbb71c63f29523b82036c73393c9 translatedAt=2026-11-25T12:52:57.812Z pushedAt=2026-11-28T06:44:20.286Z nl=1 -->

> **NOTE**
>
> This topic describes only module-specific error codes. For details about universal error codes, see [Universal Error Codes](../errorcode-universal.md).

## 18600001 Abnormal Parameter Value
**Error Message**

The parameter value is abnormal.

**Description**

The system returns this error code when the parameter value does not meet the API calling requirements.

**Possible Causes**

An error code is returned when the parameter value exceeds the API calling range. For example, an enumerated value exceeds the defined range.

**Solution**

Pass parameter values that meet the requirements in the API.