# 查看应用组件树

开发者可以在多设备预览器中从运行模式切换至预览模式，实时查看当前应用所对应的组件树，并支持跳转至对应代码，快速分析定位UI界面存在的问题。

预览模式支持的功能包括：

* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* UI组件源码跳转，选中UI组件后点击源码跳转按钮即可跳转至源码位置。

## 使用约束

* 跳转代码需要启用源码行跳转功能，启用方法请参考[UI组件源码跳转](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector#section44774145517)。

## 操作步骤

1. 点击多设备预览器界面下方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/Y4FP7hMiRDOFppHuBcThqQ/zh-cn_image_0000002827190973.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C52169C488D1DBAA2F5BA874015604C4EE59EC015DF2932A74456E54AC6DD89)图标进入预览模式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/1e9dNgf1Q3WW4eP0sLrK8A/zh-cn_image_0000002827190975.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=4368A3F9BDCB0DD035CA96002A10378A61DF88757FC63B2C4C672E2C4186F069)
2. 在预览界面中可以查看当前页面的组件树和各个属性，支持组件搜索，展开和折叠组件树。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/q-Y4E0UuSj2NZdnFmCVqEg/zh-cn_image_0000002798751046.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BB460DE8A81E49D9230B1342AA657B8FEBFAEBB590BEF107A3547A4325E11A6 "单击放大")

3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/xPMTgZ_0Sa-KUBhvTAfyOw/zh-cn_image_0000002798751048.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFD633479829F7B7092BA75724E5DA6107885379EC9DEC3E1D5E49E15954ECB5)图标，勾选**显示统计数据** ，可显示组件树节点信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/UV5ISELlRmubiGXNNVMtHA/zh-cn_image_0000002798751044.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E3B2DE24E10944B3B59FB232B999EEEF04A74E5CB204AEC04D4397A8FBA6ED1 "单击放大")
4. 选择要进行源码跳转的UI组件，在组件属性详情面板显示源码跳转链接，点击链接即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/ZNhs0U7VTAC6SylbtzB6CQ/zh-cn_image_0000002827190969.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C8AFC6CE9500BE1A4AEFCB2F6CA9659810D0807E92C8FF490ADF87F2B3D2CC0 "单击放大")

