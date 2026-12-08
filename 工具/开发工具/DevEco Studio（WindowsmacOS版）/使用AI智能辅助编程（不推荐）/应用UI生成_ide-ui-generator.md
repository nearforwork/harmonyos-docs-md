# 应用UI生成

UI Generator用于快速生成可编译、可运行的HarmonyOS UI工程，支持基于已有UI布局文件（XML），快速生成对应的HarmonyOS UI代码，其中包含HarmonyOS基础工程、页面布局、组件及属性和资源文件等。

## 使用约束

建议使用DevEco Studio 5.0.3.700及以上版本。

## 启用插件

1. 在DevEco Studio菜单栏，点击**File > Setting** **s...** （macOS为**DevEco Studio > Preferences** **/Settings** ）**> Plugins** ，在Installed列表中找到UI Generator插件，点击**Enable** 启用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/xGVUGdTGTYKoQC6QB4KaDw/zh-cn_image_0000002793023884.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=88AA5A5EB17A53FC5A471791C312C54DF21CEF2AD5950B021398869F916A4E11)
2. 单击OK并关闭设置窗口，插件启用成功。

## 开始使用

1. 在DevEco Studio菜单栏点击**Tools > Generate Project From...**打开UI Generator工具，首次使用需要阅读并确认用户协议，确认后可继续使用。
2. 输入待配置项路径，点击**Next** 进入下一步。

   |待配置项|说明|
   |:------------------------|:------------------------------------------|
   |Installation package path|待转换的APK应用包的路径，请提供未混淆的Debug版本应用包。|
   |SDK path|等于或高于编译应用包所使用版本的SDK路径。|
   |Git Bash path|Git Bash工具存放路径。若本地已下载安装Git Bash，插件将自动获取其路径。|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/iCGnAdjOS8GMVbOkogRaFA/zh-cn_image_0000002821823833.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=9ED84EC601E41AB2CEC88612923127F41D42B453E279902608859EC629AC8189)
3. 选择将要生成的XML页面（可在搜索框进行搜索），勾选后点击向右箭头将选中的XML导入至右侧。点击**Next** 开始生成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/cwcqkhuxT4ikZRxwEPORYA/zh-cn_image_0000002793023880.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E63BB27E18C37CB581EE2F24060DA074EE936757B546C7A62629661C35661F94)
4. 配置输出工程待配置项，点击**Finish** 进行生成。

   |待配置项|说明|
   |:---------------|:-----------------------------------------------------|
   |Destination Path|生成新工程的保存路径（默认生成到用户目录下UIGenerationProjects，用户可根据需要自行更改）|
   |Compatible SDK|生成的新工程所使用的SDK版本|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/YCwjIMjkTrq5_5-taX41pA/zh-cn_image_0000002792863924.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCDD0946D769198F61B6906D905EC127E0430940D402AA354246976B3C4D9E8B)
5. （可选）如果所选XML无有效根节点，需要选择根节点信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/h7DQb1muRPmnFYrBzqxUWA/zh-cn_image_0000002821743827.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=156D2F2AF749095ED84E36698AB0ADB231D841AB646BAA21C1261C4170942927)

6. 点击**Finish** ，在弹窗中点击确认，打开新工程。

   生成的页面位于entry > src > main > ets > pages目录下，可以点击Previewer查看页面预览效果。不支持生成的组件、属性会以注释的形式给出，方便后续定位修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/so0hxtp-TaKVi8I6kKMkng/zh-cn_image_0000002821823835.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B63B3268E2BD62F0909E89C17BAA80958F16F0138633D3487561C2A818CFB11)
7. 生成的新工程内的entry > src > main > resources目录包含文本、图像、颜色资源。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/7So1S0GqSeazn-UFCjADsw/zh-cn_image_0000002793023882.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F1024161FD77DB13C04D6B96017D819DD43F234EA32D79434579D5D82C003DC "单击放大")

   更多操作指导，请参考视频课程：[毕方HarmonyOS UI代码生成工具](https://developer.huawei.com/consumer/cn/training/course/live/C101731322888995220)。

