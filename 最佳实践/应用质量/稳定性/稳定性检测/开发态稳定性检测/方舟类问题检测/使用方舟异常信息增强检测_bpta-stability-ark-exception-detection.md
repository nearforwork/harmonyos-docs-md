# 使用方舟异常信息增强检测

## 概述

在进行ArkTS项目开发中可能存在需要加载native模块的场景，开启方舟native模块加载异常信息增强功能后，可以丰富ArkTS项目中因加载native模块导致的报错信息，以便更准确地进行native问题定位。

## 启用方舟native模块加载异常信息增强

可以通过以下两种方式启用方舟native模块加载异常信息增强：

* 方式一

  点击**Run > Edit Configurations >** **Diagnostics** ，勾选**Enhanced Error Info**。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/D6jIJiz_QBeWbq2UmMLT3A/zh-cn_image_0000002838671559.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=038ED715EA58BE556AC70AD1001D5B4F3E82CF05ADA5C3C38E2F2DA0B124D9BE)
* 方式二

  通过命令行开启。

  ```screen
  aa start {abilityName} {bundleName} -E
  ```

## 启用方舟native模块加载异常信息增强后报错信息显示

1. 运行或调试当前应用。

2. 当程序出现因native模块加载导致的报错信息时，会显示更详细准确的错误信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/LpC3b4LNQqWKFeR27ONOXw/zh-cn_image_0000002810551628.png?HW-CC-KV=V1&HW-CC-Date=20261218T073836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9856D359D6DEC952A50CB2B4FD0FE458C14494D9ED345CA3593432763BC4C0B9)

