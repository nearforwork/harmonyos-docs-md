# 导航定位场景低功耗规则

## 规则

* 导航类应用需设置正确的应用类型，并使用系统自带的导航场景音效算法，避免冗余处理。

* 在导航类应用无语音播报等语音输出时，禁止持续向系统写入音频空数据。

## 开发步骤

为了避免导航类应用无法使用系统低功耗方案，确保正确设置usage类型。配置音频渲染参数并创建AudioRenderer实例时，设置usage类型为audio.StreamUsage.STREAM_USAGE_NAVIGATION。

```TypeScript
import { audio } from '@kit.AudioKit';
import { hilog } from '@kit.PerformanceAnalysisKit';

let audioStreamInfo: audio.AudioStreamInfo = {
  samplingRate: audio.AudioSamplingRate.SAMPLE_RATE_44100,
  channels: audio.AudioChannel.CHANNEL_1,
  sampleFormat: audio.AudioSampleFormat.SAMPLE_FORMAT_S16LE,
  encodingType: audio.AudioEncodingType.ENCODING_TYPE_RAW
};
let audioRendererInfo: audio.AudioRendererInfo = {
  usage: audio.StreamUsage.STREAM_USAGE_NAVIGATION,
  rendererFlags: 0
};
let audioRendererOptions: audio.AudioRendererOptions = {
  streamInfo: audioStreamInfo,
  rendererInfo: audioRendererInfo
};
audio.createAudioRenderer(audioRendererOptions, (err, data) => {
  if (err) {
    hilog.error(0x0000, 'Sample', `Invoke createAudioRenderer failed, code is ${err.code}, message is ${err.message}`);
    return;
  } else {
    hilog.info(0x0000, 'Sample', 'Invoke createAudioRenderer succeeded.');
    let audioRenderer = data;
  }
});
```

## 调测验证

* 通过以下命令查看日志确认：

  ```screen
  hdc shell
  hilog | grep usage
  ```

* 执行效果如下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/kydzp_iERyaIu4UC39JXxg/zh-cn_image_0000002829342231.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=03BA0AB4E5E03A3F502F70536DE6354148FF2C887D8A5663A9321EB6016C2361)

## 结果对比

* 优化前：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/hGMi3b4zSSu2h3tKvq_amg/zh-cn_image_0000002829302175.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=1949419980009F2590A2700113CD76481EC14C37D7B5014CB3D6B811697A75E7)
* 优化后，图中字段证明系统低功耗方案使能成功（根据实验室测试功耗，功耗负载降低约43.89%。）：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/sNNtrgT2TICqCJcY4-VL1Q/zh-cn_image_0000002800942302.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=07DF4BD0542F0955A4E42AF5BC44FCEB532C338E452C3144DFAA66CABCED7B36)

