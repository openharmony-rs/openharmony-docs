# Querier（系统接口）

```TypeScript
interface Querier
```

Definition callback of receiving the query data.

**起始版本：** 12

<!--Device-securityGuard-interface Querier--><!--Device-securityGuard-interface Querier-End-->

**系统能力：** SystemCapability.Security.SecurityGuard

**系统接口：** 此接口为系统接口。

## 导入模块

```TypeScript
import { securityGuard } from '@ohos.security.securityGuard';
```

## onComplete

```TypeScript
onComplete: () => void
```

Triggered when data is complete.

**类型：** () =&gt; void

**起始版本：** 12

<!--Device-Querier-onComplete: () => void--><!--Device-Querier-onComplete: () => void-End-->

**系统能力：** SystemCapability.Security.SecurityGuard

**系统接口：** 此接口为系统接口。

## onError

```TypeScript
onError: (message: string) => void
```

Triggered when error.

**类型：** (message: string) =&gt; void

**起始版本：** 12

<!--Device-Querier-onError: (message: string) => void--><!--Device-Querier-onError: (message: string) => void-End-->

**系统能力：** SystemCapability.Security.SecurityGuard

**系统接口：** 此接口为系统接口。

## onQuery

```TypeScript
onQuery: (events: Array<SecurityEvent>) => void
```

Triggered when data is returned.

**类型：** (events: Array&lt;[SecurityEvent](arkts-securityguardsystem-securityguard-securityevent-i-sys.md)&gt;) =&gt; void

**起始版本：** 12

<!--Device-Querier-onQuery: (events: Array<SecurityEvent>) => void--><!--Device-Querier-onQuery: (events: Array<SecurityEvent>) => void-End-->

**系统能力：** SystemCapability.Security.SecurityGuard

**系统接口：** 此接口为系统接口。
