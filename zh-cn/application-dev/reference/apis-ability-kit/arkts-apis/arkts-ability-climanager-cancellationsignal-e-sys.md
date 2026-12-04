# CancellationSignal（系统接口）

```TypeScript
enum CancellationSignal
```

可发送给CLI工具进程的取消信号枚举。取值与Linux信号值对齐。

**起始版本：** 26.1.0

<!--Device-cliManager-enum CancellationSignal--><!--Device-cliManager-enum CancellationSignal-End-->

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**系统接口：** 此接口为系统接口。

## SIGINT

```TypeScript
SIGINT = 2
```

中断信号。当未指定信号时，[cancelSession](arkts-ability-climanager-cancelsession-f-sys.md)默认发送该信号。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-CancellationSignal-SIGINT = 2--><!--Device-CancellationSignal-SIGINT = 2-End-->

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**系统接口：** 此接口为系统接口。

## SIGTERM

```TypeScript
SIGTERM = 15
```

终止信号。

**起始版本：** 26.1.0

**模型约束：** 此接口仅可在Stage模型下使用。

<!--Device-CancellationSignal-SIGTERM = 15--><!--Device-CancellationSignal-SIGTERM = 15-End-->

**系统能力：** SystemCapability.Ability.AgentRuntime.Core

**系统接口：** 此接口为系统接口。
