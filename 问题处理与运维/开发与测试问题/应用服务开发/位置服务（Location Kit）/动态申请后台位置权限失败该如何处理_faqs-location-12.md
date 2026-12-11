# 动态申请后台位置权限失败该如何处理

## 问题现象

按如下截图方式申请后台位置权限时，未弹出授权窗口，导致无法获取位置信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/8ifAhEuyRMGL6no5QMVpoA/zh-cn_image_0000002658913749.png?HW-CC-KV=V1&HW-CC-Date=20261211T092741Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6F494DD3B2ED706AD286156EDF1527DA6C0E581A17C4A927F01321AFAE821CC "点击放大")

## 背景知识

系统提供的定位权限有：

* ohos.permission.LOCATION：用于获取[精准位置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all-user#ohospermissionlocation)，精准度在米级别。
* ohos.permission.APPROXIMATELY_LOCATION：用于获取[模糊位置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all-user#ohospermissionapproximately_location)，精确度为5公里。
* ohos.permission.LOCATION_IN_BACKGROUND：用于[后台获取位置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all-user#ohospermissionlocation_in_background)，应用切换到后台仍然需要获取定位信息的场景。

由于安全隐私要求，应用不能通过弹窗的形式被授予后台位置权限，应用如果需要使用后台位置权限，需要引导用户到设置界面手动授予。

## 解决方案

1. 当APP运行在前台，且需要访问设备位置信息时，需要向用户获取位置授权。

   ```screen
   import abilityAccessCtrl, { Permissions } from '@ohos.abilityAccessCtrl';
   import common from '@ohos.app.ability.common';
   import { BusinessError } from '@ohos.base';

   @Entry
   @Component
   struct locationTest {
     private permissions: Array<Permissions> = [
       'ohos.permission.APPROXIMATELY_LOCATION',
       'ohos.permission.LOCATION'
     ];

     reqPermissionsFromUser(permissions: Array<Permissions>, context: common.UIAbilityContext): void {
       const atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
      // requestPermissionsFromUser会判断权限的授权状态来决定是否唤起弹窗
       atManager.requestPermissionsFromUser(context, permissions).then((data) => {
         let grantStatus: Array<number> = data.authResults;
         let length: number = grantStatus.length;
         for (let i = 0; i < length; i++) {
           if (grantStatus[i] === 0) {
             //用户授权，可以继续访问目标操作
           } else {
           // 用户拒绝授权，提示用户必须授权才能访问当前页面的功能，并引导用户到系统设置中打开相应的权限
             return;
           }
         }
         // 授权成功
       }).catch((err: BusinessError) => {
         console.error(`Failed to request permissions from user. Code is ${err.code}, message is ${err.message}`);
       });
     }

     aboutToAppear() {
       const context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
       this.reqPermissionsFromUser(this.permissions, context);
     }

     build() {
       Text('申请位置权限')
     }
   }
   ```

   效果预览：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/2DQt5kLKSJChTjOjbNETqQ/zh-cn_image_0000002658793803.png?HW-CC-KV=V1&HW-CC-Date=20261211T092741Z&HW-CC-Expire=31536000000&HW-CC-Sign=409701A4FF9C9184EA5E141AF9DD82FEA4A1E2B41110C5CD64B0CBDD9EADDA00 "点击放大")
2. 当用户点击弹窗授予前台位置权限后，如果APP运行到后台时也需要获取用户的位置信息，应用可以通过弹窗、提示窗等形式告知用户前往设置界面授予后台位置权限，在设置界面中将位置信息访问权限设置为**始终允许** ，点击**确认按钮** ，调用openPermissionsInSystemSettings()方法跳转到应用设置界面。

   效果预览：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/COw5sbrURLS4om4KsQWt-w/zh-cn_image_0000002628394532.png?HW-CC-KV=V1&HW-CC-Date=20261211T092741Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BAAD59FD7555C2864C7FB1596910F0FEB76309FFCC9F0516836952BACA15DEF "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/Mz_SCJdkSYSq9EUEn0Jovg/zh-cn_image_0000002628554426.png?HW-CC-KV=V1&HW-CC-Date=20261211T092741Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BCB0142CE6F15D5E3205AF2BB2EE8CBEA3E53517FEB8585340E4BDC0028C6C5 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/x3gCk60AQyGm-68GZnsmWA/zh-cn_image_0000002658913751.png?HW-CC-KV=V1&HW-CC-Date=20261211T092741Z&HW-CC-Expire=31536000000&HW-CC-Sign=E104491C05C8014A795F626D9ED397DD04F1EA98BA16FA05B05C2F5B3A82CBF6 "点击放大")

   ```screen
   import { AlertDialog } from '@kit.ArkUI';
   import common from '@ohos.app.ability.common';
   import { Want } from '@kit.AbilityKit';

   @Entry
   @Component
   struct locationTest2 {
     private dialogControllerConfirm: CustomDialogController = new CustomDialogController({
       builder: AlertDialog({
         primaryTitle: '温馨提示',
         content: '为了保证正常导航，需要将位置信息访问权限设置为【始终允许】',
         primaryButton: {
           value: '取消',
           action: () => {
          // 取消逻辑
           },
         },
         secondaryButton: {
           value: '确认',
           role: ButtonRole.ERROR,
           action: () => {
             this.openPermissionsInSystemSettings();
           }
         },
       }),
     });

     openPermissionsInSystemSettings(): void {
       let wantInfo: Want = {
         bundleName: 'com.huawei.hmos.settings',
         abilityName: 'com.huawei.hmos.settings.MainAbility',
         uri: 'application_info_entry',
         parameters: {
           settingsParamBundleName: 'com.huawei.locationTest' //打开指定应用的详情页面
         }
       };
       const context: common.UIAbilityContext = this.getUIContext().getHostContext() as common.UIAbilityContext;
       context.startAbility(wantInfo).then(() => {
         //打开成功
       }).catch(() => {
        // 异常处理
       });
     }

     build() {
       Button('跳转位置设置页面')
         .onClick(() => {
           this.dialogControllerConfirm.open();
         })
     }
   }
   ```

   注：在entry模块的module.json5，需要将后台位置权限配置进去，位置信息访问权限设置界面才会看到**始终允许**的选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/yzZQSyuXQMujdUaIqKPf1A/zh-cn_image_0000002658793805.png?HW-CC-KV=V1&HW-CC-Date=20261211T092741Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEFAD0A27E3886A0C9E4289395A17458178711F06826D158FAE550D3BF108EC9 "点击放大")

## 总结

申请后台位置权限，除了要配置ohos.permission.LOCATION_IN_BACKGROUND权限到entry模块的module.json5文件中，还需要引导用户去应用设置界面设置位置权限为**始终允许**才能生效。

