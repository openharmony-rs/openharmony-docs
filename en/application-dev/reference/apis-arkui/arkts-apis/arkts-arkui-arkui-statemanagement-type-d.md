# @Type

```TypeScript
export declare const Type: TypeDecorator
```

**\@Type** is used in [state management V2](../../../ui/state-management/arkts-state-management-overview.md#state-management-v2) to ensure that the complex types of properties are not lost during class serialization. When persistence capabilities such as [PersistenceV2](arkts-arkui-arkui-statemanagement-persistencev2-c.md) are used to serialize and deserialize complex class objects, the property type information of the classes may be lost. By using **\@Type** to mark the original type of a property, you can ensure that the complex type information of the property is correctly retained and restored during serialization. This is applicable to scenarios where complex objects need to be persisted or serialized, such as persistent storage of application states and cross-component complex data transfer.

For details, see [@Type Decorator: Marking the Types of the Class Property](../../../ui/state-management/arkts-new-type.md).

Marks the original type of a property, ensuring that the complex type information of the property is correctly retained and restored during serialization.

type: Original type of the class property to be marked. The value is the constructor of the corresponding class and must be the same as the type of the decorated property.

**Since:** 12

**Model restriction:** This API can be used only in the stage model.

**Atomic service API:** This API can be used in atomic services since API version 12.

<!--Device-unnamed-export declare const Type: TypeDecorator--><!--Device-unnamed-export declare const Type: TypeDecorator-End-->

**System capability:** SystemCapability.ArkUI.ArkUI.Full
