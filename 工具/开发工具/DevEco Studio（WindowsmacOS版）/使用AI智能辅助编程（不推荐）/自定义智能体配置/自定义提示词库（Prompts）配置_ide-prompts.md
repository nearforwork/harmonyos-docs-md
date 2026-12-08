# 自定义提示词库（Prompts）配置

## 功能介绍

从DevEco Studio 6.1.0 Beta2开始，CodeGenie支持添加和管理提示词库。如果经常针对不同的文件或代码使用某个提示词向AI提问，可以将提示词添加到常用提示词库中，在需要时通过菜单栏快速触发，从而提高开发效率。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标完成登录后，可以通过如下两种方式打开Prompts配置界面：

   * 点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/V-JZplS8Rgew3bg5XIr2-g/zh-cn_image_0000002821743207.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A2BEAD5BE7F16B8A1857A40B440557EB8CF3B9ABC0EED4E305B7B2BD78EA2DF)按钮，选择**Prompts** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/GrG-lP_rRzmwOwchmUmmfw/zh-cn_image_0000002792863292.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9EE0D54A176E5712C151B300C001F48087F1E86C32A9E5DECCE64494276E5AF)
   * 在代码编辑区右键唤醒菜单栏，点击**CodeGenie > Add New Prompts** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/Z8OgKc8-RcWyK7R2rBTubg/zh-cn_image_0000002821823207.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=E76AEF014C174CD0BF94DA4AB9F0E9A00A0D1DBA0F3F6CF888D55FD1AFADC2B0)

2. 点击**Add Now**进入Prompts配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/dGjBan41T-urMK04Wo5Cgw/zh-cn_image_0000002793023262.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B4D7CA767743CAABA2DF92AE14DF7F66F272E99DA0C566AF74FC21331BA316A)

3. 填写提示词名称、提示词内容等，点击**Save**进行保存。

   * **Title**：提示词名称，长度不超过20个字符。
   * **Prompt**：提示词的具体内容，长度不超过5000个字符。
   * **Auto-reference selected code for context**：是否自动引用所选代码作为上下文，勾选该选项后，会将选中代码和提示词一并发送给CodeGenie。
   * **Auto send prompts to AI** ：是否自动发送给CodeGenie，不勾选该选项时需手动点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/Xk-5QNe5Q1S_CMmhKuHosQ/zh-cn_image_0000002821743203.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EDA12B4C8B6642111CA5D2B94E78301253BCD8B21E7E6B5CF857CB9A806AA82)发送。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/ZIzuTz5xTVCvVzngWKsLuw/zh-cn_image_0000002821743201.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A4504E33DDF871A43DEEFC1EDD7AD1966519FC1C66BC754E91578AE50F1AA55)

   将鼠标悬浮在自定义Prompts上，可出现编辑和删除按钮，方便开发者编辑或删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/RBxNtomeSeaF9nqF37kPaQ/zh-cn_image_0000002792863294.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=C323842249A34AAAC40240C82A789848724659F312ECA7A47CCC815D4DFEC525)

4. 选中代码片或在编辑区空白位置右键，点击CodeGenie下的提示词（如安全检查），发送提示词后等待AI解析回复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/mHPBlnMuSpWNOlPCVKAxTg/zh-cn_image_0000002821743199.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C1ECCC8A70A8EC3D7C3E441DEAFBF252D700BC60905502ACBA1B000A381242A)

