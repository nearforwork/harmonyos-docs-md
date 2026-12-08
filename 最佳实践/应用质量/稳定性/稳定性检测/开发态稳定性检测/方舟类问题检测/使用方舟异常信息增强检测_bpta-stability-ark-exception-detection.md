# 使用方舟异常信息增强检测

## 概述

在进行ArkTS项目开发中可能存在需要加载native模块的场景，开启方舟native模块加载异常信息增强功能后，可以丰富ArkTS项目中因加载native模块导致的报错信息，以便更准确地进行native问题定位。

## 启用方舟native模块加载异常信息增强

可以通过以下两种方式启用方舟native模块加载异常信息增强：

* 方式一 点击**Run > Edit Configurations >** **Diagnostics** ，勾选**Enhanced Error Info**。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/-5f-SUG8SAaAp_P-UD_b8A/zh-cn_image_0000002829086095.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=66124257D53B01A1C301A2B4F6AB90BB439C0D8E5B5AD8B84279C93146B72287)


* 方式二 通过命令行开启。

  ```screen
  aa start {abilityName} {bundleName} -E
  ```

## 启用方舟native模块加载异常信息增强后报错信息显示

1. 运行或调试当前应用。
2. 当程序出现因native模块加载导致的报错信息时，会显示更详细准确的错误信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/dn1fp37hRLOcqv2n0dF1ag/zh-cn_image_0000002800526230.png?HW-CC-KV=V1&HW-CC-Date=20261207T043209Z&HW-CC-Expire=31536000000&HW-CC-Sign=989745B6B62470FD2EF71A7EDC88DA0FA9C6061E46F7AB4CFCEB90433D7962B3)

