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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/IdklPETnT1OdxjI9Mi0Wjw/zh-cn_image_0000002807782564.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C3D2CD1D7A71DF47DC88CE1D621549719955E25FE38933731795B1C3AA79CA4)
   * 方法二：本地使用命令行控制台实时过滤日志：hdc shell hilog | grep -i "(bundleName).*open the sensor|(bundleName).*close the sensor"

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/WOpID1j4Q-W7AjKXWNK0kQ/zh-cn_image_0000002835662565.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9B65FC63910FB729CB35579A21F0DBF9A664DDAE6BD38064B27B97A270DF1E0)
3. 判断应用在后台是否存在长时任务

   * 过滤关键词：suspend_manager.*(bundleName)

     * 应用后台不存在长时任务

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/V9jQKUqVQb2s_5RMSOMVYg/zh-cn_image_0000002835942567.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=97D8B55F57C800810E756C54C2F2FCF0797EDCC4B5D4B0E0A1CDAD5E72CAA78F)
     * 应用后台存在长时任务

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/dhe3irfsTL69A4yCmKrhCw/zh-cn_image_0000002807502574.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=7189DF7532ABAA4D09C61D148CC09BBCF3457593B5933F643D794D6B7C6D2AE9)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/B9xGp5nbT06clhSYjHU5Qg/zh-cn_image_0000002807782566.png?HW-CC-KV=V1&HW-CC-Date=20261215T110836Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A058B3CD8E8E24A97B6B07EE626D60E5B17F3A13BF68A10AD75879814B63224)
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

