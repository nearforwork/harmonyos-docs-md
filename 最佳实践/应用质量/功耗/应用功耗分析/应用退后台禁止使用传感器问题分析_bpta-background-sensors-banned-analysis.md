# 应用退后台禁止使用传感器问题分析

## 应用退后台禁止使用传感器介绍

手机中的传感器（如加速度计、陀螺仪、磁力计、环境光传感器等）是重要的硬件资源，用于提供各种功能，如运动检测、方向感知、屏幕亮度调整等。这些传感器在运行时会消耗电池电量，并占用处理器资源。因此，合理管理和优化传感器资源的使用对于提升手机性能和延长电池寿命至关重要。

当应用在前台运行时，用户可以直接与之交互，此时应用需要实时获取传感器数据以提供准确的服务。然而，当应用切换到后台时，用户不再直接与之交互，此时继续持有传感器资源可能会导致不必要的资源浪费。因此，在后台非保活场景下，应避免应用持有不必要的传感器资源。

## 问题定位流程

### 应用开发调试阶段自检

1. 环境准备：本地配置好日志抓取和日志解析工具

   * hilogtool：[https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hilog-tool](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hilog-tool)
   * hilog：[https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hilog](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hilog)
2. 判断应用内所有界面退后台后，是否存在传感器没有关闭的行为

   * 方法一：通过DevEco软件日志栏中实时过滤(搜索栏支持正则匹配搜索)：(bundleName).*open the sensor|(bundleName).*close the sensor

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/BI4f-nwSSKCFhF8flmegHQ/zh-cn_image_0000002829302131.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=E729FC96F4E228FDF2D957F0B6F3475137CB2CA42EE274547B0874DE90EE1FD9)
   * 方法二：本地使用命令行控制台实时过滤日志：hdc shell hilog | grep -i "(bundleName).*open the sensor|(bundleName).*close the sensor"

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/Ps6fvGQZSKC-3qpFbZf0vw/zh-cn_image_0000002800942258.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=F76FCC3CE26E1B2024459E1CFC2FAF6497D5392A5545437B405F6899F0A5FBFA)
3. 判断应用在后台是否存在长时任务

   * 过滤关键词：suspend_manager.*(bundleName)

     * 应用后台不存在长时任务

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/KPUWn_XHQ9SowHDdWUPBdA/zh-cn_image_0000002800782330.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=84B2FEFB91ED5BE1BA445E334336C3A05EE1FFFE819165E24D695B809C053894)
     * 应用后台存在长时任务

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/giKLNLz4To2LFE-OMvIzcw/zh-cn_image_0000002829342189.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=C258208107D038D1A5DB8F6A99F061E576B1ABF882027B65742E280E75B443F2)
4. 如果存在应用退后台后还存在没有关闭的传感器，并且没有长时任务保活，需要进行优化，合理使用资源。

   * 优化建议：在应用退后台后主动调用sensor.off关闭传感器

   ```TypeScript
   import { UIAbility } from '@kit.AbilityKit';
   import { sensor } from '@kit.SensorServiceKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   export default class EntryAbility extends UIAbility {
       // ...
       onForeground(): void {
         try {
           //In the foreground, listen to the required type of sensor based on the service requirements
           sensor.on(sensor.SensorId.ACCELEROMETER, (data: sensor.AccelerometerResponse) => {
             console.info("Succeeded in obtaining data.x:" + data.x + "y:" + data.y + "z:" + data.z);
           }, {
             interval: 100000000
           });
       } catch (error) {
           let err = error as BusinessError;
           hilog.warn(0x000, 'testTag', `sensor on failed, code=${err.code}, message=${err.message}`);
       }
   }
     onBackground(): void {
       try {
         //The backstage cancels the listening
         sensor.off(sensor.SensorId.ACCELEROMETER);
       } catch (error) {
         let err = error as BusinessError;
         hilog.warn(0x000, 'testTag', `sensor off failed, code=${err.code}, message=${err.message}`);
       }
     }
   }
   ```

### 应用上架问题分析

1. 先通过hilog日志判断退后台的时间点。

   * 过滤日志关键词：suspend_msg.*(bundleName).*state
     * state 2 表示应用处于前台
     * state 4 表示应用处于后台
2. 通过所有日志查看哪些传感器在退后台后没有关闭。

   * 过滤日志关键词：(bundleName).*open the sensor|(bundleName).*close the sensor

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/Sb1FEEfvQPeVMOzN-B3RGw/zh-cn_image_0000002829302133.png?HW-CC-KV=V1&HW-CC-Date=20261207T043208Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F9C0579B6CC255175EA6204970917D312C925F21F89092878D923BF087E3DEF)
3. 如果存在应用退后台后还存在没有关闭的传感器，并且没有长时任务保活，需要进行优化，合理使用资源。

   * 优化建议：在应用退后台后主动调用sensor.off关闭传感器

   ```TypeScript
   import { UIAbility } from '@kit.AbilityKit';
   import { sensor } from '@kit.SensorServiceKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   export default class EntryAbility extends UIAbility {
       // ...
       onForeground(): void {
         try {
           //In the foreground, listen to the required type of sensor based on the service requirements
           sensor.on(sensor.SensorId.ACCELEROMETER, (data: sensor.AccelerometerResponse) => {
             console.info("Succeeded in obtaining data.x:" + data.x + "y:" + data.y + "z:" + data.z);
           }, {
             interval: 100000000
           });
       } catch (error) {
           let err = error as BusinessError;
           hilog.warn(0x000, 'testTag', `sensor on failed, code=${err.code}, message=${err.message}`);
       }
   }
     onBackground(): void {
       try {
         //The backstage cancels the listening
         sensor.off(sensor.SensorId.ACCELEROMETER);
       } catch (error) {
         let err = error as BusinessError;
         hilog.warn(0x000, 'testTag', `sensor off failed, code=${err.code}, message=${err.message}`);
       }
     }
   }
   ```

