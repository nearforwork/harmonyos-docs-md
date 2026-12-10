# 任务可视化与执行

从DevEco Studio 6.1.0 Beta1版本开始，Hvigor提供任务可视化窗口，用于展示工程和各个模块常用的构建任务，便于快速执行。

1. 点击编辑窗口右侧工具栏的**Hvigor** ，或者菜单栏**View > Tool Windows >** **Hvigor** ，打开任务可视化窗口，会显示当前product和构建模式下的任务，切换product和构建模式时会同步工程，同步成功后会刷新任务列表。
   * Tasks：工程级的任务。
   * Run Configurations：Run/Debug Configurations窗口中的任务。
   * 其他目录：模块级的任务，如entry。

   其中工程级和模块级的任务，build和help目录下是Hvigor的默认任务，other目录下是开发者[自定义的任务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-task)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/m6I3Z9S1RB-tIcfw6lVYog/zh-cn_image_0000002821743253.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=65C56B0F9BB142B3F9144BB9EC6143BA00F490B2F29E8EA0E7C8AB9538446991)
2. 可以通过鼠标双击、鼠标右键或Enter键快速执行一个选中的任务，也可以点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/COWFHklyRAmkHhQPZEgiWw/zh-cn_image_0000002793023310.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFFD335BF9A9850BB0CC45374208AD8C3DFE4276DA5EE8272D683A5E2762E8E4)打开Run Anything窗口，搜索任务并双击执行。

