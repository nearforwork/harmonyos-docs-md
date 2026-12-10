# 接入动态渲染SDK

请按照不同版本的游戏引擎接入动态渲染SDK。

## 4.26(含)至5.0(不含)游戏引擎的接入指导

### 前提条件

* 已安装4.26(含)至5.0(不含)版本的游戏引擎，且游戏引擎已适配OpenHarmony平台（arm64-v8a）。
* 已[下载动态渲染dynamicrender-ue4](https://developer.huawei.com/consumer/cn/doc/games-guides/pgp-dynamic-render-download-0000002649796230)。

### 第一步：导入插件

将完整**dynamicrender** 文件夹复制到如下任一位置**（游戏引擎或游戏工程）**：

* 游戏引擎：Engine/Plugins/dynamicrender-ue4-16.3.1.300 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/viRKL8hmRpKcSS_vz6xe2w/zh-cn_image_0000002722861925.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCF354C26189C2E3CF7B426151A02CBD23DB6778765A918CE05AB16E91572FC9)

* 游戏工程：YourProject/Plugins/dynamicrender-ue4-16.3.1.300 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/j8Yfq4m_S3iSEu_SptaSMg/zh-cn_image_0000002722981867.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=99153A65B56F25D83A3059D1660D39361A8B4920529A99FFA6379B1CF070C51D)

### 第二步：启用插件

* 方式一 打开Editor，选择"Plugins > DynamicRender"，勾选Dynamic Render，启用插件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/uwgWBZFcTxiDuwBY59lhAA/zh-cn_image_0000002721282567.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BE4758BDC9ABAF0677002DED33286979FC570E66FD2161562B72EDA5B766E01)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/IYDB39ioTbmSonXBBE6bxQ/zh-cn_image_0000002691603812.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=36942F5D3F187B802B3CE2CCCAAE87F1EC964364C226911B3AEFFB3E110AFF3F)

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

* 游戏引擎：Engine/Plugins/dynamicrender-ue5-16.3.1.300 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/OP-lhPcURDaUdET078ZGYg/zh-cn_image_0000002693747046.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFEF05AB1D55306F7B29EB0A97ADB2440F026AD2BFA12C199BDE65A7CED8E3C1)


* 游戏工程：YourProject/Plugins/dynamicrender-ue5-16.3.1.300 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/K8bnksdFTSOZxUfcQK8FuA/zh-cn_image_0000002723386519.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=D17E8B3AF5C6D8BF6137CD533ADF0A3B2ADDBAC3ECD808CCA3533CF7B9618544)

### 第二步：启用插件

* 方式一 打开Editor，选择"Plugins > DynamicRender"，勾选Dynamic Render，启用插件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/XqbeuKiRSW2-GazIRIUFtA/zh-cn_image_0000002693587162.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B3402F2B625762482A832CAED6E730AD611EC382C9C256CE5157C17F03CCCA0)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/3ehX9NotRDeKGDGMLpZcJg/zh-cn_image_0000002723266595.png?HW-CC-KV=V1&HW-CC-Date=20261210T113232Z&HW-CC-Expire=31536000000&HW-CC-Sign=38B6935C4586ABB53DA6C26EB5BBCD08A3562C2D4CCB21C162B12C86C8BE9D7D)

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

