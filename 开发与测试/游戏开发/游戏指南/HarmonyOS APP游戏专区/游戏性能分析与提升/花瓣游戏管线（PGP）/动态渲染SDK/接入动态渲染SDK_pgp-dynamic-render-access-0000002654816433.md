# 接入动态渲染SDK

请按照不同版本的游戏引擎接入动态渲染SDK。

## 4.26(含)至5.0(不含)游戏引擎的接入指导

### 前提条件

* 已安装4.26(含)至5.0(不含)版本的游戏引擎，且游戏引擎已适配OpenHarmony平台（arm64-v8a）。
* 已[下载动态渲染dynamicrender-ue4](https://developer.huawei.com/consumer/cn/doc/games-guides/pgp-dynamic-render-download-0000002649796230)。

### 第一步：导入插件

将完整**dynamicrender** 文件夹复制到如下任一位置**（游戏引擎或游戏工程）**：

* 游戏引擎：Engine/Plugins/dynamicrender-ue4-16.3.1.300 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/viRKL8hmRpKcSS_vz6xe2w/zh-cn_image_0000002722861925.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=AABD8413B54D36A859A37B3605D3FB616073C09387A07DD380886D886A5234E3)

* 游戏工程：YourProject/Plugins/dynamicrender-ue4-16.3.1.300 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/j8Yfq4m_S3iSEu_SptaSMg/zh-cn_image_0000002722981867.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=5351C448AE2F72F15334B65684BB310C8029B7BE9240E30EF2FBF5EA8EEB0DC4)

### 第二步：启用插件

* 方式一 打开Editor，选择"Plugins > DynamicRender"，勾选Dynamic Render，启用插件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/uwgWBZFcTxiDuwBY59lhAA/zh-cn_image_0000002721282567.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=6CE2B1EB3BE4209D3603D7541BC2FE7BF8FCA7CE8E5B78505D6500962E94D772)
* 方式二

  在项目根目录的**.uproject** 文件中添加插件依赖，启用插件。示例如下：

  ```screen
  "Plugins": [
  {
    "Name": "DynamicRender",
    "Enabled": true
  }
  ]
  ```

### 插件配置项说明

DynamicRender插件的配置文件路径在YourProject/config/DefaultDynamicRender.ini路径下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/IYDB39ioTbmSonXBBE6bxQ/zh-cn_image_0000002691603812.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=69CA11848F4C3C85CA75FF90DFF2576BCD1A98BA59038EDE82D7A1016450693B)

|配置项|默认值|CVar|ini|说明|
|:--------------------------|:----|:-----------------------------------------|:---------------------------|:----------------------------------------|
|Enable Dynamic Render|true|r.DynamicRender.Enable|bEnableDynamicRende|动态渲染总开关。|
|Detection Interval (Frames)|6|r.DynamicRender.FramesToSkip|FramesToSkip|检测间隔。 默认每6帧检测一次。|
|Idle|false|r.DynamicRender.System.Idle.Enable|bEnableIdleHeuristic|挂机检测。 当系统判断当前处于挂机状态降低分辨率和帧率。 需注意当前挂机暂未开放。|
|Device Motion|true|r.DynamicRender.System.DeviceMotion.Enable|bEnableCameraMotionHeuristic|设备颠簸检测。 当系统判断当前处于运动中并且在口袋里时降低分辨率和帧率。|
|Camera Motion|true|r.DynamicRender.System.CameraMotion.Enable|bEnableDeviceMotionHeuristic|相机运动检测。 当系统判断玩家视角处于快速转动时降低分辨率。|
|Face Down|true|r.DynamicRender.System.FaceDown.Enable|bEnableFaceDownHeuristic|倒扣检测。 当系统判断当前处于倒扣状态时，降低分辨率和帧率。|

## 5.x游戏引擎的接入指导

### 前提条件

* 已安装5.x版本的游戏引擎，且游戏引擎已适配OpenHarmony平台（arm64-v8a）。
* 已[下载动态渲染dynamicrender-ue5](https://developer.huawei.com/consumer/cn/doc/games-guides/pgp-dynamic-render-download-0000002649796230)。
* **触摸和键盘遮挡启发式需** **要使用** **Vulkan后端，否则不生效。**

### 第一步：导入插件

将完整**dynamicrender** 文件夹复制到如下任一位置**（游戏引擎或游戏工程）** **：**

* 游戏引擎：Engine/Plugins/dynamicrender-ue5-16.3.1.300 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/OP-lhPcURDaUdET078ZGYg/zh-cn_image_0000002693747046.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=928F70D19C3849DA01BA47DFE9D7FF3F98C405E1945335CC4C7229CE191E602E)


* 游戏工程：YourProject/Plugins/dynamicrender-ue5-16.3.1.300 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/K8bnksdFTSOZxUfcQK8FuA/zh-cn_image_0000002723386519.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7EF91CD66B7EFABC583D4DD6773C9FA1425950227048B5106E8849F8D36750E)

### 第二步：启用插件

* 方式一 打开Editor，选择"Plugins > DynamicRender"，勾选Dynamic Render，启用插件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/XqbeuKiRSW2-GazIRIUFtA/zh-cn_image_0000002693587162.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB57AD971DCA45F57AB1C9C5308F4B18F6924436EEFB5357BD46D9DE28CE58B1)
* 方式二

  在项目根目录的**.uproject** 文件中添加插件依赖，启用插件。示例如下：

  ```screen
  "Plugins": [
  {
    "Name": "DynamicRender",
    "Enabled": true
  }
  ]
  ```

### 插件配置项说明

DynamicRender插件的配置文件路径在YourProject/config/DefaultDynamicRender.ini路径下。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/3ehX9NotRDeKGDGMLpZcJg/zh-cn_image_0000002723266595.png?HW-CC-KV=V1&HW-CC-Date=20261211T004033Z&HW-CC-Expire=31536000000&HW-CC-Sign=F93B10EEEC7DBC3F8250F94A966A27E1E2BFFEA9578D8168FA337B44AB582A65)

|配置项|默认值|CVar|ini|说明|
|:--------------------------|:----|:-----------------------------------------|:---------------------------|:----------------------------------------|
|Enable Dynamic Render|true|r.DynamicRender.Enable|bEnableDynamicRende|动态渲染总开关。|
|Detection Interval (Frames)|6|r.DynamicRender.FramesToSkip|FramesToSkip|检测间隔。 默认每6帧检测一次。|
|Idle|false|r.DynamicRender.System.Idle.Enable|bEnableIdleHeuristic|挂机检测。 当系统判断当前处于挂机状态降低分辨率和帧率。 需注意当前挂机暂未开放。|
|Face Down|true|r.DynamicRender.System.FaceDown.Enable|bEnableFaceDownHeuristic|倒扣检测。 当系统判断当前处于倒扣状态时，降低分辨率和帧率。|
|Device Motion|true|r.DynamicRender.System.DeviceMotion.Enable|bEnableDeviceMotionHeuristic|设备颠簸检测。 当系统判断当前处于运动中并且在口袋里时降低分辨率和帧率。|
|Camera Motion|true|r.DynamicRender.System.CameraMotion.Enable|bEnableCameraMotionHeuristic|相机运动检测。 当系统判断玩家视角处于快速转动时降低分辨率。|
|Touch VRS|true|r.DynamicRender.TouchVRS.Enable|bEnableTouchVRSHeuristic|触控遮挡检测。 当系统判断玩家手指触摸屏幕是降低触控处分辨率|
|Keyboard VRS|true|r.DynamicRender.KeyboardVRS.Enable|bEnableKeyboardVRSHeuristic|虚拟键盘检测。 当系统判断弹出虚拟键盘时降低遮挡部分的分辨率|

