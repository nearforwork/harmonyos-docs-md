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

* **实时预览** ：在开发界面UI代码过程中，如果添加或删除了UI组件，您只需**Ctrl+S** 进行保存，然后预览器就会立即刷新预览结果。如果修改了组件的属性，则预览器会实时（亚秒级）刷新预览结果，达到极速预览的效果（当前版本极速预览仅支持ArkTS组件。支持部分数据绑定场景，如@State装饰的变量）。实时预览默认开启，如果不需要实时预览，请单击预览器右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/3zJkRB23QQaXWtFpg-ouqQ/zh-cn_image_0000002821742751.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=E19231991B4B93FDDA3B73D587260007E0AE109AC2DD6F85118D679E446E9229)按钮，关闭实时预览功能。 说明
  >
  > 开发者修改resources/base/profile目录下的配置文件（如main_pages.json/form_config.json），不支持触发实时预览，开发者需要点击重新加载![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/_Zfb_u8LTVyVR6S1LZmnsw/zh-cn_image_0000002821822751.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D9F76FBD860F8B438E165F943ED3E6733A7C94FB9B26A3FADA612E6A53F143D)。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/Fq7XieR5S56zo9vRFw3ExQ/zh-cn_image_0000002821742747.gif?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E661A3A971134337403DED41DF0D2B9B14F9C5575EE799348C27E2B4C8E500C "单击放大")
* **动态预览** ：在预览器界面，可以在预览器中操作应用/元服务的界面交互动作，如单击、跳转、滑动等，与应用/元服务运行在真机设备上的界面交互体验一致。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/DbYT-vJKQjq3sCKMYKCSWQ/zh-cn_image_0000002792862850.gif?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FFB42D5D38AA61888699BFD41458C8DF540B997A549B016D43F9CA136BC0106 "单击放大")

以ArkTS为例，使用预览器的方法如下：

1. 创建或打开一个ArkTS应用/元服务工程。本示例以打开一个本地ArkTS Demo工程为例。
2. 在工程目录下，打开任意一个.ets文件（JS工程请打开.hml/.css/.js页面）。
3. 可以通过如下任意一种方式打开预览器，启动预览。

   * 通过菜单栏，单击**View > Tool Windows > Previewer**打开预览器。
   * 在编辑窗口右上角的侧边工具栏，单击**Previewer**，打开预览器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/xhqOhgs-Q0Orkqh2Hcsxwg/zh-cn_image_0000002793022808.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=41E9F3B5C5E18CB72B7DD62DF32CD47767C752C60C972636C4D1445C589EA2D1 "单击放大")

4. 点击按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/WdmRFHOdToWos5Xn-djbpg/zh-cn_image_0000002821822757.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=35383059528ACB877AAC015EE5DCA7DBABCD705552616D3E2E32BE3FF74B329C)，停止预览。

