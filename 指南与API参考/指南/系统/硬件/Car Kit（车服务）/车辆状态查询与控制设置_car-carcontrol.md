# 车辆状态查询与控制设置

## 场景介绍

从API版本26.0.1开始，新增车辆状态查询与控制设置公共接口，支持在车载环境中控制与获取氛围灯状态，以及获取方向盘角度、车辆底盘状态和燃油系统状态。

应用可以通过CoreManager控制氛围灯的分区颜色与亮度，并订阅其变化；也可以查询方向盘角度、油门或制动踏板位置和剩余油量，并订阅其变化。常见使用场景如下：

* 控制氛围灯：应用进入氛围灯自定义模式后，设置指定分区的颜色与亮度，实现个性化氛围灯效果。
* 订阅氛围灯变化：当分区颜色或亮度被其他途径改变时，应用通过订阅变化事件及时感知并更新UI。
* 查询车辆状态：应用获取方向盘角度、油门或制动踏板位置、剩余油量等车辆状态信息，用于展示或业务处理。
* 订阅车辆状态变化：应用订阅车辆状态变化事件，在状态变化时执行相应业务逻辑。

> 说明
>
> 不同车辆控制功能取决于车型的硬件能力。当前车型不支持的分区或硬件状态信号（方向盘角度、油门或制动踏板位置、剩余油量），调用对应的getXxx()或receiveXxx()方法时会抛出错误码1022620000。氛围灯仅开放自定义模式，分区颜色或亮度设置仅在自定义模式下生效。

## 约束与限制

### 权限限制

在申请权限前，请保证符合[权限使用的基本原则](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-permission-mgmt-overview#权限使用的基本原则)。然后参考[配置文件权限声明指导文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions)声明对应权限。

以下权限受限开放。权限申请方式请参见[申请使用受限权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions-in-acl)。

|权限名|说明|
|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:----------------------|
|[ohos.permission.vehicle.CONTROL_INTERIOR_LIGHT](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions#ohospermissionvehiclecontrol_interior_light)|允许程序调用设置氛围灯相关接口。|
|[ohos.permission.vehicle.INTERIOR_LIGHT_INFO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions#ohospermissionvehicleinterior_light_info)|允许程序调用订阅或获取氛围灯相关接口。|
|[ohos.permission.vehicle.STEERINGWHEEL_INFO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions#ohospermissionvehiclesteeringwheel_info)|允许程序调用订阅或获取方向盘旋转角度相关接口。|
|[ohos.permission.vehicle.ACCELERATOR_PEDAL_INFO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions#ohospermissionvehicleaccelerator_pedal_info)|允许程序调用订阅或获取加速踏板相关接口。|
|[ohos.permission.vehicle.BRAKE_PEDAL_INFO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions#ohospermissionvehiclebrake_pedal_info)|允许程序调用订阅或获取加速踏板相关接口。|
|[ohos.permission.vehicle.DRIVE_INFORMATION_INFO](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions#ohospermissionvehicledrive_information_info)|允许程序调用订阅或获取剩余油量相关接口。|

## 接口说明

车辆控制使用接口如下：

**获取车辆控制核心管理器：**

|接口名|描述|
|:----------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|
|[getCoreManager](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#carcontrolgetcoremanager)(): CoreManager|获取车辆控制核心管理器实例。|

**CoreManager接口（氛围灯控制）：**

|接口名|描述|
|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------------------|
|[sendAtmosphereLampMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#sendatmospherelampmode)(mode: number): Promise<void>|设置氛围灯模式。使用Promise异步回调。|
|[receiveAtmosphereLampMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#receiveatmospherelampmode)(): Promise<number>|获取氛围灯当前模式。使用Promise异步回调。|
|[sendPartitionColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#sendpartitioncolor)(partition: [Partition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#partition), color: [RgbColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#rgbcolor)): Promise<void>|设置指定分区的颜色。使用Promise异步回调。|
|[receivePartitionColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#receivepartitioncolor)(partition: [Partition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#partition)): Promise<[RgbColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#rgbcolor)>|获取指定分区的当前颜色。使用Promise异步回调。|
|[subscribePartitionColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#subscribepartitioncolor)(partition: [Partition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#partition), callback: [ColorCallback](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#colorcallback)): void|订阅指定分区的颜色变化事件。|
|[unsubscribePartitionColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#unsubscribepartitioncolor)(partition: [Partition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#partition)): void|取消订阅指定分区的颜色变化事件。|
|[sendPartitionBrightness](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#sendpartitionbrightness)(partition: [Partition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#partition), brightness: number): Promise<void>|设置指定分区的亮度。使用Promise异步回调。|
|[receivePartitionBrightness](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#receivepartitionbrightness)(partition: [Partition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#partition)): Promise<number>|获取指定分区的当前亮度。使用Promise异步回调。|
|[subscribePartitionBrightness](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#subscribepartitionbrightness)(partition: [Partition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#partition), callback: [IntegerCallback](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#integercallback)): void|订阅指定分区的亮度变化事件。|
|[unsubscribePartitionBrightness](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#unsubscribepartitionbrightness)(partition: [Partition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#partition)): void|取消订阅指定分区的亮度变化事件。|

**CoreManager接口（车辆状态查询）：**

|接口名|描述|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------|
|[getSteeringWheelAngle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#getsteeringwheelangle)(): Promise<number>|获取方向盘旋转角度。使用Promise异步回调。|
|[subscribeSteeringWheelAngle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#subscribesteeringwheelangle)(callback: [FloatCallback](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#floatcallback)): void|订阅方向盘旋转角度的变化事件。|
|[unsubscribeSteeringWheelAngle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#unsubscribesteeringwheelangle)(): void|取消订阅方向盘旋转角度的变化事件。|
|[getAcceleratorPedalPosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#getacceleratorpedalposition)(): Promise<number>|获取油门踏板位置。使用Promise异步回调。|
|[subscribeAcceleratorPedalPosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#subscribeacceleratorpedalposition)(callback: [IntegerCallback](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#integercallback)): void|订阅油门踏板位置的变化事件。|
|[unsubscribeAcceleratorPedalPosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#unsubscribeacceleratorpedalposition)(): void|取消订阅油门踏板位置的变化事件。|
|[getBrakePedalPosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#getbrakepedalposition)(): Promise<number>|获取制动踏板位置。使用Promise异步回调。|
|[subscribeBrakePedalPosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#subscribebrakepedalposition)(callback: [IntegerCallback](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#integercallback)): void|订阅制动踏板位置的变化事件。|
|[unsubscribeBrakePedalPosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#unsubscribebrakepedalposition)(): void|取消订阅制动踏板位置的变化事件。|
|[getFuelLevel](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#getfuellevel)(): Promise<number>|获取剩余油量。使用Promise异步回调。|
|[subscribeFuelLevel](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#subscribefuellevel)(callback: [IntegerCallback](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#integercallback)): void|订阅剩余油量的变化事件。|
|[unsubscribeFuelLevel](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#unsubscribefuellevel)(): void|取消订阅剩余油量的变化事件。|

## 开发步骤

1. 导入相关模块。

   ```typescript
   import { carControl } from '@kit.CarKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   ```

2. 获取CoreManager实例。

   ```typescript
   try {
     let coreManager: carControl.CoreManager = carControl.getCoreManager();
     hilog.info(0x0000, 'testTag', 'getCoreManager success!');
   } catch (e) {
     hilog.error(0x0000, 'testTag', `getCoreManager error, error code: ${e}`);
   }
   ```

3. 控制氛围灯分区颜色与亮度。

   分区颜色或亮度设置仅在自定义模式下生效。应用可先通过[sendAtmosphereLampMode](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#sendatmospherelampmode)(1)进入自定义模式，再通过[sendPartitionColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#sendpartitioncolor)()和[sendPartitionBrightness](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#sendpartitionbrightness)()设置目标分区的颜色与亮度；也可通过[receivePartitionColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#receivepartitioncolor)()、[receivePartitionBrightness](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#receivepartitionbrightness)()获取当前值。上述异步接口需使用await等待返回结果。

   ```typescript
   try {
     let coreManager: carControl.CoreManager = carControl.getCoreManager();
     // 进入自定义模式，使分区颜色或亮度设置生效
     await coreManager.sendAtmosphereLampMode(1);
     // 设置天花板区域颜色为红色
     let color: carControl.RgbColor = { red: 255, green: 0, blue: 0 };
     await coreManager.sendPartitionColor(carControl.Partition.CEILING, color);
     // 设置天花板区域亮度为50
     await coreManager.sendPartitionBrightness(carControl.Partition.CEILING, 50);
     // 获取当前颜色与亮度
     let currentColor: carControl.RgbColor = await coreManager.receivePartitionColor(carControl.Partition.CEILING);
     let currentBrightness: number = await coreManager.receivePartitionBrightness(carControl.Partition.CEILING);
     hilog.info(0x0000, 'testTag',
       `color: ${JSON.stringify(currentColor)}, brightness: ${currentBrightness}`);
   } catch (e) {
     hilog.error(0x0000, 'testTag', `control atmosphere lamp error, error code: ${e}`);
   }
   ```

4. 订阅或取消订阅氛围灯分区颜色变化。

   应用可通过[subscribePartitionColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#subscribepartitioncolor)()订阅分区颜色变化事件，在回调中进行业务处理；在不再需要监听时，通过[unsubscribePartitionColor](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#unsubscribepartitioncolor)()取消订阅。

   ```typescript
   try {
     let coreManager: carControl.CoreManager = carControl.getCoreManager();
     const colorCallback: carControl.ColorCallback = {
       onColorChangeSignal: (color: carControl.RgbColor) => {
         hilog.info(0x0000, 'testTag', `color changed: ${JSON.stringify(color)}`);
       },
       onErrorSignal: (errorCode: number) => {
         hilog.error(0x0000, 'testTag', `color change error, error code: ${errorCode}`);
       }
     };
     coreManager.subscribePartitionColor(carControl.Partition.CEILING, colorCallback);
     hilog.info(0x0000, 'testTag', 'subscribePartitionColor success!');
     // 取消订阅
     coreManager.unsubscribePartitionColor(carControl.Partition.CEILING);
     hilog.info(0x0000, 'testTag', 'unsubscribePartitionColor success!');
   } catch (e) {
     hilog.error(0x0000, 'testTag', `subscribePartitionColor error, error code: ${e}`);
   }
   ```

5. 获取车辆状态。

   应用可通过[getSteeringWheelAngle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#getsteeringwheelangle)()获取方向盘角度，通过[getAcceleratorPedalPosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#getacceleratorpedalposition)()、[getBrakePedalPosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#getbrakepedalposition)()获取油门或制动踏板位置，通过[getFuelLevel](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#getfuellevel)()获取剩余油量。上述异步接口需使用await等待返回结果；若当前车型不支持对应信号，会抛出错误码1022620000。

   ```typescript
   try {
     let coreManager: carControl.CoreManager = carControl.getCoreManager();
     let angle: number = await coreManager.getSteeringWheelAngle();
     let acceleratorPosition: number = await coreManager.getAcceleratorPedalPosition();
     let brakePosition: number = await coreManager.getBrakePedalPosition();
     let fuelLevel: number = await coreManager.getFuelLevel();
     hilog.info(0x0000, 'testTag',
       `angle: ${angle}, accelerator: ${acceleratorPosition}, brake: ${brakePosition}, fuel: ${fuelLevel}`);
   } catch (e) {
     hilog.error(0x0000, 'testTag', `get vehicle status error, error code: ${e}`);
   }
   ```

6. 订阅或取消订阅车辆状态变化。

   应用可通过[subscribeSteeringWheelAngle](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#subscribesteeringwheelangle)()、[subscribeAcceleratorPedalPosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#subscribeacceleratorpedalposition)()、[subscribeBrakePedalPosition](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#subscribebrakepedalposition)()、[subscribeFuelLevel](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-car-service-car-control#subscribefuellevel)()订阅车辆状态变化事件；在不再需要监听时，通过对应的unsubscribe接口取消订阅。

   ```typescript
   try {
     let coreManager: carControl.CoreManager = carControl.getCoreManager();
     const intCallback: carControl.IntegerCallback = {
       onIntegerChangeSignal: (value: number) => {
         hilog.info(0x0000, 'testTag', `signal changed: ${value}`);
       },
       onIntegerErrorSignal: (errorCode: number) => {
         hilog.error(0x0000, 'testTag', `signal change error, error code: ${errorCode}`);
       }
     };
     // 订阅油门踏板位置变化
     coreManager.subscribeAcceleratorPedalPosition(intCallback);
     hilog.info(0x0000, 'testTag', 'subscribeAcceleratorPedalPosition success!');
     // 取消订阅油门踏板位置变化
     coreManager.unsubscribeAcceleratorPedalPosition();
     hilog.info(0x0000, 'testTag', 'unsubscribeAcceleratorPedalPosition success!');
   } catch (e) {
     hilog.error(0x0000, 'testTag', `subscribe vehicle status error, error code: ${e}`);
   }
   ```

