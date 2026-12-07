# ArkTS卡片使用方开发指导（仅对系统应用开放）
<!--Kit: Form Kit-->
<!--Subsystem: Ability-->
<!--Owner: @Qian-Win-->
<!--Designer: @cx983299475-->
<!--Tester: @mahailong123456-->
<!--Adviser: @HelloShuo-->

## 卡片概述

卡片是一种界面展示形式，可以将应用的重要信息或操作前置到卡片，以达到服务直达，减少体验层级的目的。

卡片常用于嵌入到其他应用（当前只支持系统应用）中作为其界面的一部分显示，并支持拉起页面，发送消息等基础的交互功能。卡片使用方负责显示卡片。

- 卡片的基本概念：

  - 卡片提供方：提供卡片显示内容原子化服务，控制卡片的显示内容、控件布局以及控件点击事件。
  
  - 卡片使用方：显示卡片内容的宿主应用，控制卡片在宿主中展示的位置。
  
  - 卡片管理服务：用于管理系统中所添加卡片的常驻代理服务，包括卡片对象的管理与使用，以及卡片周期性刷新等。
  
   ![formHostModule](./figures/widget-host-development-guide-1.png)

## 场景介绍

卡片使用方开发，即基于Stage模型的卡片使用方开发，主要指导如下：

- 卡片组件FormComponent的使用。
- 通过formHost模块提供的卡片使用方相关接口操作卡片的删除、更新等行为。

## 卡片组件

提供卡片组件，实现卡片的显示功能。详情见[FormComponent](../reference/apis-arkui/arkui-ts/ts-basic-components-formcomponent-sys.md)。

> **说明：**
>
> - 该组件从API Version 7开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。
>
> - 该组件为卡片组件的使用方。
>
> - 该组件使用需要具有系统签名。
>
> - 本模块为系统接口。

通过卡片组件成功添加卡片时，会调用到卡片提供方FormExtensionAbility中的[onAddForm](../reference/apis-form-kit/js-apis-app-form-formExtensionAbility.md#formextensionabilityonaddform)方法。

### 临时卡片和常态卡片

通过卡片组件的temporary字段配置卡片类型：`true`为临时卡片，`false`为常态卡片。

- **常态卡片**：由卡片管理服务持久化保存的卡片。使用方进程退出时保留，卡片管理服务重启后从数据库恢复，如添加到桌面的卡片。使用方不再使用的卡片，需调用[formHost.deleteForm](../reference/apis-form-kit/js-apis-app-form-formHost-sys.md#formhostdeleteform)主动删除，否则将常驻内存。

- **临时卡片**：卡片管理服务不持久化保存的卡片。在卡片使用方进程存活期间不会自动销毁，需在卡片不再使用时调用[formHost.deleteForm](../reference/apis-form-kit/js-apis-app-form-formHost-sys.md#formhostdeleteform)主动删除；仅在卡片使用方进程退出时由卡片管理服务自动清理，若不主动删除将常驻内存。

> **说明：**
>
> 卡片管理服务重启后，临时卡片会被删除，且对应卡片ID不会通知到卡片提供方。因此：
> - **卡片使用方**：若需将临时卡片保留为常态卡片，应在进程退出前调用[formHost.castToNormalForm](../reference/apis-form-kit/js-apis-app-form-formHost-sys.md#formhostcasttonormalform)转换。
> - **卡片提供方**：需自行清理长时间未删除的临时卡片；若使用方已将临时卡片转为常态卡片，提供方需同步更新记录，防止清理时误删已转换的卡片信息。
>
> 此外，系统对可添加的卡片数量有一定限制，具体配额上限请参考卡片的[约束与限制](formkit-overview.md#约束与限制)。

## formHost接口

formHost提供一系列的卡片使用方接口，来操作卡片的更新、删除等行为，具体的API介绍详见[@ohos.app.form.formHost (formHost)(系统接口)](../reference/apis-form-kit/js-apis-app-form-formHost-sys.md)。

## 卡片使用方示例

   ArkTS-Dyn示例：
<!-- @[form_host_index](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Form/FormHost/entry/src/main/ets/pages/Index.ets) --> 

``` TypeScript
import { HashMap, HashSet } from '@kit.ArkTS';
import { formHost, formInfo, formObserver } from '@kit.FormKit';
import { bundleMonitor } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

const TAG: string = 'FormHost';
const DOMAIN_NUMBER: number = 0xFF00;

@Entry
@Component
struct formHostSample {
  // 卡片尺寸枚举。
  static FORM_DIMENSIONS_MAP = [
    '1*2',
    '2*2',
    '2*4',
    '4*4',
    '1*1',
    '6*4',
    '2*1',
    '4*2',
  ]
  // 模拟卡片尺寸。
  static FORM_SIZE = [
    [120, 60], // 1*2
    [120, 120], // 2*2
    [240, 120], // 2*4
    [240, 240], // 4*4
    [60, 60], // 1*1
    [240, 360],// 6*4
    [60, 120], // 2*1
    [120, 240], // 4*2
  ]
  // 请将$r('app.string.Host')替换为实际资源文件，在本示例中该资源文件的value值为"卡片使用方"
  @State message: Resource | string = $r('app.string.Host');
  formCardHashMap: HashMap<string, formInfo.FormInfo> = new HashMap();
  @State showFormPicker: boolean = false;
  // 请将$r('app.string.formOperation')替换为实际资源文件，在本示例中该资源文件的value值为"卡片操作"
  @State operation: Resource | string = $r('app.string.formOperation');
  @State index: number = 2;
  @State space: number = 8;
  @State arrowPosition: ArrowPosition = ArrowPosition.END;
  formIds: HashSet<string> = new HashSet();
  currentFormKey: string = '';
  focusFormInfo: formInfo.FormInfo = {
    bundleName: '',
    moduleName: '',
    abilityName: '',
    name: '',
    displayName: '',
    displayNameId: 0,
    description: '',
    descriptionId: 0,
    type: formInfo.FormType.eTS,
    jsComponentName: '',
    colorMode: -1,
    isDefault: false,
    updateEnabled: false,
    formVisibleNotify: true,
    scheduledUpdateTime: '',
    formConfigAbility: '',
    updateDuration: 0,
    defaultDimension: 6,
    supportDimensions: [],
    supportedShapes: [],
    customizeData: {},
    isDynamic: false,
    transparencyEnabled: false
  }
  formInfoRecord: TextCascadePickerRangeContent[] = [];
  // 请将$r('app.string.formType')替换为实际资源文件，在本示例中该资源文件的value值为"卡片类型"
  pickerBtnMsg: Resource | string = $r('app.string.formType');
  @State showForm: boolean = true;
  @State selectFormId: string = '0';
  @State pickDialogIndex: number = 0;

  aboutToAppear(): void {
    try {
      // 检查系统是否准备好。
      formHost.isSystemReady().then(() => {
        hilog.info(DOMAIN_NUMBER, TAG, 'formHost isSystemReady success');

        // 订阅通知卡片不可见的事件和卡片可见通知事件。
        let notifyInvisibleCallback = (data: formInfo.RunningFormInfo[]) => {
          hilog.info(DOMAIN_NUMBER, TAG, `form change invisibility, data: ${JSON.stringify(data)}`);
        }
        let notifyVisibleCallback = (data: formInfo.RunningFormInfo[]) => {
          hilog.info(DOMAIN_NUMBER, TAG, `form change visibility, data: ${JSON.stringify(data)}`);
        }
        formObserver.on('notifyInvisible', notifyInvisibleCallback);
        formObserver.on('notifyVisible', notifyVisibleCallback);

        // 注册监听应用的安装事件。
        try {
          bundleMonitor.on('add', (bundleChangeInfo) => {
            hilog.info(DOMAIN_NUMBER, TAG,
              `bundleName : ${bundleChangeInfo.bundleName} userId : ${bundleChangeInfo.userId}`);
            this.getAllBundleFormsInfo();
          })
        } catch (errData) {
          let message = (errData as BusinessError).message;
          let errCode = (errData as BusinessError).code;
          hilog.error(DOMAIN_NUMBER, TAG, `errData is errCode:${errCode}  message:${message}`);
        }
        // 注册监听应用的更新事件。
        try {
          bundleMonitor.on('update', (bundleChangeInfo) => {
            hilog.info(DOMAIN_NUMBER, TAG,
              `bundleName : ${bundleChangeInfo.bundleName} userId : ${bundleChangeInfo.userId}`);
            this.getAllBundleFormsInfo();
          })
        } catch (errData) {
          let message = (errData as BusinessError).message;
          let errCode = (errData as BusinessError).code;
          hilog.error(DOMAIN_NUMBER, TAG, `errData is errCode:${errCode}  message:${message}`);
        }
        // 注册监听应用的卸载事件。
        try {
          bundleMonitor.on('remove', (bundleChangeInfo) => {
            hilog.info(DOMAIN_NUMBER, TAG,
              `bundleName : ${bundleChangeInfo.bundleName} userId : ${bundleChangeInfo.userId}`);
            this.getAllBundleFormsInfo();
          })
        } catch (errData) {
          let message = (errData as BusinessError).message;
          let errCode = (errData as BusinessError).code;
          hilog.error(DOMAIN_NUMBER, TAG, `errData is errCode:${errCode}  message:${message}`);
        }
      }).catch((error: BusinessError) => {
        hilog.error(DOMAIN_NUMBER, TAG, `error, code: ${error.code}, message: ${error.message}`);
      });
    } catch (error) {
      hilog.error(DOMAIN_NUMBER, TAG,
        `catch error, code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
    }
  }

  aboutToDisappear(): void {
    // 删除所有卡片。
    this.formIds.forEach((id) => {
      hilog.info(DOMAIN_NUMBER, TAG, 'delete all form');
      formHost.deleteForm(id).then(() => {
        hilog.info(DOMAIN_NUMBER, TAG, `formHost deleteForm success, formid: ${id}`);
      }).catch((error: BusinessError) => {
        hilog.error(DOMAIN_NUMBER, TAG, `formHost deleteForm failed, code: formid: ${id}, ${error.code}, message: ${error.message}`);
      });
    });
    // 注销监听应用的安装。
    try {
      bundleMonitor.off('add');
    } catch (errData) {
      let message = (errData as BusinessError).message;
      let errCode = (errData as BusinessError).code;
      hilog.error(DOMAIN_NUMBER, TAG, `errData is errCode:${errCode}  message:${message}`);
    }
    // 注销监听应用的更新。
    try {
      bundleMonitor.off('update');
    } catch (errData) {
      let message = (errData as BusinessError).message;
      let errCode = (errData as BusinessError).code;
      hilog.error(DOMAIN_NUMBER, TAG, `errData is errCode:${errCode}  message:${message}`);
    }
    // 注销监听应用的卸载。
    try {
      bundleMonitor.off('remove');
    } catch (errData) {
      let message = (errData as BusinessError).message;
      let errCode = (errData as BusinessError).code;
      hilog.error(DOMAIN_NUMBER, TAG, `errData is errCode:${errCode}  message:${message}`);
    }
    // 取消订阅通知卡片不可见和通知卡片可见事件。
    formObserver.off('notifyInvisible');
    formObserver.off('notifyVisible');
  }

  // 将所有卡片信息存入formHapRecordMap中。
  getAllBundleFormsInfo() {
    this.formCardHashMap.clear();
    this.showFormPicker = false;
    let formHapRecordMap: HashMap<string, formInfo.FormInfo[]> = new HashMap();
    this.formInfoRecord = [];
    formHost.getAllFormsInfo().then((formList: Array<formInfo.FormInfo>) => {
      hilog.info(DOMAIN_NUMBER, TAG, 'getALlFormsInfo size:' + formList.length);
      for (let formItemInfo of formList) {
        let formBundleName = formItemInfo.bundleName;
        if (formHapRecordMap.hasKey(formBundleName)) {
          formHapRecordMap.get(formBundleName).push(formItemInfo)
        } else {
          let formInfoList: formInfo.FormInfo[] = [formItemInfo];
          formHapRecordMap.set(formBundleName, formInfoList);
        }
      }
      for (let formBundle of formHapRecordMap.keys()) {
        let bundleFormInfo: TextCascadePickerRangeContent = {
          text: formBundle,
          children: []
        }
        let bundleFormList: formInfo.FormInfo[] = formHapRecordMap.get(formBundle);
        bundleFormList.forEach((formItemInfo) => {
          let dimensionName = formHostSample.FORM_DIMENSIONS_MAP[formItemInfo.defaultDimension - 1];
          bundleFormInfo.children?.push({ text: formItemInfo.name + '#' + dimensionName });
          this.formCardHashMap.set(formBundle + '#' + formItemInfo.name + '#' + dimensionName, formItemInfo);
        })
        this.formInfoRecord.push(bundleFormInfo);
      }
      this.formCardHashMap.forEach((formItem: formInfo.FormInfo) => {
        hilog.info(DOMAIN_NUMBER, TAG, `formCardHashmap: ${JSON.stringify(formItem)}`);
      })
      this.showFormPicker = true;
    })
  }

  build() {
    Column() {
      Text(this.message)
        .fontSize(30)
        .fontWeight(FontWeight.Bold)

      Divider().vertical(false).color(Color.Black).lineCap(LineCapStyle.Butt).margin({ top: 10, bottom: 10 })

      Row() {
        // 点击查询所有卡片信息。
        // 请将$r('app.string.inquiryForm')替换为实际资源文件，在本示例中该资源文件的value值为"查询卡片"
        Button($r('app.string.inquiryForm'))
          .onClick(() => {
            this.getAllBundleFormsInfo();
          })

        // 点击按钮弹出选择界面，选择卡片后通过FormComponent显示所选卡片。
        // 请将$r('app.string.selectAddForm')替换为实际资源文件，在本示例中该资源文件的value值为"选择添加卡片"
        Button($r('app.string.selectAddForm'))
          .enabled(this.showFormPicker)
          .onClick(() => {
            hilog.info(DOMAIN_NUMBER, TAG, 'TextPickerDialog: show()');
            this.getUIContext().showTextPickerDialog({
              range: this.formInfoRecord,
              selected: this.pickDialogIndex,
              canLoop: false,
              disappearTextStyle: { color: Color.Red, font: { size: 10, weight: FontWeight.Lighter } },
              textStyle: { color: Color.Black, font: { size: 12, weight: FontWeight.Normal } },
              selectedTextStyle: { color: Color.Blue, font: { size: 12, weight: FontWeight.Bolder } },
              onAccept: (result: TextPickerResult) => {
                this.currentFormKey = result.value[0] + '#' + result.value[1];
                this.pickDialogIndex = result.index[0]
                hilog.info(DOMAIN_NUMBER, TAG,
                  `TextPickerDialog onAccept： ${this.currentFormKey}, ${this.pickDialogIndex}`);
                if (!this.formCardHashMap.hasKey(this.currentFormKey)) {
                  hilog.error(DOMAIN_NUMBER, TAG, `invalid formItemInfo by form key`);
                  return;
                }
                this.showForm = true;
                this.focusFormInfo = this.formCardHashMap.get(this.currentFormKey);
              },
              onCancel: () => {
                hilog.info(DOMAIN_NUMBER, TAG, `TextPickerDialog : onCancel()`);
              },
              onChange: (result: TextPickerResult) => {
                this.pickerBtnMsg = result.value[0] + '#' + result.value[1];
                hilog.info(DOMAIN_NUMBER, TAG, `TextPickerDialog:onChange:` + this.pickerBtnMsg);
              }
            })
          })
          .margin({ left: 10 })
      }
      .margin({ left: 10 })

      Divider().vertical(false).color(Color.Black).lineCap(LineCapStyle.Butt).margin({ top: 10, bottom: 10 })

      if (this.showForm) {
        Text(this.pickerBtnMsg)
          .margin({ top: 10, bottom: 10 })
      }

      if (this.showForm) {
        Text('formId： ' + this.selectFormId)
          .margin({ top: 10, bottom: 10 })

        // 卡片组件。
        FormComponent({
          id: Number.parseInt(this.selectFormId),
          name: this.focusFormInfo.name,
          bundle: this.focusFormInfo.bundleName,
          ability: this.focusFormInfo.abilityName,
          module: this.focusFormInfo.moduleName,
          dimension: this.focusFormInfo.defaultDimension,
          temporary: false,
        })
          .size({
            width: formHostSample.FORM_SIZE[this.focusFormInfo.defaultDimension - 1][0],
            height: formHostSample.FORM_SIZE[this.focusFormInfo.defaultDimension - 1][1],
          })
          .borderColor(Color.Black)
          .borderRadius(10)
          .borderWidth(1)
          .onAcquired((form: FormCallbackInfo) => {
            hilog.info(DOMAIN_NUMBER, TAG, `onAcquired: ${form.id}`);
            this.selectFormId = form.id.toString();
            this.formIds.add(this.selectFormId);
          })
          .onRouter(() => {
            hilog.info(DOMAIN_NUMBER, TAG, `onRouter`);
          })
          .onError((error) => {
            hilog.error(DOMAIN_NUMBER, TAG, `onError: code: ${error.errcode}, message: ${error.msg}`);
            this.showForm = false;
          })
          .onUninstall((info: FormCallbackInfo) => {
            this.showForm = false;
            hilog.info(DOMAIN_NUMBER, TAG, `onUninstall: ${JSON.stringify(info)}`);
            this.formIds.remove(this.selectFormId);
          })

        // select列表，列出部分formHost接口功能。
        Row() {
          // 请将$r('app.string.deleteForm')替换为实际资源文件，在本示例中该资源文件的value值为"删除卡片"
          Select([{ value: $r('app.string.deleteForm') },
            // 请将$r('app.string.updateForm')替换为实际资源文件，在本示例中该资源文件的value值为"更新卡片"
            { value: $r('app.string.updateForm') },
            // 请将$r('app.string.visibleForms')替换为实际资源文件，在本示例中该资源文件的value值为"卡片可见"
            { value: $r('app.string.visibleForms') },
            // 请将$r('app.string.invisibleForms')替换为实际资源文件，在本示例中该资源文件的value值为"卡片不可见"
            { value: $r('app.string.invisibleForms') },
            // 请将$r('app.string.enableFormsUpdate')替换为实际资源文件，在本示例中该资源文件的value值为"可以更新"
            { value: $r('app.string.enableFormsUpdate') },
            // 请将$r('app.string.disableFormsUpdate')替换为实际资源文件，在本示例中该资源文件的value值为"不可更新"
            { value: $r('app.string.disableFormsUpdate') },
          ])
            .selected(this.index)
            .value(this.operation)
            .font({ size: 16, weight: 500 })
            .fontColor('#182431')
            .selectedOptionFont({ size: 16, weight: 400 })
            .optionFont({ size: 16, weight: 400 })
            .space(this.space)
            .arrowPosition(this.arrowPosition)
            .menuAlign(MenuAlignType.START, { dx: 0, dy: 0 })
            .optionWidth(200)
            .optionHeight(300)
            .onSelect((index: number, text?: string | Resource) => {
              hilog.info(DOMAIN_NUMBER, TAG, 'Select:' + index);
              this.index = index;
              if (text) {
                this.operation = text;
              }
            })

          // 根据select列表所选的功能，对当前卡片执行对应操作。
          // 请将$r('app.string.execute')替换为实际资源文件，在本示例中该资源文件的value值为"执行"
          Button($r('app.string.execute'), {
            type: ButtonType.Capsule
          })
            .fontSize(16)
            .onClick(() => {
              switch (this.index) {
                case 0:
                  try {
                    formHost.deleteForm(this.selectFormId, (error: BusinessError) => {
                      if (error) {
                        hilog.error(DOMAIN_NUMBER, TAG,
                          `deleteForm error, code: ${error.code}, message: ${error.message}`);
                      } else {
                        hilog.info(DOMAIN_NUMBER, TAG, 'formHost deleteForm success');
                      }
                    });
                  } catch (error) {
                    hilog.error(DOMAIN_NUMBER, TAG,
                      `deleteForm catch error, code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
                  }
                  this.showForm = false;
                  this.selectFormId = '';
                  break;
                case 1:
                  try {
                    formHost.requestForm(this.selectFormId, (error: BusinessError) => {
                      if (error) {
                        hilog.error(DOMAIN_NUMBER, TAG,
                          `requestForm error, code: ${error.code}, message: ${error.message}`);
                      }
                    });
                  } catch (error) {
                    hilog.error(DOMAIN_NUMBER, TAG,
                      `requestForm catch error, code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
                  }
                  break;
                case 2:
                  try {
                    formHost.notifyVisibleForms([this.selectFormId], (error: BusinessError) => {
                      if (error) {
                        hilog.error(DOMAIN_NUMBER, TAG,
                          `notifyVisibleForms error, code: ${error.code}, message: ${error.message}`);
                      } else {
                        hilog.info(DOMAIN_NUMBER, TAG, 'notifyVisibleForms success');
                      }
                    });
                  } catch (error) {
                    hilog.error(DOMAIN_NUMBER, TAG,
                      `notifyVisibleForms catch error, code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
                  }
                  break;
                case 3:
                  try {
                    formHost.notifyInvisibleForms([this.selectFormId], (error: BusinessError) => {
                      if (error) {
                        hilog.error(DOMAIN_NUMBER, TAG,
                          `notifyInvisibleForms error, code: ${error.code}, message: ${error.message}`);
                      } else {
                        hilog.info(DOMAIN_NUMBER, TAG, 'notifyInvisibleForms success');
                      }
                    });
                  } catch (error) {
                    hilog.error(DOMAIN_NUMBER, TAG,
                      `notifyInvisibleForms catch error, code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
                  }
                  break;
                case 4:
                  try {
                    formHost.enableFormsUpdate([this.selectFormId], (error: BusinessError) => {
                      if (error) {
                        hilog.error(DOMAIN_NUMBER, TAG,
                          `enableFormsUpdate error, code: ${error.code}, message: ${error.message}`);
                      }
                    });
                  } catch (error) {
                    hilog.error(DOMAIN_NUMBER, TAG,
                      `enableFormsUpdate catch error, code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
                  }
                  break;
                case 5:
                  try {
                    formHost.disableFormsUpdate([this.selectFormId], (error: BusinessError) => {
                      if (error) {
                        hilog.error(DOMAIN_NUMBER, TAG,
                          `disableFormsUpdate error, code: ${error.code}, message: ${error.message}`);
                      } else {
                        hilog.info(DOMAIN_NUMBER, TAG, 'disableFormsUpdate success');
                      }
                    });
                  } catch (error) {
                    hilog.error(DOMAIN_NUMBER, TAG,
                      `disableFormsUpdate catch error, code: ${(error as BusinessError).code}, message: ${(error as BusinessError).message}`);
                  }
                  break;
              }
            })
        }
        .margin({
          top: 20,
          bottom: 10
        })
      }
    }
  }
}
```

   ArkTS-Sta示例：
<!-- @[form_host_indexSta](https://gitcode.com/openharmony/applications_app_samples/blob/master/code/DocsSample/Form/FormSta/FormHostSta/entry/src/main/ets/pages/Index.ets) --> 

``` TypeScript
import { HashMap, HashSet } from '@kit.ArkTS';
import { formHost, formInfo, formObserver } from '@kit.FormKit';
import { bundleMonitor } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import {
  Entry,
  Text,
  Column,
  Component,
  Button,
  Color,
  ArrowPosition,
  Resource,
  TextPickerDialogOptions,
  $r,
  Row,
  FormCallbackInfo,
  Select,
  Divider,
  FontWeight,
  TextPickerResult,
  FormComponent,
  FormDimension,
  TextCascadePickerRangeContent
} from '@ohos.arkui.component'
import { State } from '@ohos.arkui.stateManagement';
import { ButtonType, MenuAlignType } from '@kit.ArkUI';

const TAG: string = 'FormHost';
const DOMAIN_NUMBER: int = 0xFF00;

@Entry
@Component
struct formHostSample {
  // 卡片尺寸枚举。
  static FORM_DIMENSIONS_MAP : string[] = [
    '1*2',
    '2*2',
    '2*4',
    '4*4',
    '1*1',
    '6*4',
    '2*1',
    '4*2',
  ]
  // 模拟卡片尺寸。
  static FORM_SIZE : number[][]= [
    [120, 60], // 1*2
    [120, 120], // 2*2
    [240, 120], // 2*4
    [240, 240], // 4*4
    [60, 60], // 1*1
    [240, 360],// 6*4
    [60, 120], // 2*1
    [120, 240], // 4*2
  ]
  // 请将$r('app.string.Host')替换为实际资源文件，在本示例中该资源文件的value值为"卡片使用方"
  @State message: Resource | string = $r('app.string.Host');
  formCardHashMap: HashMap<string, formInfo.FormInfo> = new HashMap<string, formInfo.FormInfo>();
  @State showFormPicker: boolean = false;
  // 请将$r('app.string.formOperation')替换为实际资源文件，在本示例中该资源文件的value值为"卡片操作"
  @State operation: Resource | string = $r('app.string.formOperation');
  @State index: Int = 2;
  @State space: Int = 8;
  @State arrowPosition: ArrowPosition = ArrowPosition.END;
  formIds: HashSet<string> = new HashSet<string>();
  currentFormKey: string = '';
  focusFormInfo: formInfo.FormInfo = {
    bundleName: '',
    moduleName: '',
    abilityName: '',
    name: '',
    displayName: '',
    displayNameId: 0,
    description: '',
    descriptionId: 0,
    type: formInfo.FormType.eTS,
    jsComponentName: '',
    isDefault: false,
    updateEnabled: false,
    formVisibleNotify: true,
    scheduledUpdateTime: '',
    formConfigAbility: '',
    updateDuration: 0,
    defaultDimension: FormDimension.DIMENSION_1_1,
    supportDimensions: [],
    supportedShapes: [],
    customizeData: {},
    isDynamic: false,
    transparencyEnabled: false
  }

  formInfoRecord: TextCascadePickerRangeContent[] = [];

  // 请将$r('app.string.formType')替换为实际资源文件，在本示例中该资源文件的value值为"卡片类型"
  pickerBtnMsg: Resource | string = $r('app.string.formType');
  @State showForm: boolean = true;
  @State selectFormId: string = '0';
  @State pickDialogIndex: int = 0;

  aboutToAppear(): void {
    try {
      // 检查系统是否准备好。
      formHost.isSystemReady().then(() => {
        hilog.info(DOMAIN_NUMBER, TAG, 'formHost isSystemReady success');

        // 订阅通知卡片不可见的事件和卡片可见通知事件。
        let notifyInvisibleCallback = (data: formInfo.RunningFormInfo[]) => {
          hilog.info(DOMAIN_NUMBER, TAG, `form change invisibility`);
        }
        let notifyVisibleCallback = (data: formInfo.RunningFormInfo[]) => {
          hilog.info(DOMAIN_NUMBER, TAG, `form change visibility`);
        }
        formObserver.onNotifyInvisible(notifyInvisibleCallback);
        formObserver.onNotifyVisible(notifyVisibleCallback);

        // 注册监听应用的安装事件。
        try {
          bundleMonitor.onAdd((bundleChangeInfo) => {
            hilog.info(DOMAIN_NUMBER, TAG,
              `bundleName : ${bundleChangeInfo.bundleName} userId : ${bundleChangeInfo.userId}`);
            this.getAllBundleFormsInfo();
          })
        } catch (errData) {
          let message = (errData as BusinessError).message;
          let errCode = (errData as BusinessError).code;
          hilog.error(DOMAIN_NUMBER, TAG, `Failed to get errData. code: ${errData?.code}, message: ${errData?.message}`);
        }
        // 注册监听应用的更新事件。
        try {
          bundleMonitor.onUpdate((bundleChangeInfo) => {
            hilog.info(DOMAIN_NUMBER, TAG,
              `bundleName : ${bundleChangeInfo.bundleName} userId : ${bundleChangeInfo.userId}`);
            this.getAllBundleFormsInfo();
          })
        } catch (errData) {
          let message = (errData as BusinessError).message;
          let errCode = (errData as BusinessError).code;
          hilog.error(DOMAIN_NUMBER, TAG, `Failed to get errData. code: ${errData?.code}, message: ${errData?.message}`);
        }
        // 注册监听应用的卸载事件。
        try {
          bundleMonitor.onRemove((bundleChangeInfo) => {
            hilog.info(DOMAIN_NUMBER, TAG,
              `bundleName : ${bundleChangeInfo.bundleName} userId : ${bundleChangeInfo.userId}`);
            this.getAllBundleFormsInfo();
          })
        } catch (errData) {
          let message = (errData as BusinessError).message;
          let errCode = (errData as BusinessError).code;
          hilog.error(DOMAIN_NUMBER, TAG, `Failed to get errData. code: ${errData?.code}, message: ${errData?.message}`);
        }
      }).catch((error) => {
        hilog.error(DOMAIN_NUMBER, TAG, `catch error. code: ${error?.code}, message: ${error?.message}`);
      });
    } catch (error) {
      hilog.error(DOMAIN_NUMBER, TAG, `catch error. code: ${error?.code}, message: ${error?.message}`);
    }
  }

  aboutToDisappear(): void {
    // 删除所有卡片。
    this.formIds.forEach((id) => {
      hilog.info(DOMAIN_NUMBER, TAG, 'delete all form');
      try {
        formHost.deleteForm(id);
      } catch (errData) {
      let message = (errData as BusinessError).message;
      let errCode = (errData as BusinessError).code;
      hilog.error(DOMAIN_NUMBER, TAG, `Failed to get errData. code: ${errData?.code}, message: ${errData?.message}`);
    }
    });
    // 注销监听应用的安装。
    try {
      bundleMonitor.offAdd();
    } catch (errData) {
      let message = (errData as BusinessError).message;
      let errCode = (errData as BusinessError).code;
      hilog.error(DOMAIN_NUMBER, TAG, `Failed to get errData. code: ${errData?.code}, message: ${errData?.message}`);
    }
    // 注销监听应用的更新。
    try {
      bundleMonitor.offUpdate();
    } catch (errData) {
      let message = (errData as BusinessError).message;
      let errCode = (errData as BusinessError).code;
       hilog.error(DOMAIN_NUMBER, TAG, `Failed to get errData. code: ${errData?.code}, message: ${errData?.message}`);
    }
    // 注销监听应用的卸载。
    try {
      bundleMonitor.offRemove();
    } catch (errData) {
      let message = (errData as BusinessError).message;
      let errCode = (errData as BusinessError).code;
      hilog.error(DOMAIN_NUMBER, TAG, `Failed to get errData. code: ${errData?.code}, message: ${errData?.message}`);
    }
    // 取消订阅通知卡片不可见和通知卡片可见事件。
    formObserver.offNotifyInvisible();
    formObserver.offNotifyVisible();
  }

  // 将所有卡片信息存入formHapRecordMap中。
  getAllBundleFormsInfo() {
    this.formCardHashMap.clear();
    this.showFormPicker = false;
    let formHapRecordMap: HashMap<string, formInfo.FormInfo[]> = new HashMap<string, formInfo.FormInfo[]>();
    this.formInfoRecord = [];
    formHost.getAllFormsInfo().then((formList: Array<formInfo.FormInfo>) => {
      hilog.info(DOMAIN_NUMBER, TAG, 'getALlFormsInfo size:' + formList.length);
      for (let formItemInfo of formList) {

        let formBundleName = formItemInfo.bundleName;
        if (formHapRecordMap.hasKey(formBundleName)) {
          formHapRecordMap.get(formBundleName)?.push(formItemInfo)
        } else {
          let formInfoList: formInfo.FormInfo[] = [formItemInfo];
          formHapRecordMap.set(formBundleName, formInfoList);
        }
      }

      for (let formBundle of formHapRecordMap.keys()) {
        let bundleFormInfo: TextCascadePickerRangeContent = {
          text: formBundle,
          children: []
        }

        let bundleFormList = formHapRecordMap.get(formBundle);

        bundleFormList!.forEach((formItemInfo) => {
          let dimIndex = formItemInfo.defaultDimension - 1;
          if (dimIndex < 0 || dimIndex >= formHostSample.FORM_DIMENSIONS_MAP.length) {
            dimIndex = 0;
          }
          let dimensionName = formHostSample.FORM_DIMENSIONS_MAP[dimIndex];

          bundleFormInfo.children?.push({ text: formItemInfo.name + '#' + dimensionName });
          this.formCardHashMap.set(formBundle + '#' + formItemInfo.name + '#' + dimensionName, formItemInfo);
        })
        this.formInfoRecord?.push(bundleFormInfo);
      }
      this.formCardHashMap.forEach((formItem: formInfo.FormInfo) => {
        hilog.info(DOMAIN_NUMBER, TAG, `formCardHashmap item`);
      })
      this.showFormPicker = true;
    })
  }

  build() {
    Column() {
      Text(this.message)
        .fontSize(30)
        .fontWeight(FontWeight.Bold)

      Divider().vertical(false).color(Color.Black).margin({ top: 10, bottom: 10 })

      Row() {
        // 点击查询所有卡片信息。
        // 请将$r('app.string.inquiryForm')替换为实际资源文件，在本示例中该资源文件的value值为"查询卡片"
        Button($r('app.string.inquiryForm'))
          .onClick(() => {
            this.getAllBundleFormsInfo();
          })

        // 点击按钮弹出选择界面，点击确定后，添加默认尺寸的所选卡片。
        // 请将$r('app.string.selectAddForm')替换为实际资源文件，在本示例中该资源文件的value值为"选择添加卡片"
        Button($r('app.string.selectAddForm'))
          .enabled(this.showFormPicker)
          .onClick(() => {
            hilog.info(DOMAIN_NUMBER, TAG, 'TextPickerDialog: show()');
            let op : TextPickerDialogOptions = {
              range: this.formInfoRecord,
              selected: this.pickDialogIndex,
              canLoop: false,
              disappearTextStyle: { color: Color.Red, font: { size: 10, weight: FontWeight.Lighter } },
              textStyle: { color: Color.Black, font: { size: 12, weight: FontWeight.Normal } },
              selectedTextStyle: { color: Color.Blue, font: { size: 12, weight: FontWeight.Bolder } },

              onAccept: (result: TextPickerResult) => {
                let array: Array<String> = result.value as Array<String>;

                this.currentFormKey = array[0] + '#' + array[1];
                this.pickDialogIndex = 0;
                hilog.info(DOMAIN_NUMBER, TAG, `TextPickerDialog onAccept: ${this.currentFormKey}, ${this.pickDialogIndex}`);

                let formInfo = this.formCardHashMap.get(this.currentFormKey);
                if (!formInfo) {
                  hilog.info(DOMAIN_NUMBER, TAG, `invalid formItemInfo by form key: ${this.currentFormKey}`);
                  return;
                }

                this.showForm = false;
                this.focusFormInfo = formInfo;
                this.selectFormId = '0';

                setTimeout(() => {
                  this.showForm = true;
                }, 50);
              },

              onCancel: () => {
                hilog.info(DOMAIN_NUMBER, TAG, `TextPickerDialog : onCancel()`);
              },
              onChange: (result: TextPickerResult) => {
                let array : Array<String> = result.value as Array<String>;
                this.pickerBtnMsg = array[0] + '#' + array[1];
                hilog.info(DOMAIN_NUMBER, TAG, `TextPickerDialog:onChange:` + this.pickerBtnMsg);
              }
            }
            this.getUIContext().showTextPickerDialog(op);
          })
          .margin({ left: 10 })
      }
      .margin({ left: 10 })

      Divider().vertical(false).color(Color.Black).margin({ top: 10, bottom: 10 })

      if (this.showForm) {
        Text(this.pickerBtnMsg)
          .margin({ top: 10, bottom: 10 })
      }

      if (this.showForm) {
        Text('formId: ' + this.selectFormId)
          .margin({ top: 10, bottom: 10 })

        // 卡片组件。
        FormComponent({
          id: this.selectFormId,
          name: this.focusFormInfo.name,
          bundle: this.focusFormInfo.bundleName,
          ability: this.focusFormInfo.abilityName,
          module: this.focusFormInfo.moduleName,
          dimension: this.focusFormInfo.defaultDimension as FormDimension,
          temporary: false,
        })
          .size({
            width: formHostSample.FORM_SIZE[this.focusFormInfo.defaultDimension - 1][0],
            height: formHostSample.FORM_SIZE[this.focusFormInfo.defaultDimension - 1][1],
          })
          .borderColor(Color.Black)
          .borderRadius(10)
          .borderWidth(1)
          .onAcquired((form: FormCallbackInfo) => {
            this.selectFormId = form.id.toString();
            this.formIds.add(this.selectFormId);
            this.showForm = true;
          })
          .onRouter(() => {
            hilog.info(DOMAIN_NUMBER, TAG, `onRouter`);
          })
          .onError((error) => {
            hilog.error(DOMAIN_NUMBER, TAG, `onError`);
            this.showForm = false;
          })
          .onUninstall((info: FormCallbackInfo) => {
            this.showForm = false;
            hilog.info(DOMAIN_NUMBER, TAG, `onUninstall`);
            this.formIds.remove(this.selectFormId);
          })

        // select列表，列出部分formHost接口功能。
        Row() {
          // 请将$r('app.string.deleteForm')替换为实际资源文件，在本示例中该资源文件的value值为"删除卡片"
          Select([{ value: $r('app.string.deleteForm') },
            // 请将$r('app.string.updateForm')替换为实际资源文件，在本示例中该资源文件的value值为"更新卡片"
            { value: $r('app.string.updateForm') },
            // 请将$r('app.string.visibleForms')替换为实际资源文件，在本示例中该资源文件的value值为"卡片可见"
            { value: $r('app.string.visibleForms') },
            // 请将$r('app.string.invisibleForms')替换为实际资源文件，在本示例中该资源文件的value值为"卡片不可见"
            { value: $r('app.string.invisibleForms') },
            // 请将$r('app.string.enableFormsUpdate')替换为实际资源文件，在本示例中该资源文件的value值为"可以更新"
            { value: $r('app.string.enableFormsUpdate') },
            // 请将$r('app.string.disableFormsUpdate')替换为实际资源文件，在本示例中该资源文件的value值为"不可更新"
            { value: $r('app.string.disableFormsUpdate') },
          ])
            .selected(this.index)
            .value(this.operation)
            .font({ size: 16, weight: 500 })
            .fontColor('#182431')
            .selectedOptionFont({ size: 16, weight: 400 })
            .optionFont({ size: 16, weight: 400 })
            .space(this.space)
            .arrowPosition(this.arrowPosition)
            .menuAlign(MenuAlignType.START, { dx: 0, dy: 0 })
            .optionWidth(200)
            .optionHeight(300)
            .onSelect((index: Int, text?: string | Resource) => {
              hilog.info(DOMAIN_NUMBER, TAG, 'Select:' + index);
              this.index = index;
              if (text) {
                this.operation = text;
              }
            })

          // 根据select列表所选的功能，对当前卡片执行对应操作。
          // 请将$r('app.string.execute')替换为实际资源文件，在本示例中该资源文件的value值为"执行"
          Button($r('app.string.execute'), {
            type: ButtonType.Capsule
          })
            .fontSize(16)
            .onClick(() => {
              switch (this.index) {
                case 0:
                  try {
                    formHost.deleteForm(this.selectFormId, (error) => {
                      if (error) {
                        hilog.error(DOMAIN_NUMBER, TAG,
                          `deleteForm error, code: ${error?.code}, message: ${error?.message}`);
                      } else {
                        hilog.info(DOMAIN_NUMBER, TAG, 'formHost deleteForm success');
                      }
                    });
                  } catch (error) {
                    hilog.error(DOMAIN_NUMBER, TAG, `deleteForm catch error. code: ${error?.code}, message: ${error?.message}`);
                  }
                  this.showForm = false;
                  this.selectFormId = '';
                  // 重新查询卡片列表
                  this.getAllBundleFormsInfo();
                  break;
                case 1:
                  try {
                    formHost.requestForm(this.selectFormId, (error) => {
                      if (error) {
                        hilog.error(DOMAIN_NUMBER, TAG,
                          `requestForm error, code: ${error?.code}, message: ${error?.message}`);
                      }
                    });
                  } catch (error) {
                    hilog.error(DOMAIN_NUMBER, TAG, `requestForm catch error. code: ${error?.code}, message: ${error?.message}`);
                  }
                  break;
                case 2:
                  try {
                    formHost.notifyVisibleForms([this.selectFormId], (error) => {
                      if (error) {
                        hilog.error(DOMAIN_NUMBER, TAG,
                          `notifyVisibleForms error, code: ${error?.code}, message: ${error?.message}`);
                      } else {
                        hilog.info(DOMAIN_NUMBER, TAG, 'notifyVisibleForms success');
                      }
                    });
                  } catch (error) {
                    hilog.error(DOMAIN_NUMBER, TAG, `notifyVisibleForms catch error. code: ${error?.code}, message: ${error?.message}`);
                  }
                  break;
                case 3:
                  try {
                    formHost.notifyInvisibleForms([this.selectFormId], (error) => {
                      if (error) {
                        hilog.error(DOMAIN_NUMBER, TAG,
                          `notifyInvisibleForms error, code: ${error?.code}, message: ${error?.message}`);
                      } else {
                        hilog.info(DOMAIN_NUMBER, TAG, 'notifyInvisibleForms success');
                      }
                    });
                  } catch (error) {
                    hilog.error(DOMAIN_NUMBER, TAG, `notifyInvisibleForms catch error. code: ${error?.code}, message: ${error?.message}`);
                  }
                  break;
                case 4:
                  try {
                    formHost.enableFormsUpdate([this.selectFormId], (error) => {
                      if (error) {
                        hilog.error(DOMAIN_NUMBER, TAG,
                          `enableFormsUpdate error, code: ${error?.code}, message: ${error?.message}`);
                      }
                    });
                  } catch (error) {
                     hilog.error(DOMAIN_NUMBER, TAG, `enableFormsUpdate catch error. code: ${error?.code}, message: ${error?.message}`);
                  }
                  break;
                case 5:
                  try {
                    formHost.disableFormsUpdate([this.selectFormId], (error) => {
                      if (error) {
                        hilog.error(DOMAIN_NUMBER, TAG,
                          `disableFormsUpdate error, code: ${error?.code}, message: ${error?.message}`);
                      } else {
                        hilog.info(DOMAIN_NUMBER, TAG, 'disableFormsUpdate success');
                      }
                    });
                  } catch (error) {
                    hilog.error(DOMAIN_NUMBER, TAG, `disableFormsUpdate catch error. code: ${error?.code}, message: ${error?.message}`);
                  }
                  break;
              }
            })
        }
        .margin({
          top: 20,
          bottom: 10
        })
      }
    }
  }
}
```

![screenshot](./figures/widget-host-development-guide-2.jpeg)

## 相关实例

针对卡片使用方开发，有以下实例可供参考：

- [卡片使用方（Stage）（API12）](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Form/FormHost)
