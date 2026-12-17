# 调试概述

鸿蒙电脑DevEco Studio提供了丰富的HarmonyOS应用/元服务调试能力，支持JS、ArkTS、C/C++调试，帮助开发者更方便、高效地调试应用/元服务。

HarmonyOS应用/元服务调试支持使用本机、真机设备、多设备预览器调试。接下来以使用真机设备为例进行说明，详细的调试流程如下图所示。关于本机和多设备预览器的调试请参考[使用本地真机运行应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-device)和[使用多设备预览器运行应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-previewer)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/LrV8hXVzR9inOW2SLxY7XQ/zh-cn_image_0000002810167058.png?HW-CC-KV=V1&HW-CC-Date=20261217T034407Z&HW-CC-Expire=31536000000&HW-CC-Sign=55D0FF421936D3533C255F0C627A53433159D16F036978F778CF896842A9C360)

1. [配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-signing)：使用真机设备进行调试前需要对HAP进行签名。
2. [设置调试代码类型](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-debug-configurations#section1170735241213)：调试类型默认为Detect Automatically**。**
3. [设置HAP安装方式](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-run-debug-configurations#section531811771410)：选择先卸载应用/元服务后再重新安装或覆盖安装。
4. [启动调试](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-arkts-debug)：启动debug调试或attach调试。

