# 自定义提示词库（Prompts）配置

## 功能介绍

从DevEco Studio 6.1.0 Beta2开始，CodeGenie支持添加和管理提示词库。如果经常针对不同的文件或代码使用某个提示词向AI提问，可以将提示词添加到常用提示词库中，在需要时通过菜单栏快速触发，从而提高开发效率。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标完成登录后，可以通过如下两种方式打开Prompts配置界面：

   * 点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/Y2kE_VmKSJ66vQkchBKvAQ/zh-cn_image_0000002821743207.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=7815933051D576E40D39958F449B02EBD51DFB086B65093B4577930D10CB08A6)按钮，选择**Prompts** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/iLybT32_QU2E_cLFrbe2cw/zh-cn_image_0000002792863292.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4DED590EFD527BC624FEE1EC526E33043DE1261307E87CDF4C1D646BFDA5555)
   * 在代码编辑区右键唤醒菜单栏，点击**CodeGenie > Add New Prompts** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/Dtl8tjxOSn2VnsfWvtYNJQ/zh-cn_image_0000002821823207.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=24F448E2C025A0952F794F189C49D1A0EF4FD9DB0CBF25410ECF5D1035063F54)

2. 点击**Add Now**进入Prompts配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/KcN-11p1TWWALR1aUks-uA/zh-cn_image_0000002793023262.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4AAF807C8291E53254B4868161345004408C530D6A5ECABD3512FF255478F99)

3. 填写提示词名称、提示词内容等，点击**Save**进行保存。

   * **Title**：提示词名称，长度不超过20个字符。
   * **Prompt**：提示词的具体内容，长度不超过5000个字符。
   * **Auto-reference selected code for context**：是否自动引用所选代码作为上下文，勾选该选项后，会将选中代码和提示词一并发送给CodeGenie。
   * **Auto send prompts to AI** ：是否自动发送给CodeGenie，不勾选该选项时需手动点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/hiNkv__qQlKWcAiZOEUclA/zh-cn_image_0000002821743203.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=16DFAA1344302846505AD973B64AEA810E23EB1A27B473C94311B0E1F55C7FEB)发送。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/kuhvXha6RFKdWKDDSPbFng/zh-cn_image_0000002821743201.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D43C5F12C2CA0380D2379B11502099C4EDFF88305A8F9318248E125615E869D)

   将鼠标悬浮在自定义Prompts上，可出现编辑和删除按钮，方便开发者编辑或删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/RQYalWYpQc2F0qyrDKFElg/zh-cn_image_0000002792863294.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=08A06FCD1BD20A00B2B02351D67E4E501ECC3FFE17EC7CCCAAC5AD9E39B9A4D2)

4. 选中代码片或在编辑区空白位置右键，点击CodeGenie下的提示词（如安全检查），发送提示词后等待AI解析回复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/8CMAgoc2Q2u9ba3yHBRPAQ/zh-cn_image_0000002821743199.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDC38BF3D03CCB29C0A5FE107BD80D052CC2893D6FDA2F649A982D87F60F68CF)

