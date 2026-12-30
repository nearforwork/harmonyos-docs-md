# 动态申请后台位置权限失败该如何处理

## 问题现象

按如下截图方式申请后台位置权限时，未弹出授权窗口，导致无法获取位置信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/8ifAhEuyRMGL6no5QMVpoA/zh-cn_image_0000002658913749.png?HW-CC-KV=V1&HW-CC-Date=20261230T011922Z&HW-CC-Expire=31536000000&HW-CC-Sign=C05A914565696AD31BDBEAA2556F414420D3AD1AC91B7FB73C3EF5D59A711D4F "点击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/2DQt5kLKSJChTjOjbNETqQ/zh-cn_image_0000002658793803.png?HW-CC-KV=V1&HW-CC-Date=20261230T011922Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3AA79A97856896AC979E45750BE6D9EE64FA0541C32F6679137DB2284C13849 "点击放大")
2. 当用户点击弹窗授予前台位置权限后，如果APP运行到后台时也需要获取用户的位置信息，应用可以通过弹窗、提示窗等形式告知用户前往设置界面授予后台位置权限，在设置界面中将位置信息访问权限设置为**始终允许** ，点击**确认按钮** ，调用openPermissionsInSystemSettings()方法跳转到应用设置界面。

   效果预览：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/COw5sbrURLS4om4KsQWt-w/zh-cn_image_0000002628394532.png?HW-CC-KV=V1&HW-CC-Date=20261230T011922Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F60866B80DA527E02B2EDB36698A8579C36A7922F646A1182F216D9B94B0248 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/Mz_SCJdkSYSq9EUEn0Jovg/zh-cn_image_0000002628554426.png?HW-CC-KV=V1&HW-CC-Date=20261230T011922Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B7EB4036FA09A6A457EA5C428300B0C85FFC177F55EABF980CEE1787936E731 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/x3gCk60AQyGm-68GZnsmWA/zh-cn_image_0000002658913751.png?HW-CC-KV=V1&HW-CC-Date=20261230T011922Z&HW-CC-Expire=31536000000&HW-CC-Sign=77D9B128110955544CCD4187BDBB2B14232F4B4F0526F127B5A19E4D02A4320B "点击放大")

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/yzZQSyuXQMujdUaIqKPf1A/zh-cn_image_0000002658793805.png?HW-CC-KV=V1&HW-CC-Date=20261230T011922Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FE7B7A6120ECF7DFA4A8EE7EA7E8BE446417AF5BA63267B250B9397FC745237 "点击放大")

## 总结

申请后台位置权限，除了要配置ohos.permission.LOCATION_IN_BACKGROUND权限到entry模块的module.json5文件中，还需要引导用户去应用设置界面设置位置权限为**始终允许**才能生效。

