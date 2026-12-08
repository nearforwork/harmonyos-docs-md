# 来电场景

## 场景介绍

应用接收到来自网络的音/视频通话，称为来电场景。

来电场景的效果图展示如下：

|**语音来电**|**视频来电**|**视频来电（不支持语音接听**）|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/Cg_EKbBpRsqtPPIoYop-fg/zh-cn_image_0000002829747855.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=3703EFE40E0007034795B61D23E7A9C2542D5AA5BBEB54351E223958361354E9)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/uKbqnuHsSqKiZu9FYWlYnw/zh-cn_image_0000002801308002.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E86A985D7A665C96357916B7C39882A4574ADE26B601A5CA85A7487D063224C)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/NQAUoBjCTwqqZOCUFaxhvQ/zh-cn_image_0000002801148060.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=36E0E344FC70D1FC129A7FC268E2B8557F4F419B70A22A13C0FADDE7D2472D30)|
|**通话中**|**锁屏语音来电**|**锁屏视频来电**|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/mLW6wq7lQ5-tSNkMgUDnOw/zh-cn_image_0000002829707915.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A7B017DEE4DD0B7CFB32F617E4346EFB0CD6866C8B1F41639544AFE77A1BFBF)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/eAr4rhUFRailGnPDXDFZqw/zh-cn_image_0000002829747857.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=C79930CA1EF3106AC6AF89C9DFD626959D7E50F5C9FBDDFBF66C741A76397E0A)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/nlv57pL2R9SyjEfGB1ViRQ/zh-cn_image_0000002801308004.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=61DEB6C90FD958754CA34655F37B2C2CD556F828A1F19EE739FC3640FBA1AB92)|

## 约束与限制

来电场景支持Phone、Tablet设备，并从6.0.0(20)版本开始支持Wearable设备，6.1.1(24)版本开始支持PC/2in1设备。

## 业务流程

### 来电场景：接听流程图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/6BGaaG1gSmmFLimXUWecJw/zh-cn_image_0000002801148062.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=22B00F1CF3EB29890575367C89A5C6011D055B4E68A6B49955AFDDD415330BBB)

### 来电场景：拒接流程图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/01Y7ZfXNRVeBsHL_-Kh5uw/zh-cn_image_0000002829707917.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CBF9BE400232014AF61B6647A997A834CD32FC504406D89FA74A3C8BC939CD6)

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
     |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/nDyELp_iSqKZGBvc1XdJPg/zh-cn_image_0000002829747859.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=32ECE3DE4F2FC46ED0ECC7DCB06C01BD53B67193D88BC07D34F99EC6D6907E19)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/KPBLbGmvSkiD4kZw7kfrAA/zh-cn_image_0000002829707915.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=A84DC09CF443DBE62CA49D809EC87DF601C2C76F3EABD0A34CDC0C2852E6CEE3)|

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
   |![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/mg9MkzlpT4y00CIpzSY5rA/zh-cn_image_0000002801308006.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=345CA93332833DCAD16E538C292ED5CF479628E0AD38496B7BFC48C12C17C170)|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/8GwO03HJSRGzCOUE1iMGhg/zh-cn_image_0000002829707915.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=15B0382DB03F77BBDC8FD1652CC176CDF4BCF507DD74C60D48EDF535BD654AC2)|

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

