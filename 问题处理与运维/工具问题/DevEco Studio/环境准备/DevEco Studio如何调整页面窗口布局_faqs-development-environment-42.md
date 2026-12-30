# DevEco Studio如何调整页面窗口布局

## 问题现象

* 问题一：侧边按键被删除后如何恢复？例如日志按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/SNcbBfFfTCqvOXF6TTVQOw/zh-cn_image_0000002628565334.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6E5A7C39410CB0C5423777CC5B673DAC8859FAE076CDDD2C6CF77132E52D6C4 "点击放大")

* 问题二：日志窗口侧边功能按钮被删除后如何恢复？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/hHXeKYaFRCOO7p98l6DI6A/zh-cn_image_0000002628405432.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=C327D046C7B4298E2D5B2BE58E7A487D869DE9895333CDDBF9F55157A2E3816E "点击放大")

* 问题三：需要结合断点和日志信息进行调试，如何设置调试界面和日志输出界面同时在底部展示？
  * 调试窗口： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/n6nQJSrMSuOr2ifeUnRgAQ/zh-cn_image_0000002658924639.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD6F64276874DE50B9944FCBB30A00DABF8F15752305276A30212CE5BD1FE999 "点击放大")

  * 日志窗口： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/YZgdCKg_QBupqyn9vFUoZA/zh-cn_image_0000002658804703.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=59FE5B8B0CEAA31A155EBF0B8EFDACAB9B872EACB7CCB34C4242859BA6A7962A "点击放大")

* 问题四：日志窗口中按键分别对应什么能力？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/DBwUpA0zR5CwFENUAI6jTg/zh-cn_image_0000002628565336.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE838A6A9C5383F508BCBE39CC4389CEE0904F940425290A35F61D2717B4FAB5)

## 背景知识

[DevEco Studio集成开发环境](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-tools-overview#section268251193716)：HUAWEI DevEco Studio（获取工具请单击链接下载，以下简称DevEco Studio）是基于IntelliJ IDEA Community开源版本打造，面向HarmonyOS应用/元服务开发场景的一站式集成开发环境。提供AI辅助编程、编译构建、UI实时预览、代码调试、性能调优、模拟器等功能，帮助你高效开发HarmonyOS应用/元服务。

## 解决方案

* 问题一：通过**视图** -**工具窗口** -**日志** 或者**Ctrl+Alt+5** 重新打开日志窗口。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/HDx7ZaQ5RHmexM0jbdbUrw/zh-cn_image_0000002628405434.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=31EF985D2D5CF3F202F901AB02C2BB0383A43F58944569CFD8993BC2D60BA939 "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/q2tMSaNMQeK8QfYixyH5Sw/zh-cn_image_0000002658924641.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C1D1CD6F2A688C71AB1154B0F577035086676CDF7ADEC9C4074B4535DA512E9 "点击放大")

* 问题二：通过将鼠标移动至日志窗口内，点击右上角三点显示菜单选项图标，或者鼠标右键点击日志窗口顶部，选中**显示工具栏** 。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/jUIljK9EQNChD_LlRDQ98A/zh-cn_image_0000002658804705.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6D3F5471C0D56E2445926D61D17D9B0B19587E9F9CBD68F9D91CD6179E7CCDE "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/9B_p9l83Rc2OxILEuVtH-w/zh-cn_image_0000002628565338.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DFBE91975E3202C5D9D0E71ED0B8B377C29B8FFEC1068CE8B142D91C791179F "点击放大")

* 问题三：通过将鼠标移动至日志窗口内，点击右上角三点显示菜单选项图标，或者鼠标右键点击日志窗口顶部，选中**移动到** ，调整窗口位置，可选择**底部 右** 。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/LYBLBvpdR_CSl-XugfHuGA/zh-cn_image_0000002628405436.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2118599214BCF9A50A23DABCF7E4AFCB09BDF03B00D9B53FDF4DCE1BFEE4334 "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/Xg6nM-S5QzaAiAvUFVIexw/zh-cn_image_0000002658924643.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC12B347D86162738BBD7C75BE615C27EACA51AEE3DD076E123082C129089CCF "点击放大")

* 问题四：通过将鼠标移动至日志窗口内，点击右上角三点显示菜单选项图标，或者鼠标右键点击日志窗口顶部，点击**？帮助**，即可跳转至文档介绍。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/VKf6Z-3OQ2K5cRxWER5ozg/zh-cn_image_0000002658804707.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=8483BF3C4D0A5675854C69469E75B5323C3A188894D69C216994DEAF46D7E49D "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/fdHGr_KvTguKLvATl-SAyg/zh-cn_image_0000002628565340.png?HW-CC-KV=V1&HW-CC-Date=20261230T011923Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F64D295E809E5DF0CB526BAA157DF675FB0CB307C7FE1410209EADBABC9E604 "点击放大")

