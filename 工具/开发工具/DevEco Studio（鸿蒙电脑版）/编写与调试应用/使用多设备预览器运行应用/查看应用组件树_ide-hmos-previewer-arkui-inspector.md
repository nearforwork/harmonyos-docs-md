# 查看应用组件树

开发者可以在多设备预览器中从运行模式切换至预览模式，实时查看当前应用所对应的组件树，并支持跳转至对应代码，快速分析定位UI界面存在的问题。

预览模式支持的功能包括：

* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* UI组件源码跳转，选中UI组件后点击源码跳转按钮即可跳转至源码位置。

## 约束与限制

* 跳转代码需要启用源码行跳转功能，启用方法请参考[UI组件源码跳转](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector#section44774145517)。

## 操作步骤

1. 点击多设备预览器界面下方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/Tmwy83UDQiOVenSAVUukcQ/zh-cn_image_0000002838446919.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=19E6589B18EA760F7083C2A8709AC21F9F81B114644CD9710E8D49FBB34AD01B)图标进入预览模式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/RTxSeryUSIqjQ1alJStP1w/zh-cn_image_0000002838446921.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DB90616CA24D886D6DBD403DE78646012DC1CEECC79E1672550DB9D255F8996)
2. 在预览界面中可以查看当前页面的组件树和各个属性，支持组件搜索，展开和折叠组件树。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/V6QWTKY3Qe65gyTQzDGfhA/zh-cn_image_0000002838366911.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9C1E0B60E1854A752A39D2444ACB90C9ED4214538384DD354B89DA38CD76212 "单击放大")

3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/s5YruUfMQIyVCy5gUOs9Ww/zh-cn_image_0000002810326978.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=D67DD42FBBB8C44EE1BCC0C3E1FFB9F7255FC90EA90B40983197D32C7DD2B86A)图标，勾选**显示统计数据** ，可显示组件树节点信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/s7AT6ZqqSreQHLj1flP5sg/zh-cn_image_0000002838446923.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0D934B10175D2CF2CBED40CFF16B8761C6487911BD758A734745C0A9493E6A3 "单击放大")
4. 选择要进行源码跳转的UI组件，在组件属性详情面板显示源码跳转链接，点击链接即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/3QaVhRbOQri2rTlK6brIpA/zh-cn_image_0000002838366909.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D80FC82022FECF17C9B1021BF415DE5C97CB77BED8A2CA00D12D29D45DFE4C5 "单击放大")

