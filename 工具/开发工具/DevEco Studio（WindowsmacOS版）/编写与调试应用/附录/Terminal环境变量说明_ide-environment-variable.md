# Terminal环境变量说明

在DevEco Studio的Terminal中执行hvigor、ohpm等命令时，默认使用内置的环境变量，无需额外配置。

DevEco Studio内置环境变量的设置方式如下：

点击菜单栏**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Tools > Terminal**，勾选以下选项表示开启内置环境变量，重启DevEco Studio后生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/5pcIUWEURTKCPR7olVOw1w/zh-cn_image_0000002792863284.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=794525B8CAF10D9674C433DFB3C3A5DDE16815B05E4F0F9E9E8D60F893EB24FE)

除了内置的环境变量外，开发者也可以在本地系统中配置PATH环境变量。如果同时配置了内置环境变量和本地系统环境变量，两者存在优先级关系，实际生效的环境变量如下。

* DevEco Studio 6.0.2 Release（6.0.2.650）及以上版本：内置环境变量生效。
* DevEco Studio 6.0.2 Release（6.0.2.650）之前的版本：
  * Windows：内置环境变量生效。
  * macOS：本地系统环境变量生效。

