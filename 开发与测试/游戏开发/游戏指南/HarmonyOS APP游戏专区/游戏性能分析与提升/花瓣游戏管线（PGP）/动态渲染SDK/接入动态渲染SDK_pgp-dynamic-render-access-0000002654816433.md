# 接入动态渲染SDK

请按照不同版本的游戏引擎接入动态渲染SDK。

## 4.26(含)至5.0(不含)游戏引擎的接入指导

### 前提条件

* 已安装4.26(含)至5.0(不含)版本的游戏引擎，且游戏引擎已适配OpenHarmony平台（arm64-v8a）。
* 已[下载动态渲染dynamicrender-ue4](https://developer.huawei.com/consumer/cn/doc/games-guides/pgp-dynamic-render-download-0000002649796230)。

### 第一步：导入插件

将完整**dynamicrender** 文件夹复制到如下任一位置**（游戏引擎或游戏工程）**：

* 游戏引擎：Engine/Plugins/dynamicrender-ue4-16.3.1.300 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/viRKL8hmRpKcSS_vz6xe2w/zh-cn_image_0000002722861925.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D2409F7FBADD6BF9DBCE377C94F8EFEB1077D183DA83BCE6467D4AE1DB7011A)

* 游戏工程：YourProject/Plugins/dynamicrender-ue4-16.3.1.300 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/j8Yfq4m_S3iSEu_SptaSMg/zh-cn_image_0000002722981867.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0287C744E3119FC535C92105096EE63CBF87FE82E720A30DDAEA11F76473AD2)

### 第二步：启用插件

* 方式一 打开Editor，选择"Plugins > DynamicRender"，勾选Dynamic Render，启用插件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/uwgWBZFcTxiDuwBY59lhAA/zh-cn_image_0000002721282567.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=5377D06155A23425795F92F229B016D21C81880A9DA5A9B0DD96096EAE5BBE92)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/IYDB39ioTbmSonXBBE6bxQ/zh-cn_image_0000002691603812.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=48386539A5A4242DCC7C82DB503A543E2564DA1ACE6E3A1EAC0C60EAFA87A5D5)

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

* 游戏引擎：Engine/Plugins/dynamicrender-ue5-16.3.1.300 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/OP-lhPcURDaUdET078ZGYg/zh-cn_image_0000002693747046.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=8860F05DE986A0DF1B6930903C32E3B4B6E84ECB1475B9F5D4925B90FA95527A)


* 游戏工程：YourProject/Plugins/dynamicrender-ue5-16.3.1.300 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/K8bnksdFTSOZxUfcQK8FuA/zh-cn_image_0000002723386519.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=38A3BDBAD23B1328D15E01BFFD34EBE9D0A63EF42E723317CD97FA2A707E3F0E)

### 第二步：启用插件

* 方式一 打开Editor，选择"Plugins > DynamicRender"，勾选Dynamic Render，启用插件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/XqbeuKiRSW2-GazIRIUFtA/zh-cn_image_0000002693587162.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=B732012FA802DE7B4A545CF18435D5A680087AE0246BD25BFCF90265AE4781C9)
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/3ehX9NotRDeKGDGMLpZcJg/zh-cn_image_0000002723266595.png?HW-CC-KV=V1&HW-CC-Date=20261222T061832Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6302F4579B240E197076D2049B05E21805241B2FD5F38B7EE1CFD3E8ABDFA0A)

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

