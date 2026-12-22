# 任务可视化与执行

从DevEco Studio 6.1.0 Beta1版本开始，Hvigor提供任务可视化窗口，用于展示工程和各个模块常用的构建任务，便于快速执行。

1. 点击编辑窗口右侧工具栏的**Hvigor** ，或者菜单栏**View > Tool Windows >** **Hvigor** ，打开任务可视化窗口，会显示当前product和构建模式下的任务，切换product和构建模式时会同步工程，同步成功后会刷新任务列表。
   * Tasks：工程级的任务。
   * Run Configurations：Run/Debug Configurations窗口中的任务。
   * 其他目录：模块级的任务，如entry。

   其中工程级和模块级的任务，build和help目录下是Hvigor的默认任务，other目录下是开发者[自定义的任务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-task)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/XsiHVXvGSxOMffbaqcyOSA/zh-cn_image_0000002810591174.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=50FB258EC2B9F1F2EDA9ACB7448366701785172AB780A336B14995BAEAC456ED)
2. 可以通过鼠标双击、鼠标右键或Enter键快速执行一个选中的任务，也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/Y4_2iZISRv--Qpb0eQb4WQ/zh-cn_image_0000002838591089.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C438F3480697C0C1F824B95EEC8A9020771F8B9136F30FE2CA9E368DC361DD9)打开Run Anything窗口，搜索任务并双击执行。

