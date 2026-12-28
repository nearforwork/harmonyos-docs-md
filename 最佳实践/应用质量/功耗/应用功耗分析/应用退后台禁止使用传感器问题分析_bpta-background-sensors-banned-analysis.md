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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/yWSqpUJSRF-_qHsP6HTHog/en-us_image_0000003600201670.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=69C37F5C912B7D083DAABD8FD085C046DF0587A1B6C3CCF07D89DD4E3951FF14)
   * 方法二：本地使用命令行控制台实时过滤日志：hdc shell hilog | grep -i "(bundleName).*open the sensor|(bundleName).*close the sensor"

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/Js6JMsHhT0CrD4Axt5ZKxg/en-us_image_0000003600082182.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=E289E9C1BB6E7F20D8A6A58BBD207BE3630FDC4E5395DFAA91617295065F4805)
3. 判断应用在后台是否存在长时任务

   * 过滤关键词：suspend_manager.*(bundleName)

     * 应用后台不存在长时任务

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/Tx53jQm8Sg67nGjApbDG3g/en-us_image_0000003600142129.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B018F6D0C2560F82C3F6FA3FE1C3B109720DB58DD93467437F1E0CB29AE4219)
     * 应用后台存在长时任务

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/R4dWdwcJT6KcObhRqBNsjg/en-us_image_0000003600201671.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC367220EC31733B2E78515BA2C000920B7D9062907D170DE41FA88366907B5C)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/oazpBJ19RIuR5mdwMHbtDA/en-us_image_0000003600082183.png?HW-CC-KV=V1&HW-CC-Date=20261225T101435Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AF6BDE5529A9572D2850AF349751104E3B4FABC37165BCE54CAD106D655DBB9)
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

