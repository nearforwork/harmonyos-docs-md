# 应用UI生成

UI Generator用于快速生成可编译、可运行的HarmonyOS UI工程，支持基于已有UI布局文件（XML），快速生成对应的HarmonyOS UI代码，其中包含HarmonyOS基础工程、页面布局、组件及属性和资源文件等。

## 使用约束

建议使用DevEco Studio 5.0.3.700及以上版本。

## 启用插件

1. 在DevEco Studio菜单栏，点击**File > Setting** **s...** （macOS为**DevEco Studio > Preferences** **/Settings** ）**> Plugins** ，在Installed列表中找到UI Generator插件，点击**Enable** 启用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/0EPA_4RgSraBMqE9VDlTbQ/zh-cn_image_0000002793023884.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=91D92156157EE6E2520B7EC1A757C280C6D40B03DD6C01280460A604B3F4CB4E)
2. 单击OK并关闭设置窗口，插件启用成功。

## 开始使用

1. 在DevEco Studio菜单栏点击**Tools > Generate Project From...**打开UI Generator工具，首次使用需要阅读并确认用户协议，确认后可继续使用。
2. 输入待配置项路径，点击**Next** 进入下一步。

   |待配置项|说明|
   |:------------------------|:------------------------------------------|
   |Installation package path|待转换的APK应用包的路径，请提供未混淆的Debug版本应用包。|
   |SDK path|等于或高于编译应用包所使用版本的SDK路径。|
   |Git Bash path|Git Bash工具存放路径。若本地已下载安装Git Bash，插件将自动获取其路径。|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/vRBSxV9PSnqXevacpz3DzQ/zh-cn_image_0000002821823833.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=C09436FACB49BBB472A7475A1789DCD2F5D046B620ED78EED62421721789E19E)
3. 选择将要生成的XML页面（可在搜索框进行搜索），勾选后点击向右箭头将选中的XML导入至右侧。点击**Next** 开始生成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/Xp1e5bXMTZWM9mGUDNVwjQ/zh-cn_image_0000002793023880.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=823529AE4AF55E0CBFCA5FB33A19AA0143E6FA84B379F8E0B0B88CE065BEC58E)
4. 配置输出工程待配置项，点击**Finish** 进行生成。

   |待配置项|说明|
   |:---------------|:-----------------------------------------------------|
   |Destination Path|生成新工程的保存路径（默认生成到用户目录下UIGenerationProjects，用户可根据需要自行更改）|
   |Compatible SDK|生成的新工程所使用的SDK版本|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/ENxRVtGcSx-KoT-JvmL8gg/zh-cn_image_0000002792863924.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=670350AC86B45D770AC8DEA73EA29511B4076C8A0539C0C49ADD86E5D07839EF)
5. （可选）如果所选XML无有效根节点，需要选择根节点信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/XJS2gnLWQBWxl_aPA9N9Qg/zh-cn_image_0000002821743827.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D8C271F2648D5B5F755DD7C43B0ED90EEE57D808234804938B5D1273709E3EA)

6. 点击**Finish** ，在弹窗中点击确认，打开新工程。

   生成的页面位于entry > src > main > ets > pages目录下，可以点击Previewer查看页面预览效果。不支持生成的组件、属性会以注释的形式给出，方便后续定位修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/eOXO50HcQMapN74DHxIh0w/zh-cn_image_0000002821823835.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED9C7D07682663DC1588A06DCB18C2F27AA2B07E105B3F5D24AFE7602B5E82CA)
7. 生成的新工程内的entry > src > main > resources目录包含文本、图像、颜色资源。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/RxLGbNVCSk20qP0PV557Zw/zh-cn_image_0000002793023882.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=7868104B8F7CFAD0964FEC88DCA94EECFBC914E2F9F05C23F639EB0FD1C5EDFE "单击放大")

   更多操作指导，请参考视频课程：[毕方HarmonyOS UI代码生成工具](https://developer.huawei.com/consumer/cn/training/course/live/C101731322888995220)。

