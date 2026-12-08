# 静态场景低功耗规则

## 规则

在界面完全静止且无音频输出、资源下载的场景下，三方应用应停止频繁请求显示和sensor等无关资源，不随vsync信号每帧周期性运行，不持续请求sensor等资源。三方应用进程的CPU负载率应低于10%（单核负载）。

## 开发步骤

静置场景下，三方应用进程不会随着vsync信号每帧周期性运行。以下"案例分析"对此进行详细说明。

在静置场景下，未使用的资源应及时释放。以sensor为例：

1. 按需使用sensor资源，并按需注册SensorId。

   注册监听，通过on()接口实现对传感器的持续监听。设置传感器上报周期interval为200000000纳秒（最小采样周期为5000000纳秒，最大采样周期为200000000纳秒）。

   ```TypeScript
   import { sensor } from '@kit.SensorServiceKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';

   sensor.on(sensor.SensorId.ACCELEROMETER, (data: sensor.AccelerometerResponse) => {
    hilog.info(0x0000, 'Sample', 'Succeeded in obtaining data. x: ' + data.x + ' y: ' + data.y + ' z: ' + data.z);
   }, { interval: 200000000 });
   ```

2. 在sensor频次需求较低的场景中，根据需要调整sensor.on()的interval属性，以改变上报频次。

   ```TypeScript
   sensor.on(sensor.SensorId.ACCELEROMETER, (data: sensor.AccelerometerResponse) => {
    hilog.info(0x0000, 'Sample', 'Succeeded in obtaining data. x: ' + data.x + ' y: ' + data.y + ' z: ' + data.z);
   }, { interval: 200000000 });
   ```

3. 不使用sensor资源时，使用以下接口进行解注册。

   ```TypeScript
   sensor.off(sensor.SensorId.ACCELEROMETER);
   ```

## 案例分析

* 开机后，桌面静置。连接Wi-Fi后，lottie动效异常，导致UI和RS空跑。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/9dPwIl6HTgG11EmWf5lWRg/zh-cn_image_0000002800782374.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=41097F0C7B93A693A3FEE5389B64A537657386F43424730147C6FBA0B092DAB0)
* 应用静置界面时，应用以120 fps响应vsync事件但无实际显示，导致应用进程和RS负载较高。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/N7gk0bBjS4ShFLoTMJppng/zh-cn_image_0000002829342233.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4C4F42D1CFCE22B40E94660D34B62C4417C09301E7DEE4582DD1A3F530CFD30)

## 调测验证

* 查看日志：在控制台输入top指令，可直接获取进程负载。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/VBss2wE_SiKTXrLok98ojw/zh-cn_image_0000002829302177.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=17FCAA27855A60781294A8AD2439989FFB0E41DC1C60E157CBE08FA1D4E4FFFB)
* 抓取trace：通过trace中的进程耗时和绝对耗时，计算进程负载。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/6bHJo77bQD6gzHm_cuoY3Q/zh-cn_image_0000002800942304.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=B79243AD3C65A209396845ABA108064EC3E3A71EA090312A9772CD7646AAC0C8)

