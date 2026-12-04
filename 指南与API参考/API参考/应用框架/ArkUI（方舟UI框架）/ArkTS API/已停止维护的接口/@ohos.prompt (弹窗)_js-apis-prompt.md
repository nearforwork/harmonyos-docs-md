# @ohos.prompt (弹窗)

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

创建并显示文本提示框、对话框和操作菜单。
> 说明
>
> 从API version 9 开始，该接口不再维护，推荐使用新接口[@ohos.promptAction (弹窗)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-promptaction)。
>
> 本模块首批接口从API version 8开始支持。后续版本的新增接口，采用上角标单独标记接口的起始版本。

## 导入模块

> phone | 2in1 | tablet | tv | wearable

```ts
import prompt from '@ohos.prompt'
```

## prompt.showToast

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

showToast(options: ShowToastOptions): void

创建并显示文本提示框。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:------|:------------------------------------|:-|:------|
|options|[ShowToastOptions](#showtoastoptions)|是|文本弹窗选项。|

**示例：**

```ts
import prompt from '@ohos.prompt'
prompt.showToast({
  message: 'Message Info',
  duration: 2000
});
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/Fls9kAJuTZGicMP9rLbs0g/zh-cn_image_0000002826633247.gif?HW-CC-KV=V1&HW-CC-Date=20261130T072811Z&HW-CC-Expire=31536000000&HW-CC-Sign=F87028D99C4FF611D693C32D834ACD49598861336C282525A09667425E93177A)

## ShowToastOptions

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

文本提示框的选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full。

|名称|类型|必填|说明|
|:-------|:-------------|:-|:-------------------------------------------------------------------|
|message|string|是|显示的文本信息。|
|duration|number|否|默认值1500ms，取值区间：1500ms-10000ms。若小于1500ms则取默认值，若大于10000ms则取上限值10000ms。|
|bottom|string| number|否|设置弹窗边框距离屏幕底部的位置，无上限值，默认单位vp。|

## prompt.showDialog

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

showDialog(options: ShowDialogOptions): Promise<ShowDialogSuccessResponse>

创建并显示对话框，使用Promise异步回调。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:------|:--------------------------------------|:-|:-----|
|options|[ShowDialogOptions](#showdialogoptions)|是|对话框选项。|

**返回值：**

|类型|说明|
|:---------------------------------------------------------------|:-------|
|Promise<[ShowDialogSuccessResponse](#showdialogsuccessresponse)>|对话框响应结果。|

**示例：**

```ts
import prompt from '@ohos.prompt'
prompt.showDialog({
  title: 'Title Info',
  message: 'Message Info',
  buttons: [
    {
      text: 'button1',
      color: '#000000'
    },
    {
      text: 'button2',
      color: '#000000'
    }
  ],
})
  .then(data => {
    console.info('showDialog success, click button: ' + data.index);
  })
  .catch((err:Error) => {
    console.info('showDialog error: ' + err);
  })
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/gboSeoG5RD6dODmIJbsjqQ/zh-cn_image_0000002798153266.gif?HW-CC-KV=V1&HW-CC-Date=20261130T072811Z&HW-CC-Expire=31536000000&HW-CC-Sign=49EB96FC048A61B786116BA792DDC8AF0CF26E629A00A4F1B0B80B9D1EF71A73)

## prompt.showDialog

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

showDialog(options: ShowDialogOptions, callback: AsyncCallback<ShowDialogSuccessResponse>):void

创建并显示对话框，对话框响应结果异步返回。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:-------|:---------------------------------------------------------------------|:-|:---------|
|options|[ShowDialogOptions](#showdialogoptions)|是|对话框选项。|
|callback|AsyncCallback<[ShowDialogSuccessResponse](#showdialogsuccessresponse)>|是|对话框响应结果回调。|

**示例：**

```ts
import prompt from '@ohos.prompt'
prompt.showDialog({
  title: 'showDialog Title Info',
  message: 'Message Info',
  buttons: [
    {
      text: 'button1',
      color: '#000000'
    },
    {
      text: 'button2',
      color: '#000000'
    }
  ]
}, (err, data) => {
  if (err) {
    console.info('showDialog err: ' + err);
    return;
  }
  console.info('showDialog success callback, click button: ' + data.index);
});
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/uB3LUtxbSXWBTtMTPMmjbg/zh-cn_image_0000002797993338.gif?HW-CC-KV=V1&HW-CC-Date=20261130T072811Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC1CB01A641217478D34175F0F11199BC267F50B736E83011E212ADBAAE69B28)

## ShowDialogOptions

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

对话框的选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|必填|说明|
|:------|:--------------------------------------------------------|:-|:------------------------------------------------------------------------------------------------------------------|
|title|string|否|标题文本。|
|message|string|否|内容文本。|
|buttons|[[Button](#button),[Button](#button)?,[Button](#button)?]|否|对话框中按钮的数组，结构为：{text:'button', color: '#666666'}，支持1-3个按钮。其中第一个为positiveButton，第二个为negativeButton，第三个为neutralButton。|

## ShowDialogSuccessResponse

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

对话框的响应结果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|必填|说明|
|:----|:-----|:-|:------------------|
|index|number|是|选中按钮在buttons数组中的索引。|

## prompt.showActionMenu

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

showActionMenu(options: ActionMenuOptions, callback: AsyncCallback<ActionMenuSuccessResponse>):void

创建并显示操作菜单，菜单响应结果异步返回。

**系统能力：** 以下各项对应的系统能力均为SystemCapability.ArkUI.ArkUI.Full。

**参数：**

|参数名|类型|必填|说明|
|:-------|:---------------------------------------------------------------------|:-|:--------|
|options|[ActionMenuOptions](#actionmenuoptions)|是|操作菜单选项。|
|callback|AsyncCallback<[ActionMenuSuccessResponse](#actionmenusuccessresponse)>|是|菜单响应结果回调。|

**示例：**

```ts
import prompt from '@ohos.prompt'
prompt.showActionMenu({
  title: 'Title Info',
  buttons: [
    {
      text: 'item1',
      color: '#666666'
    },
    {
      text: 'item2',
      color: '#000000'
    },
  ]
}, (err, data) => {
  if (err) {
    console.info('showActionMenu err: ' + err);
    return;
  }
  console.info('showActionMenu success callback, click button: ' + data.index);
})
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/CFVwmFxzQI2dP8OThUTCvw/zh-cn_image_0000002798153268.gif?HW-CC-KV=V1&HW-CC-Date=20261130T072811Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B31C085B013E745EADCB6B05482A28EAB44A368C4FC80E56BA9FB17D896A175)

## prompt.showActionMenu

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

showActionMenu(options: ActionMenuOptions): Promise<ActionMenuSuccessResponse>

创建并显示操作菜单，使用Promise异步回调。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

**参数：**

|参数名|类型|必填|说明|
|:------|:--------------------------------------|:-|:------|
|options|[ActionMenuOptions](#actionmenuoptions)|是|操作菜单选项。|

**返回值：**

|类型|说明|
|:---------------------------------------------------------------|:------|
|Promise<[ActionMenuSuccessResponse](#actionmenusuccessresponse)>|菜单响应结果。|

**示例：**

```ts
import prompt from '@ohos.prompt'
prompt.showActionMenu({
  title: 'showActionMenu Title Info',
  buttons: [
    {
      text: 'item1',
      color: '#666666'
    },
    {
      text: 'item2',
      color: '#000000'
    },
  ]
})
  .then(data => {
    console.info('showActionMenu success, click button: ' + data.index);
  })
  .catch((err:Error) => {
    console.info('showActionMenu error: ' + err);
  })
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/Utwx1lAVR-S6cbMngh19dg/zh-cn_image_0000002826633211.gif?HW-CC-KV=V1&HW-CC-Date=20261130T072811Z&HW-CC-Expire=31536000000&HW-CC-Sign=5EE51718F9542886308EBC59C81755C789A77280A2FC7B5C752C3EBA4A8B93A1)

## ActionMenuOptions

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

操作菜单的选项。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full。

|名称|类型|必填|说明|
|:------|:-----------------------------------------------------------------------------------------------------------------|:-|:-----------------------------------------------------------------------|
|title|string|否|标题文本。|
|buttons|[[Button](#button),[Button](#button)?,[Button](#button)?,[Button](#button)?,[Button](#button)?,[Button](#button)?]|是|菜单中菜单项按钮的数组，结构为：{text:'button', color: '#666666'}，支持1-6个按钮。大于6个按钮时弹窗不显示。|

## ActionMenuSuccessResponse

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

操作菜单的响应结果。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|必填|说明|
|:----|:-----|:-|:-----------------------|
|index|number|是|选中按钮在buttons数组中的索引，从0开始。|

## Button

> phone 12+ | 2in1 13+ | tablet 12+ | tv 19+ | wearable 18+

菜单中的菜单项按钮。

**系统能力：** SystemCapability.ArkUI.ArkUI.Full

|名称|类型|必填|说明|
|:----|:-----|:-|:------|
|text|string|是|按钮文本内容。|
|color|string|是|按钮文本颜色。|

