# 查看应用组件树

开发者可以在多设备预览器中从运行模式切换至预览模式，实时查看当前应用所对应的组件树，并支持跳转至对应代码，快速分析定位UI界面存在的问题。

预览模式支持的功能包括：

* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* UI组件源码跳转，选中UI组件后点击源码跳转按钮即可跳转至源码位置。

## 使用约束

* 跳转代码需要启用源码行跳转功能，启用方法请参考[UI组件源码跳转](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector#section44774145517)。

## 操作步骤

1. 点击多设备预览器界面下方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/m9Z3kwhtQ7mUdJaJmAE3OA/zh-cn_image_0000002827190973.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=3448639A5741C890F2B4A6665E1CF8E73331CAF375708A2171CE548410BB9224)图标进入预览模式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/TmURbs_PSr6D3uYRkrJnvQ/zh-cn_image_0000002827190975.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=BAD9036B50786D4351E6CF0336FC1BEF5DF2D6BFC8B7D74BAC3922E61DD5B6A5)
2. 在预览界面中可以查看当前页面的组件树和各个属性，支持组件搜索，展开和折叠组件树。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/bzYFKYhNQ1O3OlaW30iJMQ/zh-cn_image_0000002798751046.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=31D4C502164B607FA2A4DE7BED17E3CB213C6E7E4E3242ECC37181ABDDAF90D2 "单击放大")

3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/uuS38uSjQamxX9OwAXsNpg/zh-cn_image_0000002798751048.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D096DD72255738A3AED70DB1C5B3B9E5A1D7D0ADD88FB4D8A475429F09356F6)图标，勾选**显示统计数据** ，可显示组件树节点信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/5Mootmz4RQCVJWrCba_7WA/zh-cn_image_0000002798751044.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=7154308AF0613DADFEC37766B35733C17CDDA2EEB2E3736822BDC0CF4B3C077A "单击放大")
4. 选择要进行源码跳转的UI组件，在组件属性详情面板显示源码跳转链接，点击链接即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/qMRE_rYHQj-3tnljIY1XWQ/zh-cn_image_0000002827190969.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F19A6C50217016D3BA28D333FC311F3D62784758FF3855E5B77A2AE534407B3 "单击放大")

