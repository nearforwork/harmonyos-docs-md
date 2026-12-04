# 静态场景低功耗规则

## 规则

在界面完全静止且无音频输出、资源下载的场景下，三方应用应停止频繁请求显示和sensor等无关资源，不随vsync信号每帧周期性运行，不持续请求sensor等资源。三方应用进程的CPU负载率应低于10%（单核负载）。

## 开发步骤

静置场景下，三方应用进程不会随着vsync信号每帧周期性运行。以下"案例分析"对此进行详细说明。

在静置场景下，未使用的资源应及时释放。以sensor为例：

1. 按需使用sensor资源，并按需注册SensorId。 注册监听，通过on()接口实现对传感器的持续监听。设置传感器上报周期interval为200000000纳秒（最小采样周期为5000000纳秒，最大采样周期为200000000纳秒）。

   ```typescript
   import { sensor } from '@kit.SensorServiceKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';

   sensor.on(sensor.SensorId.ACCELEROMETER, (data: sensor.AccelerometerResponse) => {
     hilog.info(0x0000, 'Sample', 'Succeeded in obtaining data. x: ' + data.x + ' y: ' + data.y + ' z: ' + data.z);
   }, { interval: 200000000 });
   ```


2. 在sensor频次需求较低的场景中，根据需要调整sensor.on()的interval属性，以改变上报频次。

   ```typescript
   sensor.on(sensor.SensorId.ACCELEROMETER, (data: sensor.AccelerometerResponse) => {
     hilog.info(0x0000, 'Sample', 'Succeeded in obtaining data. x: ' + data.x + ' y: ' + data.y + ' z: ' + data.z);
   }, { interval: 200000000 });
   ```

3. 不使用sensor资源时，使用以下接口进行解注册。

   ```typescript
   sensor.off(sensor.SensorId.ACCELEROMETER);
   ```

## 案例分析

* 开机后，桌面静置。连接Wi-Fi后，lottie动效异常，导致UI和RS空跑。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/6X5IkIPNTP2CEBMPoZd9-w/zh-cn_image_0000002194011528.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=19968AB32A08D3957696757A298EA49023D5AC336B68CE5178B3A4D5EBAEBDA3 "点击放大")

* 应用静置界面时，应用以120 fps响应vsync事件但无实际显示，导致应用进程和RS负载较高。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/Jidvvpi2RYCwjO2WQoLs9Q/zh-cn_image_0000002229451821.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=62430F2F130BDFEFD6EED04FA5D6540E83CCD868226A5F3AC7244D2C12BF12A7 "点击放大")

## 调测验证

* 查看日志：在控制台输入top指令，可直接获取进程负载。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/6RI8LR6TS6m0WqjLVIEWog/zh-cn_image_0000002193851952.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=3189873628EBE18D0B5BDBA29DB4624DA6028C73A335597E167F6AF419655533 "点击放大")

* 抓取trace：通过trace中的进程耗时和绝对耗时，计算进程负载。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/2BWmIxNdR4SFmnf8naFA2A/zh-cn_image_0000002229337329.png?HW-CC-KV=V1&HW-CC-Date=20261130T080536Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDE6F97DFA2AFCD0FB89F5F7C9349946AED1EC03D3B0C19CB23F5E1564A77C4D "点击放大")

