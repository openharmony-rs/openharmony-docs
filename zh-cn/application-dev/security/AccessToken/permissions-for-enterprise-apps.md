# 企业类应用可用权限

<!--Kit: Ability Kit-->
<!--Subsystem: Security-->
<!--Owner: @xia-bubai-->
<!--Designer: @linshuqing; @hehehe-li-->
<!--Tester: @leiyuqian-->
<!--Adviser: @zengyawen-->

<!--RP1-->
以下权限面向系统应用和企业类应用开放。

企业类应用包括企业普通应用和MDM（Mobile Device Management）设备管理应用。

企业类应用有以下特征：

- 仅在企业定制设备上运行，不会在普通消费者设备上运行。
- 分发类型分别为enterprise_normal（企业普通应用）和enterprise_mdm（MDM应用）。
<!--RP1End-->

企业类应用可参考[声明权限](declare-permissions.md)，申请以下权限。

> **注意：**
>
> 以下权限不支持自动签名，因此在调试和发布阶段，均需参照[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)的步骤，完成手动签名。

## ohos.permission.SET_FILE_GUARD_POLICY

允许应用下发文件管控策略。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：10

**变更信息**：API 10-14时，其权限级别为system_core，仅面向MDM应用开放；从API 14开始，权限级别变更为system_basic，开放范围变更为企业普通应用。

## ohos.permission.FILE_GUARD_MANAGER

允许应用进行公共目录扫描及设置文件扩展属性。

当前扩展属性包括文件密级、文件标签。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：10

**变更信息**：API 10-14时，其权限级别为system_core，仅面向MDM应用开放；从API 14开始，权限级别变更为system_basic，开放范围变更为企业普通应用。

## ohos.permission.FILE_GUARD_FILE_WRITE

允许企业应用修改文件。

获取该权限后，应用可以获取用户数据中指定文件的写权限，并修改文件。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：20

## ohos.permission.INTERACT_ACROSS_LOCAL_ACCOUNTS

允许应用跨系统本地账号交互。

<!--RP8--><!--RP8End-->

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：7

**变更信息**：API 7-13该权限仅向系统应用开放；从API 14开始，开放范围从系统应用变更为企业普通应用。

## ohos.permission.GET_LOCAL_ACCOUNT_IDENTIFIERS

允许应用查询指定或所有本地账号的身份标识（如名称、ID）。

获取该权限后，应用可查询系统中指定或所有本地账号的身份标识。基于获取的身份标识，应用可进一步访问或管理目标本地账号。

<!--RP13--><!--RP13End-->

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：General

**起始版本**：26.0.0

## ohos.permission.GET_RUNNING_INFO

允许应用获取运行态信息。

可获取其他应用的运行态信息，包括Ability、Extension、Application的信息。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：7

**变更信息**：API 7-13该权限仅向系统应用开放；从API 14开始，开放范围从系统应用变更为企业普通应用。

## ohos.permission.RUNNING_STATE_OBSERVER

允许应用监听应用状态。

获取该权限后，可注册应用状态监听器。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：7

**变更信息**：API 7-13该权限仅向系统应用开放；从API 14开始，开放范围从系统应用变更为企业普通应用。

## ohos.permission.GET_BUNDLE_INFO_PRIVILEGED

允许查询应用的基本信息和其他敏感信息。

如应用包名、版本等信息。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：7

**变更信息**：API 7-13该权限仅向系统应用开放；从API 14开始，开放范围从系统应用变更为企业普通应用。

## ohos.permission.GET_WIFI_CONFIG

允许应用获取Wi-Fi的配置信息。

该权限允许应用获取SSID、PSK、加密方式等Wi-Fi配置的相关信息。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

**支持设备**：Phone | PC/2in1 | Tablet | TV | Wearable | Car

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：8

**变更信息**：API 8-14该权限仅向系统应用开放；从API 15开始，开放范围从系统应用变更为企业普通应用。

## ohos.permission.SET_WIFI_CONFIG

允许应用配置Wi-Fi信息。

该权限允许应用添加、删除Wi-Fi，以及修改Wi-Fi的配置信息。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

**支持设备**：Phone | PC/2in1 | Tablet | TV | Wearable | Car

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：8

**变更信息**：API 8-14该权限仅向系统应用开放；从API 15开始，开放范围变更为企业普通应用。

## ohos.permission.GET_DOMAIN_ACCOUNTS

允许应用查询域账号信息。

<!--RP12--><!--RP12End-->

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：10

**变更信息**：API 10-13该权限仅向系统应用开放；从API 14开始，开放范围变更为企业普通应用。

## ohos.permission.QUERY_AUDIT_EVENT

允许企业安全类应用查询安全审计事件。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：12

**变更信息**：API 12-13该权限仅面向MDM应用开放；从API 14开始，开放范围从MDM应用变更为企业普通应用。

## ohos.permission.KILL_APP_PROCESSES

允许系统应用结束其他应用进程。

获取权限后，可终止其他正在运行中的应用，允许它在必要时对系统中的进程进行管理和控制。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：12

**变更信息**：API 12-13该权限仅向系统应用开放；从API 14开始，开放范围从系统应用变更为企业普通应用。

## ohos.permission.MANAGE_ENTERPRISE_WIFI_CONNECTION

允许应用管理Wi-Fi的连接。

获取该权限后，可执行开启/关闭、连接、断开Wi-Fi等操作。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

**是否支持证书授权**：true

**起始版本**：15

## ohos.permission.ACCESS_ENTERPRISE_USER_TRUSTED_CERT

允许应用管理企业设备的用户CA证书。

在企业设备上企业应用使用私有的CA证书认证企业服务器时，该权限用于允许企业应用把私有CA证书安装到企业设备上，并对安装的CA证书进行管理操作。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：18

## ohos.permission.MANAGE_NET_FIREWALL

允许系统应用配置防火墙规则。

当前仅2in1设备应用可申请此权限。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：12

**变更信息**：API 12-14该权限仅向系统应用开放；从API 15开始，开放范围变更为企业普通应用。

## ohos.permission.GET_NET_FIREWALL

允许系统应用查询防火墙规则和查询防火墙拦截记录。

当前仅2in1设备应用可申请此权限。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：12

**变更信息**：API 12-14该权限仅向系统应用开放；从API 15开始，开放范围变更为企业普通应用。

## ohos.permission.GET_DOMAIN_ACCOUNT_SERVER_CONFIGS

允许应用获取域账号服务器配置。

<!--RP9--><!--RP9End-->

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：18

## ohos.permission.MANAGE_DOMAIN_ACCOUNT_SERVER_CONFIGS

允许应用管理域账号服务器配置。

<!--RP10--><!--RP10End-->

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：18

## ohos.permission.MANAGE_DOMAIN_ACCOUNTS

允许应用管理域账号。

<!--RP11--><!--RP11End-->

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：18

## ohos.permission.GET_SIGNATURE_INFO

允许应用获取应用包的签名信息。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：18

## ohos.permission.VISIBLE_WINDOW_INFO

允许应用获取当前屏幕的可见窗口信息。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：18

## ohos.permission.kernel.AUTH_AUDIT_EVENT

允许企业安全应用阻断安全审计事件。

企业安全应用申请此权限后，可以阻断安全审计事件。这些事件包括文件创建、文件打开和文件删除等。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：20

## ohos.permission.SUPPORT_APP_SERVICE_EXTENSION

允许应用作为AppServiceExtension被拉起。

获取此权限后，应用可作为AppServiceExtension被同应用或同在"appidentifierAllowList"配置中的应用拉起或连接。

从API版本26.1.0开始，此权限不再开放申请。建议MDM应用申请[ohos.permission.SUPPORT_APP_SERVICE_EXTENSION_ADVANCED](permissions-for-mdm-apps.md#ohospermissionsupport_app_service_extension_advanced)。已获授此权限的应用可继续在PC/2in1设备上使用。

<!--RP14--><!--RP14End-->

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：20

## ohos.permission.ENTERPRISE_MANAGE_EAP

允许企业网络安全软件在EAP报文中新增私有信息。

获取此权限后，允许企业网络安全软件获取802.1x报文并新增信息，完成定制化认证需求。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：20

## ohos.permission.SUPPORT_INSTALL_ON_U1

允许企业普通应用安装在特定用户下。

特定用户是支持应用单例运行的用户。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：20

## ohos.permission.QUERY_LOCAL_WORKSPACES

允许企业普通应用查询工作空间和不允许删除的空间列表。

获取此权限后，可查询工作空间的基本信息，以及哪些空间已被设置成不可删除。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：20

## ohos.permission.SET_NET_EXT_ATTRIBUTE

允许应用设置网络扩展属性。

获取该权限后，应用可以通过API为网络设置扩展属性以标识网络是内部网络还是外部网络。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：20

## ohos.permission.MANAGE_ANTIVIRUS

允许企业应用管理防病毒软件。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：20

## ohos.permission.REGISTER_ANTIVIRUS

允许企业防病毒软件向系统注册、更新基本信息。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：20

## ohos.permission.CALL_TPM_CMD

允许应用调用TPM（Trusted Platform Module）命令。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：20

## ohos.permission.ENTERPRISE_WORKSPACES_EVENT_SUBSCRIBE

允许企业应用订阅企业数字空间相关事件。

获取此权限后，可以通过spaceManager.subscribeEvent和spaceManager.unsubscribeEvent，订阅和取消订阅企业数字空间相关事件。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：20

## ohos.permission.SCAN_REMEDIATE_VIRUS

允许应用执行病毒扫描和处置操作。

此权限仅面向杀毒软件开放申请。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：24

## ohos.permission.sec.ACCESS_UDID

允许应用获取UDID。

UDID（Unified Device ID）是设备的唯一标识。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**起始版本**：7

**变更信息**：API 7-19该权限仅向系统应用开放；从API 20开始，开放范围从系统应用变更为企业普通应用。

## ohos.permission.ENTERPRISE_MANAGE_PRINT

允许企业应用调用打印管理接口。

获取该权限后，应用可更新打印状态及打印机信息。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：24

## ohos.permission.DLP_POLICY_MANAGER

允许企业普通应用通过数据防泄露能力管理透明加解密策略。

获取该权限后，应用可管理透明加解密策略，如指定其他应用的文件操作需透明加解密、指定对应的加解密算法等。

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：26.0.0

## ohos.permission.SUPPORT_CROSS_APP_EMBED_FOR_OA

允许应用跨应用拉起EmbeddedUIExtension。

<!--RP3--><!--RP3End-->

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：26.0.0

## ohos.permission.SUPPORT_NP_PLUGIN_FOR_WEB

允许应用释放插件库。

<!--RP4--><!--RP4End-->

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：26.0.0

## ohos.permission.kernel.LOAD_CERTSIGN_LIBRARY_FOR_WEB

允许应用加载二进制证书签名的插件库。

<!--RP5--><!--RP5End-->

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：26.0.0

## ohos.permission.ENTERPRISE_GET_INSTALLED_BUNDLE_LIST

允许企业普通应用获取已安装全量应用列表。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：26.0.0

## ohos.permission.kernel.TRAFFIC_FILTER

允许应用在网络流量路径内检查数据包并决定是否放行，以及将网络流量重定向到本地端口。

获取该权限后，应用可以： 

1. 以内联方式接入网络流量处理路径，对经过设备或系统的网络数据包进行实时检查、分析和策略判断。应用可以基于数据包的源地址、目标地址、端口、协议类型等，决定是否允许该流量继续传输、阻断连接、丢弃数据包、修改数据包，或执行告警、记录日志等安全处置操作。 
2. 将特定网络流量重定向到本地指定端口，由本地安全代理、代理服务、检测引擎或策略执行组件进行进一步处理。例如，可用于恶意流量检测、入侵防护、数据防泄露、访问控制、威胁分析、内容过滤、企业合规审计等场景。

<!--RP6--><!--RP6End-->

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：26.0.0

 ## ohos.permission.ENTERPRISE_MANAGE_BACKUP
 
允许应用使用备份还原能力。

获取该权限后，应用可以对用户数据和应用沙箱数据进行备份和还原操作。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：26.0.1

## ohos.permission.GET_AUDIO_ADAPTER_INFO

允许企业类应用获取音频声卡信息。

<!--RP7--><!--RP7End-->

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：26.1.0

## ohos.permission.ENTERPRISE_MANAGE_DISK

允许企业普通应用查询本地磁盘硬件信息。

获取该权限后，应用可查询本地磁盘的相关敏感信息，如磁盘运转时间、磁盘启停次数等，帮助企业管理员监控磁盘健康状态。

<!--RP2--><!--RP2End-->

**权限级别**：system_basic

**授权方式**：系统授权（system_grant）

<!--Del-->
**是否支持证书授权**：true<!--DelEnd-->

**支持设备**：PC/2in1

**起始版本**：26.1.0