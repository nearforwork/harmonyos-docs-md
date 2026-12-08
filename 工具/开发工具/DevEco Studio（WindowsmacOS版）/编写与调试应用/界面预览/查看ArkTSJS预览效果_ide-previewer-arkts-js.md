# 查看ArkTS/JS预览效果

预览器支持ArkTS/JS应用/元服务"实时预览"和"动态预览"。
> 说明
>
> * 预览支持Phone、Tablet、2in1、Car、Wearable、TV设备的ArkTS工程，支持Lite Wearable和Wearable设备的JS工程。
> * 预览器功能依赖于电脑显卡的OpenGL版本，OpenGL版本要求为3.2及以上。
> * 预览时将不会运行Ability生命周期。
> * 从DevEco Studio 6.0.0 Beta3版本开始，HAP/HSP引用HSP时支持预览，HAR模块引用HSP不支持预览，请直接在HSP内预览或为该HSP[设置Mock实现](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-previewer-mock)。
> * 预览场景下，不支持通过相对路径及绝对路径的方式访问resources目录下的文件。
> * 预览不支持组件拖拽。
> * 部分API不支持预览，如Ability、App、MultiMedia等模块。
> * Richtext、Web、Video、XComponent组件不支持预览。
> * 不支持调用C++库的预览。
> * HAR在被应用/元服务使用时真机效果有区别，真机上实际效果应用不显示menubar，元服务显示menubar，但预览器都以不显示menubar为准。若开发HAR模块，请注意被元服务使用时预览器效果与真机效果的不同。

* **实时预览** ：在开发界面UI代码过程中，如果添加或删除了UI组件，您只需**Ctrl+S** 进行保存，然后预览器就会立即刷新预览结果。如果修改了组件的属性，则预览器会实时（亚秒级）刷新预览结果，达到极速预览的效果（当前版本极速预览仅支持ArkTS组件。支持部分数据绑定场景，如@State装饰的变量）。实时预览默认开启，如果不需要实时预览，请单击预览器右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/Y7hk87n1QE6fOhZ2nGRlUg/zh-cn_image_0000002821742751.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=77A6314277F1B1167EE965CB1C9412542C35F91B709F363C78DBE7DF54047604)按钮，关闭实时预览功能。 说明
  >
  > 开发者修改resources/base/profile目录下的配置文件（如main_pages.json/form_config.json），不支持触发实时预览，开发者需要点击重新加载![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Hfe-snhLRXmDWHDyJ0yQ3w/zh-cn_image_0000002821822751.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6582A389E195423B97BFA20CDB73D688E7C844F81C848A8720EB88F12A7567F)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/xEKt27qDTEC_fu-OqmLfwg/zh-cn_image_0000002821742747.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4E7BE917839773E5EAC63EA250E5A8DB1CF119C92B1BAD2CC13FBF5B18A5E53 "单击放大")
* **动态预览** ：在预览器界面，可以在预览器中操作应用/元服务的界面交互动作，如单击、跳转、滑动等，与应用/元服务运行在真机设备上的界面交互体验一致。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/u4eZBvjoSDS8Qu4A-2Ow9Q/zh-cn_image_0000002792862850.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFFE496420EF2B58FC02B9CF6468736A75D70B728C94FBCCB2CC03E157381DA2 "单击放大")

以ArkTS为例，使用预览器的方法如下：

1. 创建或打开一个ArkTS应用/元服务工程。本示例以打开一个本地ArkTS Demo工程为例。
2. 在工程目录下，打开任意一个.ets文件（JS工程请打开.hml/.css/.js页面）。
3. 可以通过如下任意一种方式打开预览器，启动预览。

   * 通过菜单栏，单击**View > Tool Windows > Previewer**打开预览器。
   * 在编辑窗口右上角的侧边工具栏，单击**Previewer**，打开预览器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/CNOvItddTW66Rq5_rUoYgg/zh-cn_image_0000002793022808.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=C880C9F2EB9104F67CA42919248F53D533A45DE99BD342D1DA31080A37C76F05 "单击放大")

4. 点击按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/rve0Zr5JRBmxJ3k9eS90iQ/zh-cn_image_0000002821822757.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CE049D2309A5F981F9553F2020DFBD3179552A81E35CAC1EDC7D05FD9E4D1D0)，停止预览。

