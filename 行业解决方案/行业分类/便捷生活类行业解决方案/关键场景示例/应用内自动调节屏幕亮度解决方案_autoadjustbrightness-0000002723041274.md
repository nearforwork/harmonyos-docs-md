# 应用内自动调节屏幕亮度解决方案

## 场景介绍

在出行配送场景中，骑手频繁往返于室内与户外强光环境，若屏幕亮度不随环境光自动提升，户外强光下屏幕内容难以辨认，严重影响接单操作与骑行安全。围绕这一场景，本示例提供"感知即调、关即还原、配置留存"的应用内亮度管理能力：

* 亮度自动调节：订阅环境光传感器实时感知光照强度，变化超过防抖阈值时自动将光照线性映射为窗口亮度，户外强光下屏幕始终清晰可读。
* 亮度自动还原：关闭自动调节或页面销毁时，窗口亮度自动恢复为系统默认值，不干扰用户的手动亮度设置。
* 设置状态持久化：6项设置开关通过用户首选项以Key-Value形式落盘，应用重启后保留用户偏好。

本示例使用[sensor.on(SensorId.AMBIENT_LIGHT)](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-sensor#sensoronsensoridambient_light9)订阅环境光传感器数据，基于[setWindowBrightness](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/arkts-apis-window-window#setwindowbrightness9)动态调节窗口亮度，并通过[preferences](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-data-preferences)持久化用户设置状态。当环境光照度变化超过阈值时，自动将光照强度映射为窗口亮度值并实时更新，关闭时恢复系统默认亮度。

## 效果预览

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/hgTFXbHmTeeVYSdbhQczTA/zh-cn_image_0000002776417602.png?HW-CC-KV=V1&HW-CC-Date=20261201T084701Z&HW-CC-Expire=31536000000&HW-CC-Sign=64EB92F88275B80B09A77519AFF28D069B4960A8C8CD0819135CDCF28AB894BE "点击放大")

## 实现思路

1. 环境光传感器订阅与亮度映射：通过sensor.on订阅环境光传感器，以1秒间隔（interval单位为纳秒）持续获取光照强度（lux），将其线性映射到0.1~1.0的窗口亮度范围，并设置0.05的防抖阈值，避免频繁调节：

   ```ts
   sensor.on(sensor.SensorId.AMBIENT_LIGHT, (data: sensor.LightResponse) => {
     const lux: number = data.intensity;
     // ...
     this.adjustBrightness(lux);
   }, { interval: SENSOR_INTERVAL });
   ```

   亮度映射与防抖逻辑：

   ```ts
   adjustBrightness(lux: number): void {
     if (this.windowInstance === undefined) {
       return;
     }

     // Linearly map ambient light intensity to the 0.1 ~ 1.0 range
     let targetBrightness: number = lux / LUX_DIVISOR;
     targetBrightness = Math.max(BRIGHTNESS_MIN, Math.min(BRIGHTNESS_MAX, targetBrightness));
     targetBrightness = Math.round(targetBrightness * 100) / 100;

     // Debounce: update only when the brightness change exceeds the threshold
     if (Math.abs(targetBrightness - this.currentBrightness) > BRIGHTNESS_THRESHOLD) {
       this.currentBrightness = targetBrightness;
       this.setBrightness(targetBrightness);
     }
   }
   ```

2. 窗口亮度控制。初始化时通过window.getLastWindow获取窗口实例。调用setWindowBrightness设置亮度值（范围0.0~1.0，-1表示恢复系统默认）。页面销毁或关闭自动调节时，将窗口亮度重置为系统默认值：

   ```ts
   // Set the window brightness, -1 restores the system default
   await this.windowInstance.setWindowBrightness(brightness);
   ```

3. 用户设置持久化。使用preferences模块以Key-Value形式持久化6项开关状态。首次访问时初始化preferences单例实例：

   ```ts
   instance.store = preferences.getPreferencesSync(context, { name: PREFERENCES_NAME });
   ```

   开关状态写入内存缓存后调用flush异步落盘：

   ```ts
   this.store.putSync(key, value);
   await this.store.flush();
   ```

## 环境准备

* 本示例基于DevEco Studio 6.1.1 Release版本进行编译运行。
* 本示例基于API Version 24 Release版本进行开发与验证。

## 工程目录

```ts
├──entry/src/main/ets                         //代码
│  ├──common
│  │  ├──Constants.ets                        //共享常量和设置键枚举
│  │  └──Logger.ets                           //统一的 hilog 封装
│  ├──components
│  │  ├──ListCard.ets                         // 可复用的圆角卡片容器
│  │  └──SettingSwitchRow.ets                 // 带开关的设置行
│  ├──data
│  │  └──SettingsRepository.ets               // 设置持久化仓库
│  ├──entryability
│  │  └──EntryAbility.ets                     // 入口能力
│  ├──pages
│  │  └──Index.ets                            //主页面（Tabs 容器）
│  └──service
│     └──BrightnessService.ets                // 亮度传感器服务
└──entry/src/main/resources                   //应用资源
```

## 参考文档

* [@ohos.sensor (传感器)](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/js-apis-sensor)
* [setWindowBrightness](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/arkts-apis-window-window#setwindowbrightness9)
* [通过用户首选项实现数据持久化 (ArkTS)](https://developer.huawei.com/consumer/cn/doc/doccenter-capabilities/data-persistence-by-preferences)

## 示例代码

[应用内自动调节屏幕亮度解决方案示例代码](https://gitcode.com/scenario_samples/AutoAdjustBrightness)

