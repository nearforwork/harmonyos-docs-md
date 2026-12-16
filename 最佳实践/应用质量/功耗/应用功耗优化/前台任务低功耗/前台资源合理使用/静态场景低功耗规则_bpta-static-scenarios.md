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

* 开机后，桌面静置。连接Wi-Fi后，lottie动效异常，导致UI和RS空跑。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/x57CrdqGRFefUeIyhBsRGw/zh-cn_image_0000002835547475.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1305FB4ACE343AFB45264D747A8A5E0F221EEC5CEB3E6CC9B03F9445394C6CA "单击放大")

* 应用静置界面时，应用以120 fps响应vsync事件但无实际显示，导致应用进程和RS负载较高。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/OHM4zzyZT9G-7ZizfO1RIQ/zh-cn_image_0000002806947836.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=625D2CDB7C352CCFDA1C2D67359EFE5B5DE131AA3ECC28B86DF9CCF705A6D7B1 "单击放大")

## 调测验证

* 查看日志：在控制台输入top指令，可直接获取进程负载。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/uCEmyKzdTIGvRb4iUrO94g/zh-cn_image_0000002806947838.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=B196FC282C3BE276EB0211DCE77AD2CAA108E7DD7A80885DE53309791D90C55D "单击放大")

* 抓取trace：通过trace中的进程耗时和绝对耗时，计算进程负载。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/aM5Vz5ZpTl-T3F2PKzBjuw/zh-cn_image_0000002835387505.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A9D297F95D31BE8C305A85F3F7C6AAB634FDD529B91AE268DBFE96E59508060 "单击放大")

