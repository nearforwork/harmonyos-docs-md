# DevEco Studio如何调整页面窗口布局

## 问题现象

* 问题一：侧边按键被删除后如何恢复？例如日志按钮。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/SNcbBfFfTCqvOXF6TTVQOw/zh-cn_image_0000002628565334.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B580EBB8CE1228F0D9B9E6FD59AB107F754C92FD457E5132C4DA99C092AE976 "点击放大")

* 问题二：日志窗口侧边功能按钮被删除后如何恢复？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/hHXeKYaFRCOO7p98l6DI6A/zh-cn_image_0000002628405432.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=64C4EDEA4FD35E79CE0D533F3C82CE9D56BB250418F6564F8B1AC5A41FF64435 "点击放大")

* 问题三：需要结合断点和日志信息进行调试，如何设置调试界面和日志输出界面同时在底部展示？
  * 调试窗口： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/n6nQJSrMSuOr2ifeUnRgAQ/zh-cn_image_0000002658924639.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C287CEB828D88BBF6825A9E867FFBA4BB8D514CB4C2ECAC1EE1AE3A88336BE4 "点击放大")

  * 日志窗口： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/YZgdCKg_QBupqyn9vFUoZA/zh-cn_image_0000002658804703.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=388FABA7BA8806D687B20E5E554210DC294DF214CCD0AACD7F592E20B0E608C2 "点击放大")

* 问题四：日志窗口中按键分别对应什么能力？ ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/DBwUpA0zR5CwFENUAI6jTg/zh-cn_image_0000002628565336.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9F65101F83A8952528B1D064B5064675EB847A123B565D6A120665AE031CC94)

## 背景知识

[DevEco Studio集成开发环境](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-tools-overview#section268251193716)：HUAWEI DevEco Studio（获取工具请单击链接下载，以下简称DevEco Studio）是基于IntelliJ IDEA Community开源版本打造，面向HarmonyOS应用/元服务开发场景的一站式集成开发环境。提供AI辅助编程、编译构建、UI实时预览、代码调试、性能调优、模拟器等功能，帮助你高效开发HarmonyOS应用/元服务。

## 解决方案

* 问题一：通过**视图** -**工具窗口** -**日志** 或者**Ctrl+Alt+5** 重新打开日志窗口。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/HDx7ZaQ5RHmexM0jbdbUrw/zh-cn_image_0000002628405434.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=354D1B79417C9B5B5B6F13831BF69B38BEF952D20092E3A3953351513782D67F "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/q2tMSaNMQeK8QfYixyH5Sw/zh-cn_image_0000002658924641.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E97E52574DA45B9DCC7DAB1779F603D5406F346FF96297241B15974751654BC "点击放大")

* 问题二：通过将鼠标移动至日志窗口内，点击右上角三点显示菜单选项图标，或者鼠标右键点击日志窗口顶部，选中**显示工具栏** 。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/jUIljK9EQNChD_LlRDQ98A/zh-cn_image_0000002658804705.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6773AE180D3C610A1BB73D4FFC9F5B7445D0CD86DA4A3C968EFCC83289EE8D6 "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/9B_p9l83Rc2OxILEuVtH-w/zh-cn_image_0000002628565338.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC243365FADB81DA638637C31FDF0F112303B58B60CF043E3D644B0D13F27BA7 "点击放大")

* 问题三：通过将鼠标移动至日志窗口内，点击右上角三点显示菜单选项图标，或者鼠标右键点击日志窗口顶部，选中**移动到** ，调整窗口位置，可选择**底部 右** 。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/LYBLBvpdR_CSl-XugfHuGA/zh-cn_image_0000002628405436.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=19B402D59513D8E7153B8F5384D5F1924A80824F440776C96AFC65768806423F "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/Xg6nM-S5QzaAiAvUFVIexw/zh-cn_image_0000002658924643.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=C65C8B92BC44610E3EE60D7EEF8B9969F59662422C2DEC4C45CF2D7E25DBABDF "点击放大")

* 问题四：通过将鼠标移动至日志窗口内，点击右上角三点显示菜单选项图标，或者鼠标右键点击日志窗口顶部，点击**？帮助**，即可跳转至文档介绍。
  * 操作： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/VKf6Z-3OQ2K5cRxWER5ozg/zh-cn_image_0000002658804707.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=6186D8D4E0614A008BAD063755A3E8BF51B8DACEABFEF22E8039D5C085A43C38 "点击放大")

  * 效果： ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/fdHGr_KvTguKLvATl-SAyg/zh-cn_image_0000002628565340.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=23BF674827C3AA7DDEE2B2E760090C7AFAF5E33DEE17176F9C63BD3B794F2916 "点击放大")

