# 基于AudioRenderer播放PCM音频

## 概述

AudioRenderer是用于音频播放的ArkTS API，仅支持PCM格式的音频。指导开发者使用AudioRenderer接口实现播放PCM音频的功能，主要涉及基本播控、精准跳转、静音播放、倍速播放、音量控制、焦点管理、后台播放与接入播控中心、冷启动等开发场景。

本文是音频播放系列文章的第1篇，实现的功能效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/oM9GnnOmQNqiqT5_o4lwpA/en-us_image_0000003600141444.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=153B4892A7D64BC01D15A3703F754F4841A48B0617550EC4C686149338718FEB) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/z4eM1lpFQbCn4W2gGpSUqg/en-us_image_0000003600199986.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=82D4B46A6942C0B3310E840C557FA04B0C1AE99C863B8B9B5C7BC6A80BA01F33)
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/RQojU4F8TWaDf6sP5-mPog/en-us_image_0000003600081498.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0DDBE131D22FD87D10F24B7FAF359293E619DEB640CC90128D35CDF9CC58CB4 "Click to enlarge")

## 场景分析

|场景名称|描述|实现方案|
|:-------------------------------------------------------------------------------------------------|:--------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[基础播控](#基础播控)|音频资源的加载、播放、暂停、退出等操作。|使用[Interface (AudioRenderer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer)接口实现。|
|[跳转播放](#跳转播放)|滑动进度条精准跳转到指定时间进行播放。|使用[Slider](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/ts-basic-components-slider)组件实现进度条，在AudioRenderer的[on('writeData')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#onwritedata11)回调中触发进度调节。|
|[静音播放](#静音播放)|点击按钮设置静音播放。|使用[Interface (AudioRenderer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer)的[setSilentModeAndMixWithOthers()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#setsilentmodeandmixwithothers12)方法控制静音状态。|
|[切换歌曲播放](#切换歌曲播放)|点击上一首或下一首或歌单列表中的歌曲进行不同歌曲播放。|在AudioRenderer的[on('writeData')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#onwritedata11)回调中，将获取到的不同的歌曲资源写入数据缓冲区，实现播放不同歌曲的功能。|
|[倍速设置](#倍速设置)|选择不同档位调节播放速度。|使用[Interface (AudioRenderer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer)的[setSpeed()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#setspeed11)设置播放倍速。|
|[音量设置](#音量设置)|滑动音量调节面板调节播放音量。|使用[Interface (AudioRenderer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer)的[setVolume()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#setvolume9)设置播放音量。|
|[接入播控中心](#接入播控中心)|通过播控中心，控制播放、暂停、切换音频、调整播放进度、切换循环模式。|通过[AVSession Kit（音视频播控服务）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/avsession-kit)实现音频应用接入播控中心。|
|[后台播放](#后台播放)|音频切换到后台播放。|接入播控中心，在此基础上申请后台运行权限并创建长时后台任务，从而实现音频在后台持续播放的功能。|
|[接入播控中心冷启动和历史歌单](#接入播控中心冷启动和历史歌单)|应用退出后，播控中心显示历史歌单，点击播控中心播放按钮拉起应用播放，或者点击歌单拉起应用播放。|注册并适配后台启动模式的[接入方案](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-habit-rec-access-programme)，即可实现接入。|
|[低功耗音频播放](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/power-saving-for-playback)|低功耗音频播放是一种通过软硬芯协同设计实现的音频渲染方案。其核心机制是增大音频渲染器的内部缓存，使系统能够一次性填充大量音频数据，从而允许主处理器长时间休眠，减少频繁处理音频数据的功耗，显著降低系统级功耗负载。|具体介绍和实现方案参考：[低功耗音频播放](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/power-saving-for-playback)。|

## 基础播控

### 场景描述

通过[Interface (AudioRenderer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer)实现基础的音频播放控制能力，包括音频资源加载、播放、暂停、停止及退出等操作。
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/U1uy5Qw7SVqtZ_du4FyK9Q/en-us_image_0000003600141445.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=E705901C43904D690D18D74C0375FBD606115DA3EF7332A0FA0B48E4114F9AEA "Click to enlarge")

### 实现原理

开发者可以通过[Interface (AudioRenderer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer)的接口，创建AudioRenderer实例，在AudioRenderer的[on('writeData')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#onwritedata11)回调中，将获取的歌曲资源写入回调事件中，实现资源加载。通过AudioRenderer的[start()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#start8)、[pause()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#pause8)、[stop()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#stop8)和[release()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#release8)接口实现音频的播放、暂停、停止和资源释放操作。

[Interface (AudioRenderer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer)中的不同接口调用和其状态的变化关系参考[使用AudioRenderer开发音频播放功能(ArkTS)](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/using-audiorenderer-for-playback)。

### 开发步骤

1. 创建AudioRenderer实例。

   ```TypeScript
   public async initAudioRenderer() {
     if (this.audioRenderer) {
       await this.audioRenderer.release();
       Logger.info(TAG, 'audioRenderer release ')
     }
     let audioStreamInfo: audio.AudioStreamInfo = {
       samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_48000,
       channels: audio.AudioChannel.CHANNEL_2,
       sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE,
       encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW
     };

     let audioRendererInfo: audio.AudioRendererInfo = {
       usage: audio.StreamUsage.STREAM_USAGE_MUSIC,
       rendererFlags: 0,
       volumeMode: audio.AudioVolumeMode.SYSTEM_GLOBAL
     };

     let audioRendererOptions: audio.AudioRendererOptions = {
       streamInfo: audioStreamInfo,
       rendererInfo: audioRendererInfo
     };
     try {
       let audioRenderer = await audio.createAudioRenderer(audioRendererOptions);
       Logger.info(TAG, 'Invoke createAudioRenderer succeeded.');
       this.audioRenderer = audioRenderer;
       this.setAudioRendererCallbacks();
     } catch (err) {
       Logger.error(TAG, `Invoke createAudioRenderer failed, message is ${err}`);
     }
   }
   ```

2. 加载歌曲资源。

   ```TypeScript
   public loadSongAsset(songRawFileDescriptor: resourceManager.RawFileDescriptor) {
     if (!songRawFileDescriptor) {
       Logger.error(TAG, `loadSongAsset failed: songRawFileDescriptor get failed`);
       return;
     }
     this.initOffset = songRawFileDescriptor.offset;
     this.currentOffset = this.initOffset;
     Logger.info(TAG, `current currentOffset is ${this.currentOffset}`)
     this.bufferNeedRead = songRawFileDescriptor.length;
     this.bufferRead = 0;
     this.songRawFileDescriptor = songRawFileDescriptor;
   }
   ```

3. 设置[on('writeData')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#onwritedata11)回调，将获取的歌曲资源写入回调事件中，实现资源加载。

   ```TypeScript
   // Set the data read retrieval call function
   private setWriteDataCallback() {
     if (!this.audioRenderer) {
       Logger.error(TAG, 'writeData fail, audioRenderer is undefined');
       return;
     }
     let secondBufferWalk = SECOND_BUFFER_WALK;
     let bufferWalk = 0;
     let lastFd: number | undefined = undefined;
     let options: Options;
     try {
       this.audioRenderer.on('writeData', (buffer) => {
         if (this.isStopped || !this.songRawFileDescriptor || !this.songRawFileDescriptor.fd) {
           return;
         }
         if (lastFd !== this.songRawFileDescriptor.fd) {
           lastFd = this.songRawFileDescriptor.fd;
           bufferWalk = 0;
         }
         options = {
           offset: this.currentOffset,
           length: buffer.byteLength
         };
         try {
           fileIo.readSync(this.songRawFileDescriptor.fd, buffer, options);
         } catch (err) {
           Logger.error(TAG, `readSync failed,code is ${(err as BusinessError).code},message is ${(err as BusinessError).message}`);
           return;
         }
         this.currentOffset += buffer.byteLength;
         this.bufferRead = this.currentOffset - this.initOffset;
         bufferWalk += buffer.byteLength;
         if (this.bufferRead <= this.bufferNeedRead) {
           if (bufferWalk >= secondBufferWalk) { // 1s seek
             let curMs = MediaTools.getMsFromByteLength(this.bufferRead);
             this.seek(curMs);
             bufferWalk = 0;
           }
         } else {
           bufferWalk = 0;
           let curMs = MediaTools.getMsFromByteLength(this.songRawFileDescriptor.length);
           Logger.info(TAG, 'setWriteDataCallback CurMs is ' + curMs);
           this.seek(curMs);
           if (!this.isStopped) {
             this.isStopped = true;
             MediaControlCenterCallbackAction.getInstance().doPlayNextAction();
           }
         }
       })
     } catch (error) {
       Logger.error(`writeData Failed. ${error.code} message ${error.message}`);
     }
   }
   ```

4. 开始播放。

   ```TypeScript
   // play music.
   public async play() {
     if (!this.audioRenderer) {
       Logger.error(TAG, `audioRenderer is undefined.`);
       return;
     }
     try {
       this.isStopped = false;
       this.isPlaying = true;
       await this.audioRenderer.start().catch((err: BusinessError) => {
         Logger.error(TAG, `start failed,code is ${err.code},message is ${err.message}`);
         this.isStopped = true;
         this.isPlaying = false;
         MediaControlCenterCallbackAction.getInstance().doPauseAction();
       })
     } catch (e) {
       this.isStopped = true;
       this.isPlaying = false;
       MediaControlCenterCallbackAction.getInstance().doPauseAction();
       Logger.error(TAG, `start failed,audioRenderer is undefined`);
     }
   }
   ```

5. 暂停播放。

   ```TypeScript
   // Pause music.
   public async pause() {
     if (this.audioRenderer) {
       try {
         this.isPlaying = false;
         await this.audioRenderer.pause().catch((err: BusinessError) => {
           Logger.error(TAG, `pause failed,code is ${err.code},message is ${err.message}`);
         })
         Logger.info(TAG, 'pause success');
       } catch (e) {
         Logger.error(TAG, `pause failed,audioRenderer is undefined`);
       }
     }
   }
   ```

6. 停止播放。

   ```TypeScript
   // Stop music
   public async stop() {
     if (this.audioRenderer) {
       try {
         this.isStopped = true;
         this.isPlaying = false;
         await this.audioRenderer.stop().catch((err: BusinessError) => {
           Logger.error(TAG, `stop failed,code is ${err.code},message is ${err.message}`);
         })
         this.curMs = 0;
         await new Promise<void>((resolve) => setTimeout(resolve, 50));
         Logger.info(TAG, 'stop success');
       } catch (e) {
         Logger.error(TAG, `stop failed,audioRenderer is undefined`);
       }
     }
   }
   ```

7. 释放实例，退出播放。

   ```TypeScript
   // Release audioRenderer
   public async release() {
     this.isStopped = true;
     this.isPlaying = false;
     if (this.audioRenderer) {
       try {
         await AudioRendererController.getInstance().stop();
         await this.audioRenderer.release().catch((err: BusinessError) => {
           Logger.error(TAG, `release failed,code is ${err.code},message is ${err.message}`);
         })
         Logger.info(TAG, 'release success');
       } catch (err) {
         Logger.error(TAG,
           `release failed,audioRenderer is undefined, code is ${JSON.stringify(err.code)},
           message is ${JSON.stringify(err.message)}`);
       } finally {
         this.songRawFileDescriptor = undefined;
       }
     } else {
       this.songRawFileDescriptor = undefined;
     }
   }
   ```

## 跳转播放

### 场景描述

通过点击或拖动进度条精准跳转到指定时间进行播放。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/th55txaSSWGm1b0az1BQjg/en-us_image_0000003600199986.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=2838B35D81B41EA49156D0985729E439E555AEFE3C4B60493988809CC60B944E)

### 实现原理

在PCM文件中，每1秒时间对应的音频帧数是固定的，并且每音频帧的字节数是固定的，所以歌曲在不同时长对应的资源起始位置也可以计算出来。当用户拖动进度条到指定时间后，计算出当前时间对应当前资源的起始位置，在AudioRenderer的on('writeData')回调中，从对应的起始位置开始获取歌曲资源并写入回调中，从而实现跳转播放。另外一种方案可以参考[基于OHAudio播放PCM音频](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-playing-pcm-audio-based-ohaudio)中[跳转播放](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-playing-pcm-audio-based-ohaudio#跳转播放)的[实现原理](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-playing-pcm-audio-based-ohaudio#实现原理-1)一节。
> 说明
>
> 音频帧大小 = 通道数 * （采样位深 / 8），单位为字节。
>
> 每1秒PCM对应的字节数 = 1秒包含的音频帧数 * 音频帧大小 ，单位为字节。
>
> * 采样率：等于每秒帧数，采样率为48000代表每秒包含48000音频帧。使用[audio.createAudioRenderer()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-f#audiocreateaudiorenderer8)接口创建AudioRenderer实例时，通过配置[AudioRendererOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-i#audiorendereroptions8)属性，设置音频流信息[AudioStreamInfo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-i#audiostreaminfo8)中的采样率[AudioSamplingRate](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-e#audiosamplingrate8)来设置。
>
> * 通道数：决定音频帧大小，1帧 = 所有声道各取1个采样点。使用[audio.createAudioRenderer()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-f#audiocreateaudiorenderer8)接口创建AudioRenderer实例时，通过配置[AudioRendererOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-i#audiorendereroptions8)属性，设置音频流信息[AudioStreamInfo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-i#audiostreaminfo8)中的通道数[AudioChannel](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-e#audiochannel8)来设置。
>
> * 采样位深：决定音频帧大小，单位为位（bit)，1字节 = 8位。使用[audio.createAudioRenderer()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-f#audiocreateaudiorenderer8)接口创建AudioRenderer实例时，通过配置[AudioRendererOptions](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-i#audiorendereroptions8)属性，设置音频流信息[AudioStreamInfo](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-i#audiostreaminfo8)中的采样格式[AudioSampleFormat](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-e#audiosampleformat8)来获得，其对应关系如下表格。
>
> 按照[基础播控](#基础播控)的[开发步骤](#开发步骤)1创建AudioRenderer时配置的音频流信息是采样率48000，双声道，采样位深16bit。可以算出：
>
> 音频帧大小 = 2 * （16 / 8）= 4 字节；
>
> 每1秒PCM对应的字节数 = 48000 * 2 * （16 / 8） = 192000字节。

|**AudioSampleFormat枚举值**|对应采样位深|
|:-----------------------|:-----|
|SAMPLE_FORMAT_U8|8bit|
|SAMPLE_FORMAT_S16LE|16bit|
|SAMPLE_FORMAT_S24LE|24bit|
|SAMPLE_FORMAT_S32LE|32bit|
|SAMPLE_FORMAT_F32LE|32bit|

### 开发步骤

1. 计算每1秒PCM对应的字节数。

   ```TypeScript
   export const SECOND_BUFFER_WALK = 48000 * 2 * (16 / 8);
   ```

2. 计算跳转的目标时间对应的字节数。

   ```TypeScript
   static getOffsetFromTime(curMs: number) {
     return (curMs / 1000) * SECOND_BUFFER_WALK;
   }
   ```

3. 执行seek，结合文件的初始偏移值，算出目标时间对应的数据偏移位置。

   ```TypeScript
   // Seek play music.
   public seek(ms: number) {
     if (ms < 0) {
       Logger.error(TAG, 'Invalid seek position')
     }
     this.curMs = ms;
     this.currentOffset = this.initOffset + MediaTools.getOffsetFromTime(this.curMs);
     MediaControlCenterCallbackAction.getInstance().doUpdateProgressAction(ms);
   }
   ```

4. 在AudioRenderer的[on('writeData')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#onwritedata11)回调中，从对应的数据偏移位置开始获取歌曲资源并写入回调中。

   ```TypeScript
   // Set the data read retrieval call function
   private setWriteDataCallback() {
     if (!this.audioRenderer) {
       Logger.error(TAG, 'writeData fail, audioRenderer is undefined');
       return;
     }
     let secondBufferWalk = SECOND_BUFFER_WALK;
     let bufferWalk = 0;
     let lastFd: number | undefined = undefined;
     let options: Options;
     try {
       this.audioRenderer.on('writeData', (buffer) => {
         if (this.isStopped || !this.songRawFileDescriptor || !this.songRawFileDescriptor.fd) {
           return;
         }
         if (lastFd !== this.songRawFileDescriptor.fd) {
           lastFd = this.songRawFileDescriptor.fd;
           bufferWalk = 0;
         }
         options = {
           offset: this.currentOffset,
           length: buffer.byteLength
         };
         try {
           fileIo.readSync(this.songRawFileDescriptor.fd, buffer, options);
         } catch (err) {
           Logger.error(TAG, `readSync failed,code is ${(err as BusinessError).code},message is ${(err as BusinessError).message}`);
           return;
         }
         this.currentOffset += buffer.byteLength;
         this.bufferRead = this.currentOffset - this.initOffset;
         bufferWalk += buffer.byteLength;
         if (this.bufferRead <= this.bufferNeedRead) {
           if (bufferWalk >= secondBufferWalk) { // 1s seek
             let curMs = MediaTools.getMsFromByteLength(this.bufferRead);
             this.seek(curMs);
             bufferWalk = 0;
           }
         } else {
           bufferWalk = 0;
           let curMs = MediaTools.getMsFromByteLength(this.songRawFileDescriptor.length);
           Logger.info(TAG, 'setWriteDataCallback CurMs is ' + curMs);
           this.seek(curMs);
           if (!this.isStopped) {
             this.isStopped = true;
             MediaControlCenterCallbackAction.getInstance().doPlayNextAction();
           }
         }
       })
     } catch (error) {
       Logger.error(`writeData Failed. ${error.code} message ${error.message}`);
     }
   }
   ```

## 静音播放

### 场景描述

通过界面按钮快捷切换音频播放静音模式，实现一键开启或关闭静音模式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/LDdFuEIwQ82SY4tLCy4gOg/en-us_image_0000003600199987.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=A73C335ECB96F7ADB031D0A3E080BCED5C4B16827666375E73389A64E7A20B02)

### 实现原理

使用[Interface (AudioRenderer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer)的[setSilentModeAndMixWithOthers()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#setsilentmodeandmixwithothers12)方法来开启或关闭静音模式，参数设置为true，表示开启静音播放模式。

### 开发步骤

调用[setSilentModeAndMixWithOthers()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#setsilentmodeandmixwithothers12)接口，开启或关闭静音模式。

```TypeScript
// Set the silent mode
public setSilentMode(isSupportSilent: boolean = false) {
  if (!this.audioRenderer || !this.context) {
    return;
  }
  this.audioRenderer.setSilentModeAndMixWithOthers(isSupportSilent);
  AppStorage.setOrCreate(AppStorageKeyConstants.KEY_IS_SILENT_MODE, isSupportSilent);
}
```

## 切换歌曲播放

### 场景描述

点击上一首或下一首或歌单列表中的歌曲进行不同歌曲播放。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/jAgfX71fQQmIzInxPKqW8A/en-us_image_0000003600081499.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFF73C24C807F7E22C5A2CE1B6EE40AF77CEB7A6DAD7AC80B40FD7CC0272D84C)

### 实现原理

通过加载不同的资源文件，并在AudioRenderer的[on('writeData')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#onwritedata11)回调中，读取资源数据，从而完成歌曲切换场景。

### 开发步骤

1. 停止当前播放的歌曲，并且清空缓存，防止杂音。

   ```TypeScript
   // Stop music
   public async stop() {
     if (this.audioRenderer) {
       try {
         this.isStopped = true;
         this.isPlaying = false;
         await this.audioRenderer.stop().catch((err: BusinessError) => {
           Logger.error(TAG, `stop failed,code is ${err.code},message is ${err.message}`);
         })
         this.curMs = 0;
         await new Promise<void>((resolve) => setTimeout(resolve, 50));
         Logger.info(TAG, 'stop success');
       } catch (e) {
         Logger.error(TAG, `stop failed,audioRenderer is undefined`);
       }
     }
   }
   ```

2. 根据切换模式，获取下一首歌曲的资源后，执行播放。

   ```TypeScript
   public async playNext() {
     if (this.isSwitching) {
       Logger.info(TAG, 'playNext skipped, already switching');
       return;
     }
     this.isSwitching = true;
     try {
       await this.stop();
       let nextIndex = this.musicIndex;
       switch (this.playMode) {
         case MusicPlayMode.SINGLE_CYCLE:
           break;
         case MusicPlayMode.ORDER:
           if (this.musicIndex === this.songList.length - 1) {
             nextIndex = 0;
           } else {
             nextIndex += 1;
           }
           break;
         case MusicPlayMode.RANDOM:
           nextIndex = this.setRandom();
           break;
         default:
           break;
       }
       this.updateMusicIndex(nextIndex);
       await this.loadSongAsset();
       Logger.info(TAG, `nextIndex is ${nextIndex}`);
       await this.play();
     } finally {
       this.isSwitching = false;
     }
   }
   ```

## 倍速设置

### 场景描述

选择不同档位调节播放速度。
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/FW_f7laJRKKVDkKTMF_nag/en-us_image_0000003600081498.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFF54C5D6B16F5968FA152BAAD83F665C018B3F52736B701132889277EAF31CF "Click to enlarge")

### 实现原理

通过选择不同档位获取目标速度值，输入到[Interface (AudioRenderer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer)的[setSpeed()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#setspeed11)接口中，实现设置播放速度的功能。

### 开发步骤

1. 通过选择不同档位获取速度值，传入[setSpeed()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#setspeed11)接口中。

   ```TypeScript
   @Builder
   speedBuilder() {
     Menu() {
       MenuItemGroup({ header: this.speedTitle() }) {
         ForEach(this.speedArr, (speed: number, index: number) => {
           MenuItem({
             content: `${speed}x`,
             symbolEndIcon: this.speed === speed ? new SymbolGlyphModifier($r('sys.symbol.checkmark')).fontSize('24vp') :
               undefined
           })
             .width('100%')
             .onClick(() => {
               this.speed = speed;
               MediaControlCenter.getInstance().setSpeed(this.speed);
             })
         })
       }
     }
     .menuItemDivider({
       strokeWidth: LengthMetrics.vp(0.5),
       mode: DividerMode.EMBEDDED_IN_MENU,
       color: 'rgba(0,0,0,0.2)'
     })
     .width(224)
   }
   ```

2. 根据支持的倍数范围，通过[setSpeed()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#setspeed11)接口设置播放的倍数值。

   ```TypeScript
   // Set the playback speed
   public setSpeed(speed: number) {
     if (this.audioRenderer) {
       try {
         this.audioRenderer.setSpeed(speed);
       } catch (err) {
         Logger.error(TAG, `setSpeed fail, err:${JSON.stringify(err)}`)
       }
     }
   }
   ```

## 音量设置

### 场景描述

滑动音量调节面板调节播放音量。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/YrqqyvTTSxapU-trCfd5-Q/en-us_image_0000003600141446.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B47FBB46B31C627AF37E32EFB127F28BF0D86E93AA81D39D7E57154CEB4049B)

### 实现原理

通过调节面板获取目标音量值，输入到[Interface (AudioRenderer)](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer)的[setVolume()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#setvolume9)接口中，实现设置播放音量的功能。

### 开发步骤

1. 通过调节面板获取音量值，传入[setVolume()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#setvolume9)接口中。

   ```TypeScript
   Slider({
     value: this.volume * 100,
     min: 0,
     max: 100,
     step: 20,
     style: SliderStyle.OutSet
   })
     .showSteps(true)
     .showTips(false)
     .layoutWeight(1)
     .onChange((value: number, mode: SliderChangeMode) => {
       this.volume = value / 100;
       // ...
     })
   ```

   ```TypeScript
   @StorageLink(AppStorageKeyConstants.KEY_CURRENT_VOLUME) @Watch('currentVolumeChange') volume: number = 0;
   // ...
   currentVolumeChange() {
     MediaControlCenter.getInstance().setVolume(this.volume)
   }
   ```

2. 通过[setVolume()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-audio-audiorenderer#setvolume9)接口设置播放音量。

   ```TypeScript
   public setVolume(volume: number) {
     if (!this.audioRenderer) {
       Logger.error(TAG, `audioRenderer is undefined`)
       return;
     }
     this.audioRenderer.setVolume(volume);
   }
   ```

## 接入播控中心

### 场景描述

通过播控中心，控制播放、暂停、切换上一首或者下一首音频。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/tksHYHNzRDykP-G1-4rmGA/en-us_image_0000003600199988.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8A692A89B9BE382FF164ABB18524ABD952278CF4A25BF5C57989089DAD71BE1) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/HXW19T3BRhqrOBZ55zl0dg/en-us_image_0000003600081500.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=921B79132B7EC7E5E1FC7CB398963AD79F8D66BC0A7266C6A4F904B2D2E1A6A2) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/cKP2MlVlRUG6qCcHvuISEA/en-us_image_0000003600141447.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B727459988B0860D3168AB2BFD7675E082D06739DB36DCDA8B5517433A324AA)

### 实现原理

通过[AVSession Kit（音视频播控服务）](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/avsession-kit)实现音频应用接入播控中心。

### 开发步骤

1. 通过[avSession.createAVSession()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-avsession-f#avsessioncreateavsession10)创建AVSession实例并激活媒体会话，[AVSessionType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-avsession-t#avsessiontype10)设置为audio。

   ```TypeScript
   public async initAVSession() {
     this.context = AppStorage.get(AppStorageKeyConstants.KEY_UI_ABILITY_CONTEXT);
     if (!this.context) {
       Logger.info(TAG, `session create failed, context is undefined`);
       return;
     }
     this.mediaControlCenter = MediaControlCenter.getInstance();
     try {
       this.aVSession = await avSession.createAVSession(this.context, 'PLAY_AUDIO', 'audio');
       await this.aVSession.activate();
     } catch (error) {
       Logger.error(`createAVSession Failed. ${error.code} message ${error.message}`);
     }
     await this.setAVMetadata();
     this.setLaunchAbility();
     this.setListenerForMesFromController();
     if (this.musicIndex !== undefined) {
       this.getAndUpdateFavoriteState(this.musicIndex.toString());
     }
   }
   ```

2. 通过[setAVMetadata()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-avsession-avsession#setavmetadata10)把会话的一些元数据信息设置给系统，从而在播控中心界面进行展示。如媒体ID（assetId）、标题（title）、播控中心显示的图片（mediaImage）、媒体时长（duration）等。

   ```TypeScript
   // Set metadata
   public async setAVMetadata() {
     this.musicIndex = AppStorage.get(AppStorageKeyConstants.KEY_SELECT_INDEX) ?
       AppStorage.get(AppStorageKeyConstants.KEY_SELECT_INDEX) : 0;
     if (!this.musicIndex || this.musicIndex < 0 || this.musicIndex >= this.songList.length) {
       this.musicIndex = 0;
     }
     try {
       if (this.context) {
         let mediaImage = await MediaTools.getPixelMapFromResource(this.context,
           this.songList[this.musicIndex].label as resourceManager.Resource);
         Logger.info(TAG, 'getPixelMapFromResource success' + JSON.stringify(mediaImage));
         let title = '';
         let artist = '';
         if (this.context) {
           if (this.songList[this.musicIndex].title !== undefined) {
             title = this.context.resourceManager.getStringSync(this.songList[this.musicIndex].title?.id);
           }
           if (this.songList[this.musicIndex].singer !== undefined) {
             artist = this.context.resourceManager.getStringSync(this.songList[this.musicIndex].singer?.id);
           }
         } else {
           title = firstSongTitle;
           artist = firstSongSinger;
         }
         let metadata: avSession.AVMetadata = {
           assetId: `${this.musicIndex}`,
           title: title,
           artist: artist,
           mediaImage: mediaImage,
           duration: this.getDuration(),
           avQueueName: 'AudioRendererQueue',
           avQueueId: 'AudioRendererQueueId',
           avQueueImage: mediaImage
         };
         let lrc = await MediaTools.getLrcFromRawFile(this.context, this.songList[this.musicIndex].lyric);
         if (lrc) {
           metadata.lyric = lrc;
         }
         if (this.aVSession) {
           this.aVSession.setAVMetadata(metadata).then(() => {
             Logger.info(TAG, 'SetAVMetadata successfully');
           }).catch((err: BusinessError) => {
             Logger.error(TAG, `SetAVMetadata BusinessError: code: ${err.code}, message: ${err.message}`);
           });
         }
         mediaImage?.release();
       }
     } catch (error) {
       Logger.error(TAG, `SetAVMetadata failed, code: ${(error as BusinessError).code}`);
     }
   }
   ```

3. 设置播控中心拉起的UIAbility。

   ```TypeScript
   // Set LaunchAbility.
   private setLaunchAbility() {
     if (!this.context) {
       return;
     }
     let wantAgentInfo: wantAgent.WantAgentInfo = {
       wants: [
         {
           bundleName: this.context.abilityInfo.bundleName,
           abilityName: this.context.abilityInfo.name
         }
       ],
       operationType: wantAgent.OperationType.START_ABILITIES,
       requestCode: 0,
       wantAgentFlags: [wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG]
     };
     wantAgent.getWantAgent(wantAgentInfo).then((agent) => {
       if (this.aVSession) {
         this.aVSession.setLaunchAbility(agent);
       }
     })
       .catch((err: BusinessError) => {
         Logger.error(TAG, `getWantAgent failed: code: ${err.code}, message: ${err.message}`);
       });
   }
   ```

4. 注册播控命令事件监听，便于响应用户通过播控中心下发的播控命令，比如播放[on('play')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-avsession-avsession#onplay10)、暂停[on('pause')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-avsession-avsession#onpause10)、上一曲[on('playPrevious')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-avsession-avsession#onplayprevious10)、下一曲[on('playNext')](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-avsession-avsession#onplaynext10)等。

   ```TypeScript
   // Set listening events
   setListenerForMesFromController() {
     if (!this.aVSession) {
       return;
     }
     try {
       this.aVSession.on('play', this.onPlay);
       this.aVSession.on('pause', this.onPause);
       this.aVSession.on('playNext', this.onPlayNext);
       this.aVSession.on('playPrevious', this.onPlayPrevious);
       this.aVSession.on('seek', this.onSeek);
       this.aVSession.on('setLoopMode', this.onSetLoopMode);
       this.aVSession.on('toggleFavorite', this.onToggleFavorite);
     } catch (error) {
       Logger.error(`setListenerForMesFromController Failed. ${error.code} message ${error.message}`);
     }
   }
   ```

5. 应用状态上报播控中心，当音频状态发生改变时，需要通过[setAVPlaybackState()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-avsession-avsession#setavplaybackstate10)向播控中心上报音频状态，来达到播控中心与应用的状态同步，包括播放状态（state）、播放位置（position）、当前媒体播放时长（duration）等。

   ```TypeScript
   // Set favorite state.
   private setFavoriteState(isFavorite: boolean) {
     if (this.aVSession) {
       this.aVSession.setAVPlaybackState({ isFavorite }, (err: BusinessError) => {
         if (err) {
           Logger.error(TAG, `setFavoriteState BusinessError: code: ${err.code}, message: ${err.message}`);
         } else {
           Logger.info(TAG, 'setFavoriteState successfully');
         }
       });
     }
   }

   // Set progress state.
   public setProgressState(ms: number) {
     if (this.aVSession) {
       this.aVSession.setAVPlaybackState({
         position: {
           elapsedTime: ms,
           updateTime: new Date().getTime()
         }
       }, (err: BusinessError) => {
         if (err) {
           Logger.error(TAG, `setProgressState BusinessError: code: ${err.code}, message: ${err.message}`);
         } else {
           Logger.info(TAG, 'setProgressState successfully');
         }
       });
     }
   }

   // Set play state.
   public setPlayState(isPlay: boolean) {
     if (!this.aVSession) {
       Logger.error(TAG, 'AVSession is undefined');
       return;
     }
     this.aVSession.setAVPlaybackState({
       state: isPlay ? avSession.PlaybackState.PLAYBACK_STATE_PLAY : avSession.PlaybackState.PLAYBACK_STATE_PAUSE,
     }, (err: BusinessError) => {
       if (err) {
         Logger.error(TAG, `setPlayState BusinessError: code: ${err.code}, message: ${err.message}`);
       } else {
         Logger.info(TAG, 'setPlayState successfully');
       }
     });
   }
   ```

## 后台播放

### 场景描述

音频切换到后台播放。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/HjKWDM3STYOxkPt_313_mQ/en-us_image_0000003600199989.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCC8C2E7C580E3A6AF98F28EDBE591C9DF0EE84EB848BA285633CCADD0928692)

### 实现原理

首先需实现播控中心的接入，在此基础上申请后台运行权限并设置后台模式，同时为音频应用创建长时后台任务，从而实现音频在后台持续播放的功能。

### 开发步骤

1. 在module.json5配置文件中配置[ohos.permission.KEEP_BACKGROUND_RUNNING](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all#ohospermissionkeep_background_running)权限和后台模式audioPlayback。

   ```JSON5
   {
     "module": {
       // ...
       "requestPermissions": [
         {
           "name": "ohos.permission.KEEP_BACKGROUND_RUNNING",
           "reason": "$string:reason_background",
           "usedScene": {
             "abilities": [
               "AudioRendererPlayPcmAbility"
             ],
             "when": "always"
           }
         },
       ],
       // ...
     }
   }
   ```

2. 创建后台任务管理类，通过startContinuousTask申请后台长时任务（长时任务类型[BackgroundMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-resourceschedule-backgroundtaskmanager#backgroundmode)设置为AUDIO_PLAYBACK，以实现音频后台播放），并通过stopContinuousTask取消长时任务。

   ```TypeScript
   export class BackgroundUtil {
     // Start background task.
     // @param context
     public static startContinuousTask(context?: common.UIAbilityContext): void {
       if (!context) {
         Logger.error(TAG, 'startContinuousTask failed', `context undefined`);
         return;
       }
       let wantAgentInfo: wantAgent.WantAgentInfo = {
         wants: [
           {
             bundleName: context.abilityInfo.bundleName,
             abilityName: context.abilityInfo.name
           }
         ],
         operationType: wantAgent.OperationType.START_ABILITY,
         requestCode: 0,
         wantAgentFlags: [wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG]
       };

       wantAgent.getWantAgent(wantAgentInfo).then((wantAgentObj: Object) => {
         try {
           backgroundTaskManager.startBackgroundRunning(context,
             backgroundTaskManager.BackgroundMode.AUDIO_PLAYBACK, wantAgentObj).then(() => {
             Logger.info(TAG, 'startBackgroundRunning succeeded');
           }).catch((error: BusinessError) => {
             Logger.error(TAG, `startBackgroundRunning failed Cause: code ${error.code}`);
           });
         } catch (error) {
           Logger.error(TAG, `startBackgroundRunning failed.message ${(error as BusinessError).message}`);
         }
       })
         .catch((error: BusinessError) => {
           Logger.error('this audioRenderer: ', `getWantAgent failed Cause: code ${error.code}`);
         });
     }

     // Stop background task.
     // @param context
     public static stopContinuousTask(context: common.UIAbilityContext): void {
       try {
         backgroundTaskManager.stopBackgroundRunning(context).then(() => {
           Logger.info('this audioRenderer: ', 'stopBackgroundRunning succeeded');
         }).catch((error: BusinessError) => {
           Logger.error('this audioRenderer: ', `stopBackgroundRunning failed Cause: code ${error.code}`);
         });
       } catch (error) {
         Logger.error(TAG, `stopBackgroundRunning failed. message ${error}`);
       }
     }
   }
   ```

3. 在播放和暂停时，分别申请和销毁后台长时任务。

   ```TypeScript
   public async play(index: number = this.musicIndex) {
     Logger.info(TAG, `index is ${index},musicIndex is ${this.musicIndex}`)
     if (!this.mediaControlCenterHandle) {
       Logger.error(TAG, 'mediaControlCenterHandle is undefined');
       return;
     }
     if (index !== this.musicIndex) {
       this.updateMusicIndex(index);
       await this.stop();
       await this.loadSongAsset();
     }
     this.updateIsPlay(true);
     await this.mediaControlCenterHandle.play();
     BackgroundUtil.startContinuousTask(this.context);
   }

   public pause() {
     if (!this.mediaControlCenterHandle) {
       Logger.error(TAG, 'mediaControlCenterHandle is undefined');
       return;
     }
     this.mediaControlCenterHandle.pause();
     this.updateIsPlay(false);
     if (this.context) {
       BackgroundUtil.stopContinuousTask(this.context);
     }
   }
   ```

## 接入播控中心冷启动和历史歌单

### 场景描述

用户在应用内播放后，上滑结束应用进程，再进入播控中心，点击播放键拉起应用播放，或者点击历史歌单拉起应用播放，播控中心正确显示当前播放信息及播放状态。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/_TTT_itOS9ulsyM2tmdv4Q/en-us_image_0000003600081501.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8B68F753D54825CA118323E82F55923E21E82E291A0AE127329C28C2770EB96 "Click to enlarge") ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/FdLqkWWcQl27aywFDu3M1A/en-us_image_0000003600141448.gif?HW-CC-KV=V1&HW-CC-Date=20261225T101437Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B40A0672050F4A84BE33EE4B397A03E6BD30D609AD037508D70067D15B8A439 "Click to enlarge")

### 实现原理

注册并适配[端侧意图调用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-habit-rec-access-programme#端侧意图调用)，实现一键冷启动播放和历史歌单。

### 开发步骤

1. 注册播放意图。应用按照播放业务，选择PlayMusicList意图，编辑对应的意图配置PROJECT_HOME/entry/src/main/resources/base/profile/insight_intent.json文件，实现播放意图注册，具体步骤参考：[意图注册](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-habit-rec-access-programme#意图注册)。

2. 注册成功后，在配置文件中设置歌曲播放方法，即可实现一键冷启动播放。触发播控冷启动播放时，系统会在意图参数intentParam的歌单id为空，即解析出的entityId为空字符串时，由应用决定播放内容。触发歌单播放时，系统会将歌单的唯一标识id传回应用，应用可以在意图调用接口中，通过解析意图参数intentParam中的entityId，获取到歌单的id，实现对应歌单的播放。

   ```TypeScript
   export default class InsightIntentExecutorImpl extends InsightIntentExecutor {
     onExecuteInUIAbilityBackgroundMode(intentName: string, intentParam: Record<string, Object>):
       Promise<insightIntent.ExecuteResult> {
       switch (intentName) {
         case 'PlayMusicList':
           let entityId: string = (intentParam.items as EntityIdObj[])?.[0]?.entityId;
           return this.playFunc(entityId);
         case 'PlayAudio':
           let data = intentParam as Record<string, string>;
           if (data && data.entityId && typeof data.entityId === 'string' && data.entityId.length > 0) {
             return this.playFunc(data.entityId);
           }
         default:
           break;
       }
       return Promise.resolve({
         code: -1,
         result: {
           message: 'unknown intent'
         }
       } as insightIntent.ExecuteResult)
     }

     // ...
   }
   ```

3. 设置歌单信息，通过[setAVMetadata()](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-avsession-avsession#setavmetadata10)接口设置当前播放的歌单信息，系统媒体信息根据应用上报实时刷新，若应用接入歌单功能，则确保在[AVMetadata](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/arkts-apis-avsession-i#avmetadata10)中一直携带歌单数据。

   ```TypeScript
   // Set metadata
   public async setAVMetadata() {
     this.musicIndex = AppStorage.get(AppStorageKeyConstants.KEY_SELECT_INDEX) ?
       AppStorage.get(AppStorageKeyConstants.KEY_SELECT_INDEX) : 0;
     if (!this.musicIndex || this.musicIndex < 0 || this.musicIndex >= this.songList.length) {
       this.musicIndex = 0;
     }
     try {
       if (this.context) {
         let mediaImage = await MediaTools.getPixelMapFromResource(this.context,
           this.songList[this.musicIndex].label as resourceManager.Resource);
         Logger.info(TAG, 'getPixelMapFromResource success' + JSON.stringify(mediaImage));
         let title = '';
         let artist = '';
         if (this.context) {
           if (this.songList[this.musicIndex].title !== undefined) {
             title = this.context.resourceManager.getStringSync(this.songList[this.musicIndex].title?.id);
           }
           if (this.songList[this.musicIndex].singer !== undefined) {
             artist = this.context.resourceManager.getStringSync(this.songList[this.musicIndex].singer?.id);
           }
         } else {
           title = firstSongTitle;
           artist = firstSongSinger;
         }
         let metadata: avSession.AVMetadata = {
           assetId: `${this.musicIndex}`,
           title: title,
           artist: artist,
           mediaImage: mediaImage,
           duration: this.getDuration(),
           avQueueName: 'AudioRendererQueue',
           avQueueId: 'AudioRendererQueueId',
           avQueueImage: mediaImage
         };
         let lrc = await MediaTools.getLrcFromRawFile(this.context, this.songList[this.musicIndex].lyric);
         if (lrc) {
           metadata.lyric = lrc;
         }
         if (this.aVSession) {
           this.aVSession.setAVMetadata(metadata).then(() => {
             Logger.info(TAG, 'SetAVMetadata successfully');
           }).catch((err: BusinessError) => {
             Logger.error(TAG, `SetAVMetadata BusinessError: code: ${err.code}, message: ${err.message}`);
           });
         }
         mediaImage?.release();
       }
     } catch (error) {
       Logger.error(TAG, `SetAVMetadata failed, code: ${(error as BusinessError).code}`);
     }
   }
   ```

## 示例代码

* [基于AudioRenderer播放PCM音频](https://gitcode.com/HarmonyOS_Samples/audio-renderer-play-pcm)

