# DevEco Studio如何调整页面窗口布局

## 问题现象

* 问题一：侧边按键被删除后如何恢复？例如日志按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/SNcbBfFfTCqvOXF6TTVQOw/zh-cn_image_0000002628565334.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=85584B077DFFC9ACD540D19B119CED2BD39975F3430A06650ADE9C0A5D354BD2 "点击放大")

* 问题二：日志窗口侧边功能按钮被删除后如何恢复？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/hHXeKYaFRCOO7p98l6DI6A/zh-cn_image_0000002628405432.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=079D600AAD2781DA4BC926FBA29112DFC38C1B3897B663C34B262B7A4F0A2383 "点击放大")

* 问题三：需要结合断点和日志信息进行调试，如何设置调试界面和日志输出界面同时在底部展示？
  * 调试窗口： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/n6nQJSrMSuOr2ifeUnRgAQ/zh-cn_image_0000002658924639.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BF502E290FA3B354277576811BA4DA4A5A56B791F9069561AD34772DA226C26 "点击放大")

  * 日志窗口： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/YZgdCKg_QBupqyn9vFUoZA/zh-cn_image_0000002658804703.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=25906A449F71EA0D3C6F0B1A8D5365AC0FB9B8581EE0C202F7C04D42E7C50E13 "点击放大")

* 问题四：日志窗口中按键分别对应什么能力？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/DBwUpA0zR5CwFENUAI6jTg/zh-cn_image_0000002628565336.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=034A63809DF287A96FA9B65196E1EAAAF758EEF166CE2E09689F5CB6A089623D)

## 背景知识

[DevEco Studio集成开发环境](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-tools-overview#section268251193716)：HUAWEI DevEco Studio（获取工具请单击链接下载，以下简称DevEco Studio）是基于IntelliJ IDEA Community开源版本打造，面向HarmonyOS应用/元服务开发场景的一站式集成开发环境。提供AI辅助编程、编译构建、UI实时预览、代码调试、性能调优、模拟器等功能，帮助你高效开发HarmonyOS应用/元服务。

## 解决方案

* 问题一：通过**视图** -**工具窗口** -**日志** 或者**Ctrl+Alt+5** 重新打开日志窗口。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/HDx7ZaQ5RHmexM0jbdbUrw/zh-cn_image_0000002628405434.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD2784A6D8D1EB4C9C70BC308A5626008C0A6FD899815DC830AE76F0AA58A8AB "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/q2tMSaNMQeK8QfYixyH5Sw/zh-cn_image_0000002658924641.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=56528669E84509B67DA9F36D169505C1D704A641965418755ED4B362D81B95EE "点击放大")

* 问题二：通过将鼠标移动至日志窗口内，点击右上角三点显示菜单选项图标，或者鼠标右键点击日志窗口顶部，选中**显示工具栏** 。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/jUIljK9EQNChD_LlRDQ98A/zh-cn_image_0000002658804705.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC75A8B82F8FC4E2A5CC80626B532360116679A61E96A331BF69D8F9B6F27E9A "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/9B_p9l83Rc2OxILEuVtH-w/zh-cn_image_0000002628565338.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE047E16DD7C0BF3FA8CD2736AA2757A9944DECF7E9721E3A8875C6DA2DCE7E2 "点击放大")

* 问题三：通过将鼠标移动至日志窗口内，点击右上角三点显示菜单选项图标，或者鼠标右键点击日志窗口顶部，选中**移动到** ，调整窗口位置，可选择**底部 右** 。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/LYBLBvpdR_CSl-XugfHuGA/zh-cn_image_0000002628405436.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=CEC99045CBF857F4CFF40B89C4DFE210A569C89C4D5D8671E0492A798950FF73 "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/Xg6nM-S5QzaAiAvUFVIexw/zh-cn_image_0000002658924643.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=A46C4A728A09393D253E59B515AB89BE6D0D6AAA1FB2D47386D402638F27DE5C "点击放大")

* 问题四：通过将鼠标移动至日志窗口内，点击右上角三点显示菜单选项图标，或者鼠标右键点击日志窗口顶部，点击**？帮助**，即可跳转至文档介绍。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/VKf6Z-3OQ2K5cRxWER5ozg/zh-cn_image_0000002658804707.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E5528CFE77F0CCA37C4B248CC6BB41676FEFAC3805B90518220CA65DF8C8509 "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/fdHGr_KvTguKLvATl-SAyg/zh-cn_image_0000002628565340.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=4514C70642D0EFC7E33897C955277FA86DD2350D144D9F67113F104315BADB71 "点击放大")

