# 查看应用组件树

开发者可以在多设备预览器中从运行模式切换至预览模式，实时查看当前应用所对应的组件树，并支持跳转至对应代码，快速分析定位UI界面存在的问题。

预览模式支持的功能包括：

* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* UI组件源码跳转，选中UI组件后点击源码跳转按钮即可跳转至源码位置。

## 使用约束

* 跳转代码需要启用源码行跳转功能，启用方法请参考[UI组件源码跳转](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector#section44774145517)。

## 操作步骤

1. 点击多设备预览器界面下方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/TW-SlQywT7mnPvFPEWHQuQ/zh-cn_image_0000002791840982.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3F53AAA940E937142D51D48F5D249C56D1E1DB0086E436B341BABA401006FA8)图标进入预览模式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/0nGcFC74S3uRrs2H9KzI_g/zh-cn_image_0000002792000952.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E218461B1214B5A73BFCCC68B42D0E73893444361A821CD959961CA9CA93A71)
2. 在预览界面中可以查看当前页面的组件树和各个属性，支持组件搜索，展开和折叠组件树。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/0M--Up0nQGGkSLTpXlMIIA/zh-cn_image_0000002820680917.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=163AC41C09B82245B0DB34F96321ACEE8F32878A9AC9E64B855EAA512C55DA00 "点击放大")

3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/RFT8ABqdSrOxkJ3xkH7LBw/zh-cn_image_0000002791840986.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=40B238EA3440D73C5083C3A1F332530D95E4F00EDDD3ADD56D9CEB51F74AA539)图标，勾选**显示统计数据** ，可显示组件树节点信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/HaumKJLwSt-8aYb1eIHtGA/zh-cn_image_0000002820720921.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A3128EAFBCDC6729F35523B59BB57F9B60229D31F51D8C119285D58859184FB "点击放大")
4. 选择要进行源码跳转的UI组件，在组件属性详情面板显示源码跳转链接，点击链接即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/GofWhssAT9ePqZgYpdgWaQ/zh-cn_image_0000002820720919.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ED94FDC7AFA9BD0E1D5BB7B39516BD9AB5844579E27A22D24C3F18E11B4123A "点击放大")

