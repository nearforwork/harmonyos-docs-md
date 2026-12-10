# Inspector双向预览

DevEco Studio提供HarmonyOS应用/元服务的UI预览界面与源代码文件间的双向预览功能，支持ets文件与预览器界面的双向预览。使用双向预览功能时，需要在预览器界面单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/4yvctn36QDekshbo_kg-8A/zh-cn_image_0000002821822895.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=62AD7B35B6027C2A633F13957EAC32F5781C89A38A30A686394C0B79FE400162)图标打开双向预览功能。
> 说明
>
> 不支持服务卡片的双向预览功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/Z_7YcCvaTw-66Ltszf4E6w/zh-cn_image_0000002821822893.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=510E589191C4084AD1A73EFB85951CDBC2B7E2A28A7CD1A48298E5FD0A259A26 "单击放大")

开启双向预览功能后，支持代码编辑器、UI界面和组件树三者之间的联动：

* 选中预览器UI界面中的组件，则组件树上对应的组件将被选中，同时代码编辑器中的布局文件中对应的代码块高亮显示。
* 选中布局文件中的代码块，则在UI界面会高亮显示，组件树上的组件节点也会呈现被选中的状态。
* 选中组件树中的组件，则对应的代码块和UI界面也会高亮显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/_LRD2rgUSZ6Yts2iPU5A_w/zh-cn_image_0000002821822891.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE58CAC959AAA4D4158BBB9829A6EF0A19C77468582664956D98B47307293205 "单击放大")

在预览界面还可以通过组件的属性面板修改属性或样式，修改后，预览器会自动同步到代码编辑器中修改源码，并实时刷新UI界面；同样的，在代码编辑器中修改源码，也会实时刷新UI界面，并更新组件树信息及组件属性。 说明
>
> * 如果组件有做数据绑定，则其属性不支持在属性面板修改。
> * 如果界面有使用动画效果或者带动画效果组件，则其属性不支持在属性面板修改。
> * 多设备预览时，不支持双向预览。

