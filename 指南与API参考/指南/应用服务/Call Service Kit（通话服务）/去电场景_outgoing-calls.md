# 去电场景

## 场景介绍

应用主动发起音/视频通话，称为去电场景。

去电场景，由于应用在前台，不需要横幅通知，只在屏幕左上角，展示通话胶囊。去电场景的效果图展示如下：

|**语音去电(正在呼叫)**|**语音去电（通话中）**|**视频去电（正在呼叫）**|**视频去电（通话中）**|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/ZaOYLBDDTO6THaayRj8K_Q/zh-cn_image_0000002806146266.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=73E048D3280E8BB4FCB4143F16B1C1EE8DF56FAB7AB2D6DAF5ED0657ABA797DD)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/CM-8Ppg9RMWo9zti0Egwjg/zh-cn_image_0000002834386025.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0007C9A4CF0115EC1C94893A633C0FEBFE4EB3D68F9B240A9107728FE676DCC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/wTm0t0haT-KzFCDjQQItFA/zh-cn_image_0000002805986338.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3E7B683D718160846B568DF4610A14F1429CAE4C80366128182B15EC80D06BC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/jGAkFw_DSumPounrtHSCcA/zh-cn_image_0000002834466019.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C76434D9A6F8E5B5376909536F992E1B53CE5ADAF3A5A657186974678F56A82)|

去电场景，用户也可以拉起通知中心面板，在实况窗横幅上做静音与解除静音、挂断通话等操作。

|**去电实况窗通知（正在呼叫）**|**去电实况窗通知（通话中）**|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/NXTLRd_4Ss-QM8cxYx1NWA/zh-cn_image_0000002806146268.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5B076A64204987D928FB6BD7871A630D3D690C6B20C85CBA6707128A7B199EA)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/Zn_sCcTMTyS4D-g8DuK8aQ/zh-cn_image_0000002834386027.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A3C20221F813B6ED3C228174B34B9995546FBCCC9CD0789C6AA7A3540001F8A)|

## 约束与限制

去电场景支持Phone、Tablet设备，并从6.0.0(20)版本开始支持Wearable设备，6.1.1(24)版本开始支持PC/2in1设备。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/d1ab_ZpvRr2xrNArpZv3lQ/zh-cn_image_0000002805986340.jpg?HW-CC-KV=V1&HW-CC-Date=20261215T061722Z&HW-CC-Expire=31536000000&HW-CC-Sign=F30F08AA619791BDFCB8AF86976949974788346880E81A0031F5A85E8C30E9D7)

## 接口说明

去电场景的接口，由[voipCall](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall)提供。

|接口名|描述|
|:-----------------------------------------------------------------------------------------------------|:---------------------|
|on(type: 'voipCallUiEvent', callback: Callback<VoipCallUiEventInfo>): void|订阅voipCallUiEvent事件。|
|off(type: 'voipCallUiEvent', callback?: Callback<VoipCallUiEventInfo>): void|取消订阅voipCallUiEvent事件。|
|reportOutgoingCall(voipCallAttribute: VoipCallAttribute): Promise<ErrorReason>|上报去电。|
|reportCallAudioEventChange(callId: string, callAudioEvent: CallAudioEvent): Promise<void>|上报音频事件。|
|reportCallStateChange(callId: string, callState: VoipCallState): Promise<void>|上报通话状态改变。|
|reportCallStateChange(callId: string, callState: VoipCallState, callType: VoipCallType): Promise<void>|上报通话状态改变，并指定通话类型。|

## 开发步骤

去电场景的开发步骤与来电场景相似。

1. 导入相关依赖。

   ```typescript
   import { voipCall } from '@kit.CallServiceKit';
   import { image } from '@kit.ImageKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   ```

2. 为了感知到用户在实况窗上做的静音与解除静音、挂断通话等操作，应用需要注册voipCallUiEvent事件。建议在上报去电之前注册。

   示例代码如下：

   ```typescript
   // 注册voipCallUiEvent事件
   voipCall.on('voipCallUiEvent', callback => {
     hilog.info(0x0000, 'CallDemo', 'Succeeded in registering voipCallUiEvent');
   });
   ```

3. 应用内部建立通话连接之后，需要向Call Service Kit上报去电，并携带通话信息，详见[VoipCallAttribute](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcallattribute)。

   系统会在屏幕左上角，展示通话胶囊。

   以语音去电为例，示例代码如下：

   ```typescript
   // 构建上报去电的参数
   let voipCallAttribute: voipCall.VoipCallAttribute = {
     callId: 'callId123',
     voipCallType: voipCall.VoipCallType.VOIP_CALL_VOICE,
     userName: 'Jack',
     userProfile: image.createPixelMapSync(new ArrayBuffer(100), { size: { width: 90, height: 90 } }),
     abilityName: 'VoipCallAbility',
     voipCallState: voipCall.VoipCallState.VOIP_CALL_STATE_DIALING,  // 去电的状态必须是DIALING
     showBannerForIncomingCall: true
   };

   // 向Call Service Kit上报去电
   voipCall.reportOutgoingCall(voipCallAttribute).then(errorReason => {
     if (errorReason == voipCall.ErrorReason.ERROR_NONE) {
       hilog.info(0x0000, 'CallDemo', 'Succeeded in reporting the outgoing call');
     } else {
       hilog.error(0x0000, 'CallDemo', 'Failed to report the outgoing call: %{public}d', errorReason);
     }
   });
   ```

   > 注意
   >
   > 上报去电时，通话状态必须是VOIP_CALL_STATE_DIALING，否则Call Service Kit会认为参数不合法而返回[1007200001 参数无效](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-error-code#section1007200001-参数无效)。
4. 如果对端接听，应用需要向Call Service Kit上报通话状态[VOIP_CALL_STATE_ACTIVE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcallstate)。系统会更新通话胶囊，开始展示通话计时。

   示例代码如下：

   ```typescript
   // ...应用服务器收到对端接听的消息
   let answeredCallId = '123456'; // 与reportOutgoingCall携带callId一致，应用内通话唯一ID。

   // 向Call Service Kit上报通话状态
   voipCall.reportCallStateChange(answeredCallId, voipCall.VoipCallState.VOIP_CALL_STATE_ACTIVE);
   ```

5. 去电场景，用户也可以拉起通知中心面板，在实况窗通知上执行静音或解除静音。

   开发方法与来电场景相同，详见[来电场景：静音与解除静音](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/incoming-calls#开发步骤)。
6. 去电场景，用户也可以拉起通知中心面板，在实况窗通知上点击挂断。

   开发方式与来电场景相同，详见[来电场景：用户点击挂断](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/incoming-calls#开发步骤)。
7. 通话结束后，可以解除voipCallUiEvent事件。

   示例代码如下：

   ```typescript
   // 解除voipCallUiEvent事件
   voipCall.off('voipCallUiEvent', callback => {
     hilog.info(0x0000, 'CallDemo', `Succeeded in unRegistering voipCallUiEvent, callId: ${callback.callId}`);
   });
   ```

