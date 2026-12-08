# 健康使用设备授权列表页中应用授权开关打开/关闭时触发回调

## 场景介绍

当用户通过健康使用设备的授权列表页开启或关闭应用的授权开关时，系统会执行[TimeGuardExtensionAbility](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/screentimeguard-timeguardextensionability)中的回调方法，以此支持管控应用感知用户授权状态的变化。
> 说明
>
> 1. 健康使用设备授权列表页（访问入口为：设置-健康使用设备-右上角四点设置![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/2LAhCUNRSA22GjUVx7IKfQ/zh-cn_image_0000002829708279.png?HW-CC-KV=V1&HW-CC-Date=20261208T060755Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F398086FAF5BDADB58D7DD1C17EB7291B6DCC2B37440D5BAD187943D8F11696)-可访问健康使用设备的应用），用于统一管理所有管控应用的用户授权。
>
> 2. 若用户已设置健康使用设备的密码，则在此页面取消应用授权时需要输入相应的密码。
>
> 3. 管控应用调用Screen Time Guard Kit接口获取授权或者取消授权时，不会触发onUserAuthSwitchOn/onUserAuthSwitchOff回调方法。只有在健康使用设备授权列表页操作授权开关时才会触发。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/v-b2sVUYQ_mm6v5KZ0uBVg/zh-cn_image_0000002829748221.png?HW-CC-KV=V1&HW-CC-Date=20261208T060755Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCB55AF4D9FCF5504DCC8B61F57AC82F0B42BF2A7454DEEF87DE9D58DA7E9FB1)

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/gMvhxJEzQ-mQo_pKsAAscg/zh-cn_image_0000002801308366.png?HW-CC-KV=V1&HW-CC-Date=20261208T060755Z&HW-CC-Expire=31536000000&HW-CC-Sign=87ADFDD0CDC06FE2A23587A9BF1C1CD2E3DE844ABA16873B1DFD1EB72CAF08CF)

流程说明（以关闭授权开关为例）：

1. 应用继承TimeGuardExtensionAbility，实现onUserAuthSwitchOn、onUserAuthSwitchOff方法，以监听用户授权状态。

2. 用户在健康使用设备的授权列表页中关闭授权开关后会拉起extension进程，执行TimeGuardExtensionAbility的onUserAuthSwitchOff回调。

3. onUserAuthSwitchOff回调执行，应用可以在该回调中执行特定逻辑。

## 接口说明

授权开关打开/关闭时的回调关键接口如下表所示：

|接口名|描述|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------|:--------------|
|[onUserAuthSwitchOn](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/screentimeguard-timeguardextensionability#onuserauthswitchon)(): Promise<void>|当用户授予授权时执行特定逻辑。|
|[onUserAuthSwitchOff](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/screentimeguard-timeguardextensionability#onuserauthswitchoff)(): Promise<void>|当用户撤销授权时执行特定逻辑。|

> 说明
>
> 1. TimeGuardExtensionAbility与应用运行在不同进程，但共用沙箱。
>
> 2. TimeGuardExtensionAbility与应用无法直接传递数据，如需传递数据可以通过[用户首选项](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-data-preferences)/[数据库](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-data-relationalstore)等数据持久化手段进行传递，或者通过[公共事件模块](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-commoneventmanager)传递。

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { TimeGuardExtensionAbility } from '@kit.ScreenTimeGuardKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   ```

2. 继承TimeGuardExtensionAbility，重写onUserAuthSwitchOn和onUserAuthSwitchOff回调。

   ```TypeScript
   export default class TimeGuardExtAbility extends TimeGuardExtensionAbility {
     // ...
     
     async onUserAuthSwitchOn(): Promise<void> {
       hilog.info(0x0000, 'TimeGuardExtensionAbility', 'onUserAuthSwitchOn');
     }

     async onUserAuthSwitchOff(): Promise<void> {
       hilog.info(0x0000, 'TimeGuardExtensionAbility', 'onUserAuthSwitchOff');
     }
   }
   ```

3. 在工程中entry模块的module.json5文件中的"extensionAbilities"节点添加如下代码。

   ```JSON5
   "extensionAbilities": [
     {
       "name": "TimeGuardExtAbility",
       "type": "screenTimeGuard",
       "srcEntry": "./ets/timeguardextability/TimeGuardExtAbility.ets",
       "exported": false,
       "skills": [
         {
           "actions": [
             "action.ohos.timeGuard.listener"
           ]
         }
       ],
     }
   ],
   ```

