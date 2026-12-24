# 接入无麦K歌

## 场景介绍

从API版本26.0.1开始，新增无麦K歌管理接口，支持在车载环境中接入无麦K歌。

无麦K歌是指车载场景下，用户无需使用额外麦克风，即可通过车载音响系统实现K歌功能。

应用可以查询设备是否支持无麦K歌、查询付费与权益订阅状态、开关无麦K歌、设置或获取人声音量、设置或获取无麦K歌音效（KTV、浴室、音乐节、录音棚等），同时支持监听开关状态、人声音量和音效的变化事件。

无麦K歌包含如下几个常见使用场景：

* 查询设备能力：在启用无麦K歌前，查询设备是否支持该功能。

* 付费与权益查询：查询无麦K歌是否需要付费以及权益订阅状态，用于业务逻辑判断。

* 开关无麦K歌：根据用户操作开启或关闭无麦K歌。

* 调节人声音量：在无麦K歌过程中，动态调节人声音量。

* 切换K歌音效：在无麦K歌过程中，切换不同的无麦K歌音效（如KTV、浴室、音乐节、录音棚）。

* 监听状态变化：监听无麦K歌开关状态、人声音量和无麦K歌音效的变化事件，及时更新UI或业务状态。

## 约束与限制

* 硬件依赖：无麦K歌依赖车载音响系统及特定硬件支持，部分车型可能不支持，建议先通过[音频能力查询接口](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/car-acs-audio-capability)查询MIC_FREE_KARAOKE能力值确认设备是否支持。
* 权益约束：无麦K歌功能可能需要付费并订阅权益，调用前可通过[needPay](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#needpay)()和[isLicenseSubscribed](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#islicensesubscribed)()接口查询。

### 权限限制

需要申请权限[ohos.permission.ACCESS_CAR_AUDIO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all#ohospermissionaccess_car_audio)。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/7smcoOipT5uF6ktRqDLavA/zh-cn_image_0000002812745500.png?HW-CC-KV=V1&HW-CC-Date=20261221T083112Z&HW-CC-Expire=31536000000&HW-CC-Sign=03B909FFC5480E86CBB4BF915FAA15EEDE883E56FFF0884CFFD732F23903CB88)

1. 获取MicFreeKaraokeManager： 调用[getMicFreeKaraokeManager](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#autoaudiogetmicfreekaraokemanager)()获取到MicFreeKaraokeManager对象。
2. 查询是否可用： 应用使用无麦K歌功能之前，需要查询该功能是否可用，包括车辆是否支持无麦K歌、无麦K歌是否需要订阅、无麦K歌是否已经订阅。只有在可用的情况下，后续操作才会生效。
3. （可选）订阅开关状态、人声音量、音效： 应用如果有同步其他来源的操作结的需要，可以按需订阅无麦K歌开关状态、人声音量、音效变化的回调。
4. 设置开关状态、人声音量、音效： 应用响应用户操作，发起开启、关闭无麦K歌、设置人声音量、音效的请求。
5. （可选）处理开关状态、人声音量、音效回调： 应用如果订阅了无麦K歌开关状态、人声音量、音效变化的回调，需要处理回调的状态变化，用于同步界面或者执行其他操作。

## 接口说明

无麦K歌使用接口如下：

|接口名|描述|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------|
|[getMicFreeKaraokeManager](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#autoaudiogetmicfreekaraokemanager)(): MicFreeKaraokeManager|获取无麦K歌管理器实例。|

**MicFreeKaraokeManager接口：**

|接口名|描述|
|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------|
|[isSupported](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#issupported)(): Promise<boolean>|查询设备是否支持无麦K歌。使用Promise异步回调。|
|[needPay](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#needpay)(): Promise<boolean>|查询无麦K歌功能是否需要付费。使用Promise异步回调。|
|[isLicenseSubscribed](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#islicensesubscribed)(): Promise<boolean>|查询权益订阅状态。使用Promise异步回调。|
|[setSwitchStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#setswitchstatus-1)(status: boolean): Promise<boolean>|设置无麦K歌开关状态。使用Promise异步回调。|
|[getSwitchStatus](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#getswitchstatus-1)(): Promise<boolean>|获取无麦K歌开关状态。使用Promise异步回调。|
|[onSwitchStatusChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#onswitchstatuschange-1)(callback: Callback<boolean>): void|监听无麦K歌开关状态变化事件。|
|[offSwitchStatusChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#offswitchstatuschange-1)(callback?: Callback<boolean>): void|取消监听无麦K歌开关状态变化事件。|
|[setVocalVolume](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#setvocalvolume)(volume: number): Promise<boolean>|设置无麦K歌人声音量。使用Promise异步回调。|
|[getVocalVolume](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#getvocalvolume)(): Promise<number>|获取无麦K歌人声音量。使用Promise异步回调。|
|[onVocalVolumeChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#onvocalvolumechange)(callback: Callback<number>): void|监听无麦K歌人声音量变化事件。|
|[offVocalVolumeChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#offvocalvolumechange)(callback?: Callback<number>): void|取消监听无麦K歌人声音量变化事件。|
|[setKaraokeEffect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#setkaraokeeffect)(effect: [KaraokeEffect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#karaokeeffect)): Promise<boolean>|设置无麦K歌音效。使用Promise异步回调。|
|[getKaraokeEffect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#getkaraokeeffect)(): Promise<[KaraokeEffect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#karaokeeffect)>|获取无麦K歌音效。使用Promise异步回调。|
|[onSoundEffectChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#onsoundeffectchange)(callback: Callback<[KaraokeEffect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#karaokeeffect)>): void|监听无麦K歌音效变化事件。|
|[offSoundEffectChange](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#offsoundeffectchange)(callback?: Callback<[KaraokeEffect](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-audio-control#karaokeeffect)>): void|取消监听无麦K歌音效变化事件。|

## 开发步骤

1. 导入相关模块。

   ```TypeScript
   import { autoAudio } from '@kit.CarKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { Callback } from '@ohos.base';
   ```

2. 查询设备是否支持无麦K歌。

   在使用无麦K歌功能前，需要先查询设备是否支持该功能。

   ```TypeScript
   try {
     let mfKaraokeManager: autoAudio.MicFreeKaraokeManager = autoAudio.getMicFreeKaraokeManager();
     let supported: boolean = await mfKaraokeManager.isSupported();
     hilog.info(0x0000, 'testTag', `isSupported: ${supported}`);
     // ...
   } catch (e) {
     hilog.error(0x0000, 'testTag', `isSupported error, error code: ${e}`);
   }
   ```

3. 查询付费与权益订阅状态。

   在启用无麦K歌功能前，可查询该功能是否需要付费以及权益订阅状态，用于业务逻辑判断。

   ```TypeScript
   try {
     let mfKaraokeManager: autoAudio.MicFreeKaraokeManager = autoAudio.getMicFreeKaraokeManager();
     // 查询是否需要付费
     let needPay = await mfKaraokeManager.needPay();
     hilog.info(0x0000, 'testTag', `needPay: ${needPay}`);
     // ...
     // 查询License订阅状态
     let subscribed = await mfKaraokeManager.isLicenseSubscribed();
     hilog.info(0x0000, 'testTag', `isLicenseSubscribed: ${subscribed}`);
     // ...
   } catch (e) {
     hilog.error(0x0000, 'testTag', `needPay or isLicenseSubscribed error, error code: ${e}`);
   }
   ```

4. 开启或关闭无麦K歌。

   确认设备支持无麦K歌且权益已订阅后，可开启无麦K歌功能。

   ```TypeScript
   try {
     let mfKaraokeManager: autoAudio.MicFreeKaraokeManager = autoAudio.getMicFreeKaraokeManager();
     let result: boolean = await mfKaraokeManager.setSwitchStatus(true);
     hilog.info(0x0000, 'testTag', `setSwitchStatus(true) result: ${result}`);
     // ...
     result = await mfKaraokeManager.setSwitchStatus(false);
     hilog.info(0x0000, 'testTag', `setSwitchStatus(false) result: ${result}`);
     // ...
   } catch (e) {
     hilog.error(0x0000, 'testTag', `set switch status error, error code: ${e}`);
   }
   ```

5. 设置或获取人声音量。

   在无麦K歌过程中，可以动态调节人声音量。

   ```TypeScript
   try {
     let mfKaraokeManager: autoAudio.MicFreeKaraokeManager = autoAudio.getMicFreeKaraokeManager();
     let rndVol: number = Math.floor(Math.random() * 30) + 30;
     // 设置人声音量
     let result: boolean = await mfKaraokeManager.setVocalVolume(rndVol);
     // ...
     hilog.info(0x0000, 'testTag', `setVocalVolume(${rndVol}) result: ${result}`);
     // 获取人声音量
     let volume: number = await mfKaraokeManager.getVocalVolume();
     // ...
     hilog.info(0x0000, 'testTag', `getVocalVolume: ${volume}`);
   } catch (e) {
     hilog.error(0x0000, 'testTag', `vocal volume failed, error code: ${e}`);
   }
   ```

6. 设置或获取无麦K歌音效。

   在无麦K歌过程中，可以切换不同的K歌音效。

   ```TypeScript
   try {
   let mfKaraokeManager: autoAudio.MicFreeKaraokeManager = autoAudio.getMicFreeKaraokeManager();
   // 设置K歌音效为KTV
   let result: boolean = await mfKaraokeManager.setKaraokeEffect(autoAudio.KaraokeEffect.KTV);
   hilog.info(0x0000, 'testTag', `setKaraokeEffect(KTV) result: ${result}`);
   // 获取K歌音效
   let effect: autoAudio.KaraokeEffect = await mfKaraokeManager.getKaraokeEffect();
   hilog.info(0x0000, 'testTag', `getKaraokeEffect: ${effect}`);
   } catch (e) {
   hilog.error(0x0000, 'testTag', `karaoke effect failed, error code: ${e}`);
   }
   ```

7. 监听或取消监听状态变化事件。

   在无麦K歌过程中，可以监听开关状态、人声音量和音效的变化事件，及时更新UI或业务状态。

   ```TypeScript
   try {
     let mfKaraokeManager: autoAudio.MicFreeKaraokeManager = autoAudio.getMicFreeKaraokeManager();
     hilog.info(0x0000, 'testTag', '[API_MicFreeKaraokeListeners] begin');
     // 监听开关状态变化
     const switchStatusCallback: Callback<boolean> = (status: boolean) => {
       hilog.info(0x0000, 'testTag', `switch status changed: ${status}`);
     };
     mfKaraokeManager.onSwitchStatusChange(switchStatusCallback);
     // 监听人声音量变化
     const vocalVolumeCallback: Callback<number> = (volume: number) => {
       hilog.info(0x0000, 'testTag', `vocal volume changed: ${volume}`);
     };
     mfKaraokeManager.onVocalVolumeChange(vocalVolumeCallback);
     // 监听音效变化
     const soundEffectCallback: Callback<autoAudio.KaraokeEffect> = (effect: autoAudio.KaraokeEffect) => {
       hilog.info(0x0000, 'testTag', `sound effect changed: ${effect}`);
     };
     mfKaraokeManager.onSoundEffectChange(soundEffectCallback);
     // 模拟开关操作
     let result: boolean = await mfKaraokeManager.setSwitchStatus(true);
     hilog.info(0x0000, 'testTag', `Set karaoke switch(true) = ${result}!`);
     result = await mfKaraokeManager.setSwitchStatus(false);
     hilog.info(0x0000, 'testTag', `Set karaoke switch(false) = ${result}!`);
     // 模拟人声音量操作
     result = await mfKaraokeManager.setVocalVolume(33);
     hilog.info(0x0000, 'testTag', `Set karaoke vocal volume(33) = ${result}!`);
     // 模拟音效操作
     result = await mfKaraokeManager.setKaraokeEffect(autoAudio.KaraokeEffect.KTV);
     hilog.info(0x0000, 'testTag', `Set karaoke effect(KTV) = ${result}!`);

     // 应用退出或不再需要监听这些状态变化时
     mfKaraokeManager.offSwitchStatusChange(switchStatusCallback);
     mfKaraokeManager.offVocalVolumeChange(vocalVolumeCallback);
     mfKaraokeManager.offSoundEffectChange(soundEffectCallback);
   } catch (e) {
     hilog.error(0x0000, 'testTag', `mic free karaoke listeners error, error code: ${e}`);
   }
   ```

