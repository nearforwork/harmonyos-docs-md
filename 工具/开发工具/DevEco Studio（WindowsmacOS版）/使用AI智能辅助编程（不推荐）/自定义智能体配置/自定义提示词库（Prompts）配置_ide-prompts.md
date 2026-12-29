# 自定义提示词库（Prompts）配置

## 功能介绍

从DevEco Studio 6.1.0 Beta2开始，CodeGenie支持添加和管理提示词库。如果经常针对不同的文件或代码使用某个提示词向AI提问，可以将提示词添加到常用提示词库中，在需要时通过菜单栏快速触发，从而提高开发效率。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标完成登录后，可以通过如下两种方式打开Prompts配置界面：

   * 点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/S-W5Rv9RRS6U03twujSaEg/zh-cn_image_0000002821743207.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6F20BAE0ADAFB3445385BD23366F39D328F5CEC9CDC6305FB9892C7C6090982)按钮，选择**Prompts** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/ffA0ERixSJW243kUwzIi7w/zh-cn_image_0000002792863292.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=700B7124965BB3C47E87D8D26ECECB4F135495384EC629A659670AF50E062DDB)
   * 在代码编辑区右键唤醒菜单栏，点击**CodeGenie > Add New Prompts** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/kQnBW9k3RVy7Wg9kNtLdww/zh-cn_image_0000002821823207.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E736E282B66649A709BC9018FBF8C295D298F7A91A5ADC129F72BAFCA4C0B81)

2. 点击**Add Now**进入Prompts配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/_hX6YlTuTJS25-eU-7dw2Q/zh-cn_image_0000002793023262.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B3C2BB61F4868447683A0AB3BD43842384EA5C31B1FF20560991A34360436AB)

3. 填写提示词名称、提示词内容等，点击**Save**进行保存。

   * **Title**：提示词名称，长度不超过20个字符。
   * **Prompt**：提示词的具体内容，长度不超过5000个字符。
   * **Auto-reference selected code for context**：是否自动引用所选代码作为上下文，勾选该选项后，会将选中代码和提示词一并发送给CodeGenie。
   * **Auto send prompts to AI** ：是否自动发送给CodeGenie，不勾选该选项时需手动点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/ptEC9R7pQWu7iILutgI2TA/zh-cn_image_0000002821743203.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D75C5486C31DF10C0F4A6AD4D5E82FAF596D3D43EA822C7582CB6AF97CE7A33)发送。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/DA2JSd7vQD64HKDcI0NTBw/zh-cn_image_0000002821743201.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=654C09F47958CA908296BD0FFE4B8E59AE1E6FD23CF7AF4B8578754A433E85D7)

   将鼠标悬浮在自定义Prompts上，可出现编辑和删除按钮，方便开发者编辑或删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/25NIKnR_SQe_UqtdMNxvRA/zh-cn_image_0000002792863294.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD8435E71CE099FE25C6021631DFE49776D02DB7D78ED2DBCEA879BEC759E0E5)

4. 选中代码片或在编辑区空白位置右键，点击CodeGenie下的提示词（如安全检查），发送提示词后等待AI解析回复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/JjVaS9wnTGWcAyNbc2UJ7A/zh-cn_image_0000002821743199.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=C96D3E14F85CFDD2B7F8D1871E47706A87DA8FA53DEEAF9B3335E5FB16B6A4D0)

