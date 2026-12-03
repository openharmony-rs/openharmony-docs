# @Require

```TypeScript
declare const Require: PropertyDecorator
```

The **\@Require** decorator validates whether [\@Prop](../../../ui/state-management/arkts-prop.md), [\@State](../../../ui/state-management/arkts-state.md), [\@Provide](../../../ui/state-management/arkts-provide-and-consume.md), [\@BuilderParam](../../../ui/state-management/arkts-builderparam.md), [\@Param](../../../ui/state-management/arkts-new-param.md), and regular variables (variables not decorated by any state decorator) require constructor input parameters. When a variable is decorated with **\@Require**, the parent component must pass the corresponding parameter when constructing the child component. Otherwise, a compile-time error is reported, thereby preventing runtime exceptions caused by missing parameters. This decorator is suitable for scenarios where mandatory parameters of a custom component must be properly initialized.

See the development guide: [\@Require Decorator: Validating Constructor Input Parameters](../../../ui/state-management/arkts-require.md).

> **NOTE:** 
> 
> Validation for **\@Prop** and **\@BuilderParam** is supported since API version 11.
> 
> Validation for **\@State**, **\@Provide**, **\@Param**, and regular variables (variables not decorated by
> any state decorator) is supported since API version 12.

**Since:** 11

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 11.

**Widget capability:** This API can be used in ArkTS widgets since API version 11.

<!--Device-unnamed-declare const Require: PropertyDecorator--><!--Device-unnamed-declare const Require: PropertyDecorator-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
