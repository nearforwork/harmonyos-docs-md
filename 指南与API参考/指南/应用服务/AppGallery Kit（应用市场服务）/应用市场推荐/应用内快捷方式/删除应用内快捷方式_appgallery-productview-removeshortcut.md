# 删除应用内快捷方式

> 说明
>
> 6.1.1(24)版本开始，新增删除桌面快捷方式接口，支持用户删除桌面快捷方式。

## 场景介绍

当应用的桌面快捷方式功能发生变化或者用户希望删除不再使用的桌面快捷方式时，用户可以通过调用[removePinShortcut](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/store-productviewmanager#productviewmanagerremovepinshortcut)接口删除当前应用的桌面快捷方式。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/yJMwyCppSPK3o1_ff9oaZQ/zh-cn_image_0000002843778637.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=64624331E91258BC9F5E6FB617A6A05F8E1AE222463473C58CE842C9FF5BBA54)

1. 用户需要删除桌面快捷方式。

2. 应用调用[removePinShortcut](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/store-productviewmanager#productviewmanagerremovepinshortcut)接口删除快捷方式。

3. AppGallery Kit向应用弹出快捷方式删除确认框。

4. 用户确认是否删除快捷方式。

## 约束与限制

* 应用市场推荐服务不支持模拟器，请使用真机调试。在模拟器中使用该服务将会提示：无法获取内容，请点击屏幕重试。

* 应用市场推荐服务支持Phone、Tablet、PC/2in1设备。从6.0.2(22)版本开始，新增支持TV设备；并且从API版本26.0.1开始，新增支持Car设备。

## 接口说明

详细接口说明可参考[接口文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/store-productviewmanager)。

|接口名|描述|
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------|
|[removePinShortcut](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/store-productviewmanager#productviewmanagerremovepinshortcut)(context: [common.UIAbilityContext](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-application-uiabilitycontext), shortcutId: string): Promise<void>|删除桌面快捷方式。|

## 开发准备

### （可选）静默删除桌面快捷方式开放能力申请

当应用已有自己的删除确认弹框并在弹框中提示用户删除桌面快捷方式时，开发者可以申请静默删除权限，实现在不显示系统确认弹框的情况下完成删除操作。

1. 登录AppGallery Connect，选择"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/gHF1-D4tQ8K8I2O_jOL5vw/zh-cn_image_0000002815578872.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C9B00102D638CA801282374E968FC6E098F2F64D4FB8DBFC3645B12C6F93611)
2. 在项目列表中找到您的项目，并点击选择需申请静默删除桌面快捷方式能力的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/1hb5QyzWRDea-etEMRN7Aw/zh-cn_image_0000002815738846.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFCEA52AAED5A1A6778942340DEBCE786146EBE60D74F9CE21B80667E23A3B7E)
3. 在"开放能力管理"页面，点击静默删除桌面快捷方式对应的"申请"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/U8e4lg07QIincJny0MiUWQ/zh-cn_image_0000002815578876.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDB26B0A43F862C71A4EB2F6E2375F05309D063D44E3873485C8C64BA481AC85)
4. 在"新建业务申请"窗口填写申请信息，然后点击"提交"。申请原因：必填，包括应用介绍、使用场景，不超过256个字符。上传附件：必填，提供应用的使用场景录屏，录屏中需要体现应用自己的弹框以及在弹框中显示提示用户删除桌面快捷方式，仅可上传1个附件，大小不超过500MB。支持文本、表格、图片、视频、压缩包格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/t20mItgATuO7AWMCt7UVGA/zh-cn_image_0000002843858619.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=937B93BF3464348597E5DF4043440E7FB8681AB3DC63CCA5A7CFEC7AC74D7E3B)
5. 返回"开放能力管理"页面，原"申请"按钮变为"申请中"，1-3个工作日反馈申请结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/E5iPrDSrSlS54ABCwAEiug/zh-cn_image_0000002843778639.png?HW-CC-KV=V1&HW-CC-Date=20261225T101708Z&HW-CC-Expire=31536000000&HW-CC-Sign=1493382EBD35CC4D1D1350AE9C92877DB0CF65A3E08FD4751B0D0D5F20870CE8)
6. 申请审批通过后，互动中心会发送通知给您，同时"申请中"按钮会变为置灰显示的"申请"。

7. 能力申请通过后，勾选删除桌面快捷方式的能力开关，点击右上角"保存"。至此，您的应用已成功接入开放能力。

## 开发步骤

1. 导入productViewManager模块及相关公共模块。

   ```TypeScript
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { productViewManager } from '@kit.AppGalleryKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   ```

2. 调用[removePinShortcut](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/store-productviewmanager#productviewmanagerremovepinshortcut)方法删除桌面快捷方式。

   ```TypeScript
   const REMOVE_TAG: string = 'removePinShortcut';

   @Entry
   @Component
   @Preview
   struct Index {
       scroller: Scroller = new Scroller();
       tid: string = '';

       build() {
           Scroll(this.scroller) {
               Column() {
                   // ...
                   Button('removePinShortcut')
                       .width('100%')
                       .onClick(() => {
                           try {
                               const uiContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
                               const shortcutId = 'xxx'; // 通过checkPinShortcutPermitted接口获取
                               productViewManager.removePinShortcut(uiContext, shortcutId)
                                   .then(() => {
                                       hilog.info(0x0001, REMOVE_TAG, `removePinShortcut success.`);
                                   }).catch((error: BusinessError) => {
                                   hilog.error(0x0001, REMOVE_TAG,
                                       `removePinShortcut error. code is ${error.code}, message is ${error.message}`);
                                   // ...
                               })
                           } catch (err) {
                               hilog.error(0x0001, REMOVE_TAG,
                                   `removePinShortcut failed, code is ${err.code}, message is ${err.message}`);
                               // ...
                           }
                       }).margin({ top: 4 })
               }.padding({ left: 4, right: 4 })
           }
       }
   }
   ```

