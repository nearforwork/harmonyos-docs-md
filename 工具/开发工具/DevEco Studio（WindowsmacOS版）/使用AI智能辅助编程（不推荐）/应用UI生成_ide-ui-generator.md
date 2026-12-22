# 应用UI生成

UI Generator用于快速生成可编译、可运行的HarmonyOS UI工程，支持基于已有UI布局文件（XML），快速生成对应的HarmonyOS UI代码，其中包含HarmonyOS基础工程、页面布局、组件及属性和资源文件等。

## 使用约束

建议使用DevEco Studio 5.0.3.700及以上版本。

## 启用插件

1. 在DevEco Studio菜单栏，点击**File > Setting** **s...** （macOS为**DevEco Studio > Preferences** **/Settings** ）**> Plugins** ，在Installed列表中找到UI Generator插件，点击**Enable** 启用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/27hxDzvJRouslqHT7rPWww/zh-cn_image_0000002810590950.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=52F635226337CA5A4D70111EB95254098776F7C2E578CADE9FEE6451A9EFBF8B)
2. 单击OK并关闭设置窗口，插件启用成功。

## 开始使用

1. 在DevEco Studio菜单栏点击**Tools > Generate Project From...**打开UI Generator工具，首次使用需要阅读并确认用户协议，确认后可继续使用。
2. 输入待配置项路径，点击**Next** 进入下一步。

   |待配置项|说明|
   |:------------------------|:------------------------------------------|
   |Installation package path|待转换的APK应用包的路径，请提供未混淆的Debug版本应用包。|
   |SDK path|等于或高于编译应用包所使用版本的SDK路径。|
   |Git Bash path|Git Bash工具存放路径。若本地已下载安装Git Bash，插件将自动获取其路径。|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/i-FDZE_oS5aLKiXEqc_q9w/zh-cn_image_0000002810590962.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=D57301D3936A363A5D40D8963A9918E6D90D9B2926FDB0548BF848E8C4A491EF)
3. 选择将要生成的XML页面（可在搜索框进行搜索），勾选后点击向右箭头将选中的XML导入至右侧。点击**Next** 开始生成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/FCbxP9uOTRK-gM8gyggcPA/zh-cn_image_0000002838710881.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5ABD11A6A854FA9F3F37DDA9C86E7BBE62F562EC12C44C0D02D8673AD40FD8A4)
4. 配置输出工程待配置项，点击**Finish** 进行生成。

   |待配置项|说明|
   |:---------------|:-----------------------------------------------------|
   |Destination Path|生成新工程的保存路径（默认生成到用户目录下UIGenerationProjects，用户可根据需要自行更改）|
   |Compatible SDK|生成的新工程所使用的SDK版本|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/LzPOJWg2T62opc0_Zouv8w/zh-cn_image_0000002810590956.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=BECC4C29629DC2AEFB518A62024DDFED1ABAE6D86463EFE8E987B08B541AC52C)
5. （可选）如果所选XML无有效根节点，需要选择根节点信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/ZbebqqW-ToSLiALvJOp6vw/zh-cn_image_0000002838710891.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B339DE9739E20FCCB66668BDB01405B090A27322265B8FFC70A7DFB2F4E16C4)

6. 点击**Finish** ，在弹窗中点击确认，打开新工程。

   生成的页面位于entry > src > main > ets > pages目录下，可以点击Previewer查看页面预览效果。不支持生成的组件、属性会以注释的形式给出，方便后续定位修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/TVrAiriBRGKi_ziYztVaLg/zh-cn_image_0000002838710887.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB23884BB29010ECFF0FB04D9F2C31EC183CA05EAE54FC66BDDE2B1754A212F7)
7. 生成的新工程内的entry > src > main > resources目录包含文本、图像、颜色资源。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/DyumxmvOSHqO7nXtU8x8PA/zh-cn_image_0000002838710877.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=A98310C8468C3B62F54172A371745C325156C918B9C69F1B69450CF96416DB5B "单击放大")

   更多操作指导，请参考视频课程：[毕方HarmonyOS UI代码生成工具](https://developer.huawei.com/consumer/cn/training/course/live/C101731322888995220)。

