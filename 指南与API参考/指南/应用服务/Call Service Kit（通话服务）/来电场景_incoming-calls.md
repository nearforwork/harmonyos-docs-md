# 来电场景

## 场景介绍

应用接收到来自网络的音/视频通话，称为来电场景。

来电场景的效果图展示如下：

|**语音来电**|**视频来电**|**视频来电（不支持语音接听**）|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/SU2i59TKQAK6LZxwegBM1w/zh-cn_image_0000002812585944.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=88D3CB979741ABD99FC44EAF865DC47221205F5538ED4260F8B12E559F4F33FD)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/7fhe-WWKQzGFdOvIeNL85A/zh-cn_image_0000002812745948.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=639CD1A1E581E8CDE9D6F7274C4E354174EDD4C0C9F56A842D2B42ADAF796133)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/78ch9TjIRS6lqdXvYDNSRg/zh-cn_image_0000002840745793.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=20734DBD27A0F34DED6CDF7AAFD6A0D6406D763829E0641B9E2A26C5208E55D9)|
|**通话中**|**锁屏语音来电**|**锁屏视频来电**|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/QThElz4ZQNa-4Eyef27GrA/zh-cn_image_0000002840625803.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=27E02B1B6AFF6401252191DEACA02830B68B96785C6F1DD65BBBA360675DBFBC)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/xEkIEpuzQCucetaLhxYoFg/zh-cn_image_0000002812585946.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=293E40B2AE24D2ECE04296AD52E56794C8A76A9419A1BF98F4F3C8BE7B0D3878)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/CUfPsMBkSuGJCfSclLGpww/zh-cn_image_0000002812745950.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAF71C93D6D08C5D1B1118D34FF77A42312CE5DB4B45BA1EA05AF13C602CF603)|

## 约束与限制

来电场景支持Phone、Tablet设备，并从API版本6.0.0(20)开始新增支持Wearable设备，API版本6.1.1(24)开始新增支持PC/2in1设备，API版本26.0.1开始新增支持Car设备。

## 业务流程

### 来电场景：接听流程图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/dXuIQbjFRDa8uwLW2tbu4A/zh-cn_image_0000002840745795.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=55D60C72CCFC7BA5821CC43831035E3C5818DAB935E264080797399D938C4E88)

### 来电场景：拒接流程图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/Kq5Efh7YTKq_l5-b-UKyJg/zh-cn_image_0000002840625805.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E0EB939883B093099F9994223E20E38EB3BEDC659ACD408B5A4C28A92E90735)

## 接口说明

来电场景的接口，由[voipCall](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall)提供。

|接口名|描述|
|:-----------------------------------------------------------------------------------------------------|:---------------------|
|on(type: 'voipCallUiEvent', callback: Callback<VoipCallUiEventInfo>): void|订阅voipCallUiEvent事件。|
|off(type: 'voipCallUiEvent', callback?: Callback<VoipCallUiEventInfo>): void|取消订阅voipCallUiEvent事件。|
|reportIncomingCall(voipCallAttribute: VoipCallAttribute): Promise<ErrorReason>|上报来电。|
|reportCallAudioEventChange(callId: string, callAudioEvent: CallAudioEvent): Promise<void>|上报音频事件。|
|reportCallStateChange(callId: string, callState: VoipCallState): Promise<void>|上报通话状态改变。|
|reportCallStateChange(callId: string, callState: VoipCallState, callType: VoipCallType): Promise<void>|上报通话状态改变，并指定通话类型。|

## 开发步骤

1. 导入相关依赖。

   ```typescript
   import { voipCall } from '@kit.CallServiceKit';
   import { image } from '@kit.ImageKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   ```

2. 为了感知到用户在横幅通知上做的接听、挂断、静音与解除静音等操作，应用需要注册voipCallUiEvent事件。建议在上报来电之前注册。

   示例代码如下：

   ```typescript
   // 注册voipCallUiEvent事件
   voipCall.on('voipCallUiEvent', callback => {
     hilog.info(0x0000, 'CallDemo', 'Succeeded in registering voipCallUiEvent');
   });
   ```

3. 应用内部建立通话连接之后，需要向Call Service Kit上报来电，并携带通话信息，详见[VoipCallAttribute](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcallattribute)。

   如果当时应用在后台，系统会展示来电横幅。

   示例代码如下：

   ```typescript
   // 构造上报来电的参数
   let voipCallAttribute: voipCall.VoipCallAttribute = {
     callId: 'callId123',
     voipCallType: voipCall.VoipCallType.VOIP_CALL_VOICE,
     userName: 'Callman',
     userProfile: image.createPixelMapSync(new ArrayBuffer(100), { size: { width: 90, height: 90 } }),
     abilityName: 'VoipCallAbility',
     voipCallState: voipCall.VoipCallState.VOIP_CALL_STATE_RINGING,
     showBannerForIncomingCall: true
   };

   // 上报来电
   voipCall.reportIncomingCall(voipCallAttribute).then(errorReason => {
     if (errorReason == voipCall.ErrorReason.ERROR_NONE) {
       hilog.info(0x0000, 'CallDemo', 'Succeeded in reporting the incoming call');
     } else {
       hilog.error(0x0000, 'CallDemo', 'Failed to report the incoming call: %{public}d', errorReason);
     }
   });
   ```

   对于视频通话，可以通过参数[isVoiceAnswerSupported](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcallattribute)指定是否允许语音接听，示例代码如下：

   ```typescript
   // 构造上报来电的参数
   let voipCallAttribute: voipCall.VoipCallAttribute = {
     callId: 'callId123',
     voipCallType: voipCall.VoipCallType.VOIP_CALL_VIDEO,
     userName: 'Jack',
     userProfile: image.createPixelMapSync(new ArrayBuffer(100), { size: { width: 90, height: 90 } }),
     abilityName: 'VoipCallAbility',
     voipCallState: voipCall.VoipCallState.VOIP_CALL_STATE_RINGING,
     showBannerForIncomingCall: true,
     isVoiceAnswerSupported: false  // 视频通话不支持语音接听
   };
   ```

4. 接收到来电之后，用户可以选择接听或拒接。

   接听有两种开发方式：上报两次状态、只上报一次状态。
   * 上报两次状态（推荐）。

     以语音通话为例，应用在接收到[VOIP_CALL_EVENT_VOICE_ANSWER](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcalluievent)事件回调之后，立即向Call Service Kit上报[VOIP_CALL_STATE_ANSWERED](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcallstate)状态，并同时执行应用内接听。

     在完成应用内接听之后，再向Call Service Kit上报[VOIP_CALL_STATE_ACTIVE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcallstate)状态，系统会更新通话横幅。

     示例代码如下：

     ```typescript
     voipCall.on('voipCallUiEvent', callback => {
       if (callback?.voipCallUiEvent == voipCall.VoipCallUiEvent.VOIP_CALL_EVENT_VOICE_ANSWER) {
         // 立即向Call Service Kit上报answered状态
         voipCall.reportCallStateChange(callback.callId, voipCall.VoipCallState.VOIP_CALL_STATE_ANSWERED);

         // ...在应用内完成接听

         // 应用内接听后，向Call Service Kit上报active状态
         voipCall.reportCallStateChange(callback.callId, voipCall.VoipCallState.VOIP_CALL_STATE_ACTIVE);
       }
     });
     ```

     接听过程的效果图展示如下：

     |**正在接通**|**接通后**|
     |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
     |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/iMSZWhMATh-S0rTKWRZuvQ/zh-cn_image_0000002812585948.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=27F758E6546BC80228CFA97537559A52DD873C20BC35CC121CEFED2DE3749488)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/AksxDGoOQc6uV0t8Nr1n0g/zh-cn_image_0000002840625803.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=964DE7B47C4589F2D4B97B465139F5D6E9C5DBCC463240CD009FBAD44912A2E1)|

     > 说明
     >
     > 通话接听时，上报两次状态的好处是：
     >
     > 因为网络等原因，从用户点击接听，到通话真正被接通的时间间隔可能比较长（比如，1s左右）。这段时间，如果横幅通知的样式不变，一直停留在来电状态，用户可能认为点击接听无响应，体验不好。
     >
     > 上报两次状态，可以在接听的过程中，在界面上给用户以反馈。
   * 只上报一次状态。

   以语音通话为例，应用在接收到[VOIP_CALL_EVENT_VOICE_ANSWER](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcalluievent)事件回调之后，执行应用内接听。

   一直到完成应用内接听后，再向Call Service Kit上报[VOIP_CALL_STATE_ACTIVE](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcallstate)状态。

   示例代码如下：

   ```typescript
   voipCall.on('voipCallUiEvent', callback => {
     if (callback?.voipCallUiEvent == voipCall.VoipCallUiEvent.VOIP_CALL_EVENT_VOICE_ANSWER) {
       // ...在应用内完成接听

       // 应用内接听后，向Call Service Kit上报通话状态
       voipCall.reportCallStateChange(callback.callId, voipCall.VoipCallState.VOIP_CALL_STATE_ACTIVE);
     }
   });
   ```

   如果用户在横幅通知上点击拒接，则应用在接收到[VOIP_CALL_EVENT_REJECT](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcalluievent)事件回调之后，在应用内完成拒接，然后向Call Service Kit 上报[VOIP_CALL_STATE_DISCONNECTED](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcallstate)状态，系统会取消横幅通知。

   拒接之后，应用可跳过5、6步，直接看第7步。

   拒接的示例代码如下：

   ```typescript
   voipCall.on('voipCallUiEvent', callback => {
     if (callback?.voipCallUiEvent == voipCall.VoipCallUiEvent.VOIP_CALL_EVENT_REJECT) {
       // ...应用内完成拒接

       // 向Call Service Kit上报通话状态
       voipCall.reportCallStateChange(callback.callId, voipCall.VoipCallState.VOIP_CALL_STATE_DISCONNECTED);
     }
   });
   ```

5. 在通话过程中，用户可以根据需要，可以静音或解除静音。

   以静音为例，用户在横幅上点击静音，Call Service Kit会给应用回调[VOIP_CALL_EVENT_MUTED](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcalluievent)事件。

   应用在完成静音后，应向Call Service Kit上报[AUDIO_EVENT_MUTED](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#callaudioevent)音频状态。

   示例代码如下：

   ```typescript
   voipCall.on('voipCallUiEvent', callback => {
     if (callback?.voipCallUiEvent == voipCall.VoipCallUiEvent.VOIP_CALL_EVENT_MUTED) {
       // 向Call Service Kit上报静音
       voipCall.reportCallAudioEventChange(callback.callId, voipCall.CallAudioEvent.AUDIO_EVENT_MUTED);
     } else if (callback?.voipCallUiEvent == voipCall.VoipCallUiEvent.VOIP_CALL_EVENT_UNMUTED) {
       // 向Call Service Kit上报解除静音
       voipCall.reportCallAudioEventChange(callback.callId, voipCall.CallAudioEvent.AUDIO_EVENT_UNMUTED);
     }
   });
   ```

   静音、解除静音的横幅通知效果图展示如下：

   |**静音**|**解除静音**|
   |:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/sViPSerxRomuD_tb6fgxCA/zh-cn_image_0000002812745952.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A40F569A94310BEE3EC68B6FBA07CCB9CE73A6A75AB208F9B92E615A5242718)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/9Dapt4jSQHma0ep1Ycud7A/zh-cn_image_0000002840625803.jpg?HW-CC-KV=V1&HW-CC-Date=20261221T083100Z&HW-CC-Expire=31536000000&HW-CC-Sign=9888077A57400313627E79559758DCF0820B3BF84F9A9B2B5A8C2208828F7E30)|

6. 用户在横幅点击挂断，Call Service Kit会给应用回调[VOIP_CALL_EVENT_HANGUP](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcalluievent)事件。

   应用收到该事件后，应在应用内完成挂断，然后，向Call Service Kit上报[VOIP_CALL_STATE_DISCONNECTED](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/call-voipcall#voipcallstate)状态，系统会取消横幅通知。

   示例代码如下：

   ```typescript
   voipCall.on('voipCallUiEvent', callback => {
     if (callback?.voipCallUiEvent == voipCall.VoipCallUiEvent.VOIP_CALL_EVENT_HANGUP) {
       // ...应用内完成挂断

       // 向Call Service Kit上报通话状态
       voipCall.reportCallStateChange(callback.callId, voipCall.VoipCallState.VOIP_CALL_STATE_DISCONNECTED);
     }
   });
   ```

7. 通话结束后，应用不再需要感知到用户在通话横幅上的操作，可以解除voipCallUiEvent事件。

   示例代码如下：

   ```typescript
   // 解除voipCallUiEvent事件
   voipCall.off('voipCallUiEvent', callback => {
     hilog.info(0x0000, 'CallDemo', `Succeeded in unRegistering voipCallUiEvent, callId: ${callback.callId}`);
   });
   ```

