# 自定义提示词库（Prompts）配置

## 功能介绍

从DevEco Studio 6.1.0 Beta2开始，CodeGenie支持添加和管理提示词库。如果经常针对不同的文件或代码使用某个提示词向AI提问，可以将提示词添加到常用提示词库中，在需要时通过菜单栏快速触发，从而提高开发效率。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标完成登录后，可以通过如下两种方式打开Prompts配置界面：

   * 点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/1kSwHNJKTEeYoVFop9fQ1Q/zh-cn_image_0000002821743207.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D8FDD9AEFDB2AFBC27C9E9AA71F2334F6A4863F2D10B5DD23CFA41EB323669C)按钮，选择**Prompts** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/J6eJKBmhT5ios--7qLnlSQ/zh-cn_image_0000002792863292.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=51E215B2366745EF784920057985708DCD155FF2D61704FFE19E2554853D63C2)
   * 在代码编辑区右键唤醒菜单栏，点击**CodeGenie > Add New Prompts** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/6qItk-zaSWOQnjABm9hCIQ/zh-cn_image_0000002821823207.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AA4214A58E94EB093FB2CEC1E7C62E34741373C26F3553C021AB73B8BC9AC93)

2. 点击**Add Now**进入Prompts配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/r0TgZQFISB6L10ZExGWFxA/zh-cn_image_0000002793023262.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=50EE711AC69873D29F0EFF764C8799758D203B55D95479E7320A0E3A98C10D77)

3. 填写提示词名称、提示词内容等，点击**Save**进行保存。

   * **Title**：提示词名称，长度不超过20个字符。
   * **Prompt**：提示词的具体内容，长度不超过5000个字符。
   * **Auto-reference selected code for context**：是否自动引用所选代码作为上下文，勾选该选项后，会将选中代码和提示词一并发送给CodeGenie。
   * **Auto send prompts to AI** ：是否自动发送给CodeGenie，不勾选该选项时需手动点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/---Jdv9tRnu-aMNQpjrleQ/zh-cn_image_0000002821743203.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=B007D9033DDAA109A6A35C6ED012335C47A7E002A934EFB5B5BC3D5F2EE04340)发送。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/ADPLC-vBRtCKWYYSpTrEvQ/zh-cn_image_0000002821743201.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=A67A7547CBF94392C3D33E593495CD73A5576DD3358418BAD8BD378DE1B8BEAB)

   将鼠标悬浮在自定义Prompts上，可出现编辑和删除按钮，方便开发者编辑或删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/QdKfCzSvR-ehF3khnrOrwA/zh-cn_image_0000002792863294.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B20749ACD52278F5400D54798128DBBD9FA1054F2273BD213037657C2B3F618)

4. 选中代码片或在编辑区空白位置右键，点击CodeGenie下的提示词（如安全检查），发送提示词后等待AI解析回复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/qFoHWVTaQNW5Q87FWQAHKA/zh-cn_image_0000002821743199.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6B409CEA301FC9FB919E6156F0F7A0585C5137FE4FC53FC058230714D172EA3)

