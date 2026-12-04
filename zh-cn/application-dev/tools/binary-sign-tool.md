# 二进制签名工具
<!--Kit: Common-->
<!--Subsystem: Security-->
<!--Owner: @zhanganxiang-->
<!--Designer: @renzehua; @huangjieliang; @zhanganxiang-->
<!--Tester: @rongwei-->
<!--Adviser: @zengyawen-->

Binary Sign Tool（二进制签名工具），用于对二进制文件进行代码签名，支持通过命令行的方式对标准ELF文件进行代码签名或打印已签名ELF的权限、证书信息。

## 命令行工具获取

- 支持运行在Linux平台的工具：下载最新的[Command Line Tools](command-line-tools-overview.md)，可以在SDK库openHarmony/toolchains/lib中找到，文件名为binary-sign-tool。

- 支持运行在OpenHarmony PC/2in1平台的工具：从应用商店下载安装DevBox软件，无需额外配置，即可在终端窗口中执行binary-sign-tool命令。

- 支持运行在Java平台的工具：下载API 24及以上版本的[Command Line Tools](command-line-tools-overview.md)，可以在SDK库openHarmony/toolchains/lib中找到，文件名为binary-sign-tool.jar。此工具运行要求JDK 8及以上版本。

## 二进制签名工具命令列表

| 命令          | 描述                                                         |
| ------------- | ------------------------------------------------------------ |
| help          | 帮助命令，用于查询工具支持的命令信息。                         |
| sign          | 二进制文件签名。                   |
| display-sign  | 打印文件签名证书信息。             |

## 帮助命令（help）

```bash
# Java版本命令样例：
java -jar binary-sign-tool.jar -help

# C++版本命令样例：
binary-sign-tool -help
```

## 签名命令（sign）

使用证书签名或自签名方式对二进制文件进行签名<!--RP1--><!--RP1End-->。

**命令参数列表**

| 参数             | 参数说明               |
| ---------------- | ---------------------- |
| -keyAlias        | 密钥别名，证书签名时必填，不区分大小写。    |
| -keyPwd          | 密钥口令，可选项。 |
| -appCertFile     | 签名证书文件（证书链，顺序为实体证书-中间CA证书-根证书），证书签名时必填。  |
| -signAlg         | 签名算法，证书签名时必填，包括SHA256withECDSA或SHA384withECDSA。 |
| -keystoreFile    | 密钥库文件，证书签名时必填。 |
| -keystorePwd     | 密钥库口令，可选项。 |
| -inFile          | 输入的原始elf文件，必填项。    |
| -outFile         | 输出签名后文件，必填项。 |
| -moduleFile      | 权限module.json文件，可选项。     |
| -selfSign        | 是否自签名模式，1表示自签名，0表示证书签名，默认为0，可选项。 |
| -skipCodeSign    | 是否跳过代码签名，true表示跳过，false表示不跳过，默认为false，可选项。不可与-selfSign 1同时使用。<br>从API版本26.1.0开始，支持该参数。 |
| -quiet           | 是否启用安静模式，true表示启用，false表示不启用，默认为false，可选项。<br>从API版本26.1.0开始，支持该参数。 |

**示例**：

```bash
# 1. 使用证书对二进制文件签名
# 注意：keyAlias,appCertFile,keystoreFile,keyPwd,keystorePwd替换为自己的证书和密钥
# Java版本命令样例：
java -jar binary-sign-tool.jar sign -keyAlias "test" -signAlg "SHA256withECDSA" -appCertFile "test.cer" -inFile "unsigned-elf" -keystoreFile "test.p12" -outFile "signed-elf" -keyPwd "123456" -keystorePwd "123456" -moduleFile "module.json"

# C++版本命令样例：
binary-sign-tool sign -keyAlias "test" -signAlg "SHA256withECDSA" -appCertFile "test.cer" -inFile "unsigned-elf" -keystoreFile "test.p12" -outFile "signed-elf" -keyPwd "123456" -keystorePwd "123456" -moduleFile "module.json"

# 2. 自签名模式对二进制文件签名
# Java版本命令样例：
java -jar binary-sign-tool.jar sign -inFile "unsigned-elf" -outFile "signed-elf" -selfSign "1"

# C++版本命令样例：
binary-sign-tool sign -inFile "unsigned-elf" -outFile "signed-elf" -selfSign "1"

# 3. 跳过代码签名，仅写入权限段
# Java版本命令样例：
java -jar binary-sign-tool.jar sign -inFile "unsigned-elf" -outFile "signed-elf" -moduleFile "module.json" -skipCodeSign "true"

# C++版本命令样例：
binary-sign-tool sign -inFile "unsigned-elf" -outFile "signed-elf" -moduleFile "module.json" -skipCodeSign "true"

# 4. 安静模式签名，仅输出最终结果
# Java版本命令样例：
java -jar binary-sign-tool.jar sign -inFile "unsigned-elf" -outFile "signed-elf" -selfSign "1" -quiet "true"

# C++版本命令样例：
binary-sign-tool sign -inFile "unsigned-elf" -outFile "signed-elf" -selfSign "1" -quiet "true"

# 执行结果
sign success.
```

## 打印文件签名和权限信息命令（display-sign）

**命令参数列表**

| 参数             | 参数说明               |
| ---------------- | ---------------------- |
| -inFile          | 输入的elf文件，必填项。    |

**示例**：

```bash
# Java版本命令样例：
java -jar binary-sign-tool.jar display-sign -inFile "signed-elf"

# C++版本命令样例：
binary-sign-tool display-sign -inFile "signed-elf"

# 执行结果 
# 权限信息输出
# 1. 无权限段
permission is not found
# 2. 权限段为空
permission is empty
# 3. 输出权限信息
# （JSON格式内容）
# 签名信息输出
# 1. 无代码签名
code signature is not found
# 2. 自签名模式
code signature is self-sign
# 3. 输出签名证书链信息
```

## 错误信息

### FILE_NOT_FOUND

**错误描述**

执行命令，报错提示：`ERROR - FILE_NOT_FOUND, code: -102. Details: The 'test.p12' file does not exist or the path is invalid, parameter name '-keystoreFile'`

**可能原因**

输入文件不存在或路径不正确。

**处理步骤**

检查输入文件路径或文件名是否正确。

### COMMAND_PARAM_ERROR

**错误描述**

执行命令，报错提示：`ERROR - COMMAND_PARAM_ERROR, code: -107. Details: 'sign' Parameters error, Param key - value must in pairs`

**可能原因**

1. 粘贴命令时，多粘贴了一段内容，导致出现COMMAND_PARAM_ERROR错误。
2. 填写命令时，如果最后一个参数的value值未填写，将导致COMMAND_PARAM_ERROR错误。

**处理步骤**

检查并修正命令中的多余或错误部分。

### KEY_PASSWORD_ERROR

**错误描述**

执行命令，报错提示：`ERROR - KEY_PASSWORD_ERROR, code: -114. Details: 'test' keypair password error`

**可能原因**

当密钥对密码错误时，会导致KEY_PASSWORD_ERROR错误。

**处理步骤**

检查命令中的密码参数是否正确。确保访问不同密钥库时，填写各自的密钥对密码。

### NOT_SUPPORT_ERROR

**错误描述**

执行命令，报错提示：`ERROR - NOT_SUPPORT_ERROR, code: -104. Details: Not support file: ./test.p12`

**可能原因**

填写错误的密钥库文件类型会导致NOT_SUPPORT_ERROR错误。

**处理步骤**

确保密钥库文件的后缀为 `.p12`。

### KEY_ALIAS_ERROR

**错误描述**

执行命令，报错提示：`ERROR - KEY_ALIAS_ERROR, code: -109. Details: keyAlias: 'xxx' is not exist in xxx.p12`

**可能原因**

密钥库文件中不存在指定的密钥别名，将导致KEY_ALIAS_ERROR错误。

**处理步骤**

1. 检查-keystoreFile指定的密钥库文件是否正确。
2. 检查-keyAlias指定的密钥别名在密钥库中是否存在，可使用jdk工具keytool查看密钥库内容：`keytool -list -keystore xxx.p12`。

### SIGN_ERROR

**错误描述**

执行命令后，报错提示：`ERROR - SIGN_ERROR, code: -105. Details: No certificates configured for sign`

**可能原因**

签名密钥与实体证书不匹配。

**处理步骤**

1. 检查keyAlias密钥是否使用正确。
2. 检查appCertFile是否使用正确，确保密钥与证书匹配。
