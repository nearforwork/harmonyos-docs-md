# 接入有麦K歌

## 场景介绍

从API版本26.0.1开始，新增K歌管理接口，支持在车载环境中接入有麦K歌。

应用可以通过KaraokeManager开启或关闭K歌，查询当前K歌开关状态，并实时监听有麦K歌开关状态的变化，以便在状态切换时执行相应的业务逻辑处理。

常见的使用场景包括：

* 应用开启有麦K歌：用户在应用内点击K歌入口，应用调用接口开启有麦K歌，为用户提供车载有麦K歌体验。

* 应用关闭有麦K歌：用户结束K歌后，应用调用接口关闭K歌，释放相关资源。

* 监听有麦K歌开关状态变化：当有麦K歌开关状态被其他途径（如系统设置或其他应用）改变时，应用通过订阅状态变化事件及时感知并更新UI或业务状态。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/CaDMvZfRSL-ZGCCVIjqFfw/zh-cn_image_0000002812585496.png?HW-CC-KV=V1&HW-CC-Date=20261221T083115Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ED2F35110B176B001EEBDB2691D76DF18FD8B89DAAE1AD2D77923779BFBB9F5)

1. 获取KaraokeManager：调用[getKaraokeManager](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#autoaudiogetkaraokemanager)()方法获取到KaraokeManager对象。
2. （可选）订阅开关状态： 应用如果有同步其他来源的相关操作结果的需求（例如小艺语音操作），需要订阅有麦K歌开关状态变化的回调。
3. 设置开关状态： 应用响应用户操作，发起开启或关闭有麦K歌的请求。
4. （可选）处理开关状态回调： 应用如果订阅了K歌开关状态变化的回调，当K歌开关状态发生变化时，音频控制服务会执行相应的回调函数。应用需要处理回调函数，进行界面同步或者执行其他操作。

## 约束与限制

### 权限限制

需要申请权限[ohos.permission.ACCESS_CAR_AUDIO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all#ohospermissionaccess_car_audio)。

## 接口说明

车载有麦K歌管理使用接口如下：

**获取有麦K歌管理器：**

|接口名|描述|
|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------|
|[getKaraokeManager](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#autoaudiogetkaraokemanager)(): KaraokeManager|获取有麦K歌管理器实例。|

**KaraokeManager接口：**

|接口名|描述|
|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------|
|[setSwitchStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#setswitchstatus)(status: boolean): Promise<boolean>|开启或关闭有麦K歌。使用Promise异步回调。|
|[getSwitchStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#getswitchstatus)(): Promise<boolean>|获取当前有麦K歌开关状态。使用Promise异步回调。|
|[onSwitchStatusChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#onswitchstatuschange)(callback: Callback<boolean>): void|订阅有麦K歌开关状态变化事件。当有麦K歌开关状态发生变化时，系统会触发回调并返回最新的开关状态。|
|[offSwitchStatusChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#offswitchstatuschange)(callback?: Callback<boolean>): void|取消订阅有麦K歌开关状态变化事件。|

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { autoAudio } from '@kit.CarKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   ```

2. 查询并设置有麦K歌开关状态。

   应用可以通过[getSwitchStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#getswitchstatus)()查询当前有麦K歌开关状态，通过[setSwitchStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#setswitchstatus)()开启或关闭有麦K歌。[getSwitchStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#getswitchstatus)()和[setSwitchStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#setswitchstatus)()均为异步接口，需使用await等待返回结果。

   ```typescript
    try {
      let karaokeManager: autoAudio.KaraokeManager = autoAudio.getKaraokeManager();

      // 获取当前K歌开关状态
      let status: boolean = await karaokeManager.getSwitchStatus();
      hilog.info(0x0000, 'testTag', `Current karaoke switch status: ${status}`);

      // 根据之前的状态，开启/关闭K歌功能
      let result: boolean = await karaokeManager.setSwitchStatus(!status);
      if (result) {
        hilog.info(0x0000, 'testTag', `Set karaoke switch status(${!status}) succeeded`);
      } else {
        hilog.error(0x0000, 'testTag', `Set karaoke switch status(${!status}) failed`);
      }
    } catch (e) {
      hilog.error(0x0000, 'testTag', `get or set karaoke switch status error, error code: ${e}`);
    }
   ```

3. 订阅、取消订阅有麦K歌开关状态变化。

   应用可以通过[onSwitchStatusChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#onswitchstatuschange)()订阅有麦K歌开关状态变化事件。当有麦K歌开关状态发生变化时，系统会触发回调并返回最新的开关状态，应用可在回调中进行相应的业务处理。

   在应用退出或不再需要监听有麦K歌开关状态变化时，可以通过[offSwitchStatusChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#offswitchstatuschange)()取消之前注册的监听，减少系统不必要的资源消耗。

   ```typescript
    try {
      let karaokeManager: autoAudio.KaraokeManager = autoAudio.getKaraokeManager();
      // 状态变化回调函数
      const switchCallback = (status: boolean) => {
        hilog.info(0x0000, 'testTag', `Karaoke switch status changed: ${status}`);
        if (status) {
          // K歌功能已开启，可执行相应业务处理
          hilog.info(0x0000, 'testTag', `Karaoke is on, enjoy!`);
        } else {
          // K歌功能已关闭，可执行相应业务处理
          hilog.info(0x0000, 'testTag', `Karaoke is off, take some rest~`);
        }
      };
      // 订阅K歌开关状态变化
      karaokeManager.onSwitchStatusChange(switchCallback);
      hilog.info(0x0000, 'testTag', `Karaoke switch listener has registered! You can see callback logs as above!`);
      // 打开
      let result: boolean = await karaokeManager.setSwitchStatus(true);
      hilog.info(0x0000, 'testTag', `Set karaoke switch(true) = ${result}!`);
      // ...
      // 关闭
      result = await karaokeManager.setSwitchStatus(false);
      hilog.info(0x0000, 'testTag', `Set karaoke switch(false) = ${result}!`);
      // ...
      // 取消订阅
      karaokeManager.offSwitchStatusChange(switchCallback);
      hilog.info(0x0000, 'testTag', `Karaoke switch listener unregistered! There should be no more callback logs!`);
      // 打开
      result = await karaokeManager.setSwitchStatus(true);
      hilog.info(0x0000, 'testTag', `Set karaoke switch(false) = ${result}! Check if there's ant callback log`);
    } catch (e) {
      hilog.error(0x0000, 'testTag', `on switch status change error, error code: ${e?.code}`);
    }
   ```

