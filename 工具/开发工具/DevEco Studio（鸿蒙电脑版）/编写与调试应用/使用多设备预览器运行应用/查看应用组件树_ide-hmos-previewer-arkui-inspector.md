# 查看应用组件树

开发者可以在多设备预览器中从运行模式切换至预览模式，实时查看当前应用所对应的组件树，并支持跳转至对应代码，快速分析定位UI界面存在的问题。

预览模式支持的功能包括：

* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* UI组件源码跳转，选中UI组件后点击源码跳转按钮即可跳转至源码位置。

## 约束与限制

* 跳转代码需要启用源码行跳转功能，启用方法请参考[UI组件源码跳转](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector#section44774145517)。

## 操作步骤

1. 点击多设备预览器界面下方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/tXTaapslQ2aRS1X4zC2v9A/zh-cn_image_0000002838446919.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=846D734459920B11EC7A8F0B3612CB853D191BDD9FBB3B158E55A01E1F6924BC)图标进入预览模式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/wSLGzCw5SuCuS-XbcWSvog/zh-cn_image_0000002838446921.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=A626E1C1BC67C288422C7AFBC9C924C3B09201F7C434034D7D049346C5D4DAD0)
2. 在预览界面中可以查看当前页面的组件树和各个属性，支持组件搜索，展开和折叠组件树。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/6_zPqyDxRgWU9WKZVsn0Pw/zh-cn_image_0000002838366911.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8C74593A31BB03297ED88B6BB61932E83FA596063EE38AF1633DEF132AE574B "单击放大")

3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/uT1B6eDxQLqgmruMrYoKtg/zh-cn_image_0000002810326978.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA38C81F5D9098A59B296A7836C478AA076CA0A7661657E678A633DF62FCE06E)图标，勾选**显示统计数据** ，可显示组件树节点信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/3mMupcLqSsKAZzYtlHAZUA/zh-cn_image_0000002838446923.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2DFA8772BE4A9FF923D8AA06EA72A4777611EE251D2B56D335BC693C65A554E "单击放大")
4. 选择要进行源码跳转的UI组件，在组件属性详情面板显示源码跳转链接，点击链接即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/R52-cvoMR0aGfadffoFmkA/zh-cn_image_0000002838366909.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DF473EA4FB04B187C250651889CAE8455AA2CAEE796858546EE8662A7818699 "单击放大")

