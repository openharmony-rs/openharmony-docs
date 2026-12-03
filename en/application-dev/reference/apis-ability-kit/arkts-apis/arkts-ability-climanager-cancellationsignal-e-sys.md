# CancellationSignal (System API)

```TypeScript
enum CancellationSignal
```

Enumerates the cancellation signals that can be sent to a CLI tool process. The values are aligned with the Linux signal values.

**Since:** 26.1.0

<!--Device-cliManager-enum CancellationSignal--><!--Device-cliManager-enum CancellationSignal-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

**System API:** This is a system API.

## SIGINT

```TypeScript
SIGINT = 2
```

Interrupt signal. This is the default signal sent by [cancelSession](arkts-ability-climanager-cancelsession-f-sys.md) when no signal is specified.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-CancellationSignal-SIGINT = 2--><!--Device-CancellationSignal-SIGINT = 2-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

**System API:** This is a system API.

## SIGTERM

```TypeScript
SIGTERM = 15
```

Termination signal.

**Since:** 26.1.0

**Model restriction:** This API can be used only in the stage model.

<!--Device-CancellationSignal-SIGTERM = 15--><!--Device-CancellationSignal-SIGTERM = 15-End-->

**System capability:** SystemCapability.Ability.AgentRuntime.Core

**System API:** This is a system API.
