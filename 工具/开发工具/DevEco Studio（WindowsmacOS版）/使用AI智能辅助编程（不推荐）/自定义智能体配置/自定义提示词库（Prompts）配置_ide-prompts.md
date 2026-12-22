# 自定义提示词库（Prompts）配置

## 功能介绍

从DevEco Studio 6.1.0 Beta2开始，CodeGenie支持添加和管理提示词库。如果经常针对不同的文件或代码使用某个提示词向AI提问，可以将提示词添加到常用提示词库中，在需要时通过菜单栏快速触发，从而提高开发效率。

## 操作步骤

1. 点击页面右侧菜单栏CodeGenie图标完成登录后，可以通过如下两种方式打开Prompts配置界面：

   * 点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/OQyjKay7QWmBTbwbzy_ASw/zh-cn_image_0000002810591186.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=24F271F1FB3EB598FDF3EFAE837510DF14250ABB5498CE50A988638E697CABFB)按钮，选择**Prompts** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/84mrONEVRi2REXiWWCFi7g/zh-cn_image_0000002838591103.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A45922D062B6532675CB24ABDFEEE1C8FA8E4EAEFF8958D08F2190A4A6CFC78)
   * 在代码编辑区右键唤醒菜单栏，点击**CodeGenie > Add New Prompts** 。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/KyS33WgdRTGfhv82vnRiTw/zh-cn_image_0000002838711115.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A72D322F566BB928ED8F051AA99BFBC1098F25A496EABB8C10D8970015B1860)

2. 点击**Add Now**进入Prompts配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/WNyPzcI-QF6VDfu1KiX_xA/zh-cn_image_0000002838711113.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC87130759F596FDF63B2A3B1FBC652CFFB03F62AE18D1A77A66DADED8499741)

3. 填写提示词名称、提示词内容等，点击**Save**进行保存。

   * **Title**：提示词名称，长度不超过20个字符。
   * **Prompt**：提示词的具体内容，长度不超过5000个字符。
   * **Auto-reference selected code for context**：是否自动引用所选代码作为上下文，勾选该选项后，会将选中代码和提示词一并发送给CodeGenie。
   * **Auto send prompts to AI** ：是否自动发送给CodeGenie，不勾选该选项时需手动点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/QApyoZFgTwWADlwxiO5LPg/zh-cn_image_0000002838591099.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=D741954B67756E78D13B177F3F8C37BD1F4E801E486C23ABD7D692F76E19701E)发送。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/95C6waFoQAWF8SC3swe1Ag/zh-cn_image_0000002810431186.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5910DB21EE34F3D77D0B0FA9DCD0DCFF3C955EA3582CCC85FB0248B08E38D98)

   将鼠标悬浮在自定义Prompts上，可出现编辑和删除按钮，方便开发者编辑或删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/3PJ5_pxkS9i3bhRsPJoIsg/zh-cn_image_0000002810431188.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3E37C8BDDD66C0A64ECF73B3D07344A7A36E4FCFED0526995BE5FD14B31B451)

4. 选中代码片或在编辑区空白位置右键，点击CodeGenie下的提示词（如安全检查），发送提示词后等待AI解析回复。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/8Z9TnpCtR_eeHmRnLQlQmg/zh-cn_image_0000002810591184.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=524A1621F4F81136D7462A0CE25ABDDDD38DAF77A62746C109F4F325B889E7C6)

