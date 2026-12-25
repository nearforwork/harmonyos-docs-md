# DevEco Studio如何调整页面窗口布局

## 问题现象

* 问题一：侧边按键被删除后如何恢复？例如日志按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/SNcbBfFfTCqvOXF6TTVQOw/zh-cn_image_0000002628565334.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=E67A0973C52083625C2B782E3F2653A9B3833B58BC422C1E672BA766317AF4BF "点击放大")

* 问题二：日志窗口侧边功能按钮被删除后如何恢复？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/hHXeKYaFRCOO7p98l6DI6A/zh-cn_image_0000002628405432.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=278CD6C6A765895F22CB789485AF59767B051CFF2E87F47FDC85D9470BBC58C2 "点击放大")

* 问题三：需要结合断点和日志信息进行调试，如何设置调试界面和日志输出界面同时在底部展示？
  * 调试窗口： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/n6nQJSrMSuOr2ifeUnRgAQ/zh-cn_image_0000002658924639.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E9F0BBB632A30DDDE1C42FBEF69C08F03F6D587DA1A8FAE25B109DE9491722F "点击放大")

  * 日志窗口： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/YZgdCKg_QBupqyn9vFUoZA/zh-cn_image_0000002658804703.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=F168043CCB82B9A922120540A150B953B1A9D6E014C43FDDC29FB91A702F73E7 "点击放大")

* 问题四：日志窗口中按键分别对应什么能力？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/DBwUpA0zR5CwFENUAI6jTg/zh-cn_image_0000002628565336.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8E0F6AF497936319854F4E8BC2955533FC7762DBC5DDAB8CE333E85F7952577)

## 背景知识

[DevEco Studio集成开发环境](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-tools-overview#section268251193716)：HUAWEI DevEco Studio（获取工具请单击链接下载，以下简称DevEco Studio）是基于IntelliJ IDEA Community开源版本打造，面向HarmonyOS应用/元服务开发场景的一站式集成开发环境。提供AI辅助编程、编译构建、UI实时预览、代码调试、性能调优、模拟器等功能，帮助你高效开发HarmonyOS应用/元服务。

## 解决方案

* 问题一：通过**视图** -**工具窗口** -**日志** 或者**Ctrl+Alt+5** 重新打开日志窗口。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/HDx7ZaQ5RHmexM0jbdbUrw/zh-cn_image_0000002628405434.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA7F9E8CAEE19139352058A63068E880BC6AE810955FEB7EE7F982C0EA3F5C31 "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/q2tMSaNMQeK8QfYixyH5Sw/zh-cn_image_0000002658924641.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=27D125C192DAB49CA314EE0122AF80425AF5A729AD90D5252CE630E759E846D6 "点击放大")

* 问题二：通过将鼠标移动至日志窗口内，点击右上角三点显示菜单选项图标，或者鼠标右键点击日志窗口顶部，选中**显示工具栏** 。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/jUIljK9EQNChD_LlRDQ98A/zh-cn_image_0000002658804705.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=11FDD0153F769ED36197E35D064BFAAB4183045DD996FE046CB43BF08EEB28C2 "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/9B_p9l83Rc2OxILEuVtH-w/zh-cn_image_0000002628565338.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=28BA56940AAFE662A2538A055D2DA0CB2F46DCA7E90443C4FDE3B86550764A92 "点击放大")

* 问题三：通过将鼠标移动至日志窗口内，点击右上角三点显示菜单选项图标，或者鼠标右键点击日志窗口顶部，选中**移动到** ，调整窗口位置，可选择**底部 右** 。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/LYBLBvpdR_CSl-XugfHuGA/zh-cn_image_0000002628405436.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC831DBADC4E73D7D5068DC777771FC7434E8D300ABAA57BD7E49759F2BBA3F2 "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/Xg6nM-S5QzaAiAvUFVIexw/zh-cn_image_0000002658924643.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A122A3D38DE26A41542291FFCB37CC51799AFD973409B20B37076F68BB33734 "点击放大")

* 问题四：通过将鼠标移动至日志窗口内，点击右上角三点显示菜单选项图标，或者鼠标右键点击日志窗口顶部，点击**？帮助**，即可跳转至文档介绍。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/VKf6Z-3OQ2K5cRxWER5ozg/zh-cn_image_0000002658804707.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=E08352F65E84C0B99CEB5F26FE89407C5874A3F2A92EDDD44200F5A216986A38 "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/fdHGr_KvTguKLvATl-SAyg/zh-cn_image_0000002628565340.png?HW-CC-KV=V1&HW-CC-Date=20261225T062448Z&HW-CC-Expire=31536000000&HW-CC-Sign=5311DC60F2B66B48188DF7761BDD4E44926674375C698106B399C80F5CF206AE "点击放大")

