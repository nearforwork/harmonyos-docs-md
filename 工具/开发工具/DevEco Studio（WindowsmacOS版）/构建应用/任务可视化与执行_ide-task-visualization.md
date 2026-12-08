# 任务可视化与执行

从DevEco Studio 6.1.0 Beta1版本开始，Hvigor提供任务可视化窗口，用于展示工程和各个模块常用的构建任务，便于快速执行。

1. 点击编辑窗口右侧工具栏的**Hvigor** ，或者菜单栏**View > Tool Windows >** **Hvigor** ，打开任务可视化窗口，会显示当前product和构建模式下的任务，切换product和构建模式时会同步工程，同步成功后会刷新任务列表。
   * Tasks：工程级的任务。
   * Run Configurations：Run/Debug Configurations窗口中的任务。
   * 其他目录：模块级的任务，如entry。

   其中工程级和模块级的任务，build和help目录下是Hvigor的默认任务，other目录下是开发者[自定义的任务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-task)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/QZyggGs1TCC2GMZ1yGVgdw/zh-cn_image_0000002821743253.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1AFCD3FBF8AE9D6073FBAA49A51BD66CFCF21BD84A4DB1197E2D6996D00C011)
2. 可以通过鼠标双击、鼠标右键或Enter键快速执行一个选中的任务，也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/SxF3GyQATvWsZC2NZpUJ-g/zh-cn_image_0000002793023310.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8FA351ADA0DC9F2220D96B6B7D4C0B464E851FAA11139698BE45816E90576E8)打开Run Anything窗口，搜索任务并双击执行。

