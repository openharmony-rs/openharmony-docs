# Switching Between Input Methods
<!--Kit: IME Kit-->
<!--Subsystem: MiscServices-->
<!--Owner: @codexu62-->
<!--Designer: @zhaolinglan-->
<!--Tester: @murphy84-->
<!--Adviser: @zhang_yixin13-->
<!-- md-trans-meta sourceCommit=cd16676ed721192d4cddfbc3644af474f25e5e51 translatedAt=2026-12-03T06:44:54.368Z nl=1 -->

You can use the APIs of the input method framework service to easily switch between input methods and input method subtypes.

> **NOTE**
>
> 1. The following APIs can be called only in the current input method application.
>
> 2. This example assumes that an input method application has been executed. For details about how to implement an input method application, see [Implementing an Input Method Application](./inputmethod-application-guide.md).

## Switching Between Input Method Subtypes

1. In the input method application in use, call [switchCurrentInputMethodSubtype](../reference/apis-ime-kit/js-apis-inputmethod.md#inputmethodswitchcurrentinputmethodsubtype9) with the target [InputMethodSubtype](../reference/apis-ime-kit/js-apis-inputmethod-subtype.md#inputmethodsubtype) to switch to another subtype of the current input method.

   <!-- @[input_case_input_switchInputMethodgetInputMethods](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/KikaInputMethod/entry/src/main/ets/components/Submenu.ets) -->
   
   ``` TypeScript
   async switchCurrentInputMethodSubtype(item: InputMethodSubtype) {
     try {
       let isSuccess = await inputMethod.switchCurrentInputMethodSubtype(item);
       if (isSuccess) {
         this.currentInputMethodSubtype = inputMethod.getCurrentInputMethodSubtype().id;
       }
     } catch (err) {
       let error: BusinessError = err as BusinessError;
       console.error(`SwitchCurrentInputMethodSubtype error: ${error.code} ${error.message}`);
     }
   }
   ```


2. Register a listener in the input method application for subtype changes, so as to load a subtype-specific soft keyboard UI.

   <!-- @[input_case_input_KeyboardControllersetSubtype](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/KikaInputMethod/entry/src/main/ets/InputMethodExtensionAbility/model/KeyboardController.ets) -->
   
   ``` TypeScript
   // Register a listener in the input method application for subtype changes.
   inputMethodAbility.on('setSubtype', (inputMethodSubtype: InputMethodSubtype) => {
     if (inputMethodSubtype.id === 'InputMethodExtAbility') {
       AppStorage.setOrCreate('subtypeChange', CustomInputMethodSubtype.english);
     }
     if (inputMethodSubtype.id === 'InputMethodExtAbility1') {
       AppStorage.setOrCreate('subtypeChange', CustomInputMethodSubtype.chinese);
     }
   });
   ```

## Switching Between Input Methods

In the input method application in use, call [switchInputMethod](../reference/apis-ime-kit/js-apis-inputmethod.md#inputmethodswitchinputmethod9) with the target [InputMethodProperty](../reference/apis-ime-kit/js-apis-inputmethod.md#inputmethodproperty8) to switch to another input method.

   <!-- @[input_case_input_switchInputMethod](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/KikaInputMethod/entry/src/main/ets/components/Submenu.ets) -->

   ``` TypeScript
   async switchInputMethod(item: string) {
     try {
       this.inputMethods = await inputMethod.getSetting().getInputMethods(true); // Obtain the list of enabled input methods.
       let currentInputMethod = inputMethod.getCurrentInputMethod(); // Obtain the current input method.
       for (let i = 0; i < this.inputMethods.length; i++) {
         if (this.inputMethods[i].name === item && item != currentInputMethod.name) { // Switch only if this is the target input method and is not the current input method.
           await inputMethod.switchInputMethod(this.inputMethods[i]);
           this.currentInputMethodName = inputMethod.getCurrentInputMethod().name; // Update the current input method.
           this.currentInputMethodSubtype = inputMethod.getCurrentInputMethodSubtype().id; // Update the current subtype.
         }
       }
     } catch (err) {
       let error = err as BusinessError;
       console.error(`switchInputMethod catch error: ${error.code} ${error.message}`);
     }
   }
   ```

## Switching Between Input Methods and Subtypes

In the input method application in use, call [switchCurrentInputMethodAndSubtype](../reference/apis-ime-kit/js-apis-inputmethod.md#inputmethodswitchcurrentinputmethodandsubtype9) with the target [InputMethodProperty](../reference/apis-ime-kit/js-apis-inputmethod.md#inputmethodproperty8) and [InputMethodSubtype](../reference/apis-ime-kit/js-apis-inputmethod-subtype.md#inputmethodsubtype) to switch to the specified subtype of another input method.

   <!-- @[input_case_input_switchInputMethodAndSubtype](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/InputMethod/KikaInputMethod/entry/src/main/ets/components/Submenu.ets) -->
   
   ``` TypeScript
   async switchInputMethodAndSubtype(targetProperty: inputMethod.InputMethodProperty, subtype: InputMethodSubtype) {
     try {
       let isSuccess = await inputMethod.switchCurrentInputMethodAndSubtype(targetProperty, subtype); // Switch to the specified subtype of the target input method.
       if (isSuccess) {
         this.currentInputMethodName = inputMethod.getCurrentInputMethod().name; // Update the current input method.
         this.currentInputMethodSubtype = inputMethod.getCurrentInputMethodSubtype().id; // Update the current subtype.
       }
     } catch (err) {
       let error: BusinessError = err as BusinessError;
       console.error(`Failed to switchInputMethodAndSubtype, code: ${error.code}, message: ${error.message}`);
     }
   }
   ```
