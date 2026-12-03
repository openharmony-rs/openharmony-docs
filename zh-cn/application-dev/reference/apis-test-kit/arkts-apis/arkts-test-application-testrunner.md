# @ohos.application.testRunner

TestRunner模块提供了框架测试的能力。包括准备单元测试环境、运行测试用例。
 如果您想实现自己的单元测试框架，您必须继承这个类并覆盖它的所有方法。

> **说明：**
 >
 > 本模块接口仅可在<!--RP1-->[单元测试框架](../../../application-test/unittest-guidelines.md)<!--RP1End-->中使用。



## 导入模块

```TypeScript
import { TestRunner } from '@kit.TestKit';
```

## 汇总

### 接口

| 名称 | 说明 |
| --- | --- |
| [TestRunner](arkts-test-application-testrunner-testrunner-i.md) | TestRunner模块提供了框架测试的能力。包括准备单元测试环境、运行测试用例。如果您想实现自己的单元测试框架，您必须继承这个类并覆盖它的所有方法。 |

### 类型

| 名称 | 说明 |
| --- | --- |
| [OnStopFn](arkts-test-onstopfn-t.md) | 当测试完成时，系统会在测试环境退出前触发该回调。 |
