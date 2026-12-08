# Inspector双向预览

DevEco Studio提供HarmonyOS应用/元服务的UI预览界面与源代码文件间的双向预览功能，支持ets文件与预览器界面的双向预览。使用双向预览功能时，需要在预览器界面单击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/JSdCEl55QLiLJbzJBWs7Yg/zh-cn_image_0000002821822895.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=61CA9D1F38FFF12315C62D4FC630C9E7FA74379779C0B1B670AFFB60D7201F08)图标打开双向预览功能。
> 说明
>
> 不支持服务卡片的双向预览功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/CaxUqUQYSfGGunAJkvrN8Q/zh-cn_image_0000002821822893.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1DF7BBB6208D0413F60460E697E331AAA7AFB217EE8ED6106537378593C651D "单击放大")

开启双向预览功能后，支持代码编辑器、UI界面和组件树三者之间的联动：

* 选中预览器UI界面中的组件，则组件树上对应的组件将被选中，同时代码编辑器中的布局文件中对应的代码块高亮显示。
* 选中布局文件中的代码块，则在UI界面会高亮显示，组件树上的组件节点也会呈现被选中的状态。
* 选中组件树中的组件，则对应的代码块和UI界面也会高亮显示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/IsEh-RfUQsq0fNcivJm5qA/zh-cn_image_0000002821822891.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=09F4250D9186D24E53DD5C59F5374B6783752156FBC47AFBF80D9EF7FB04560A "单击放大")

在预览界面还可以通过组件的属性面板修改属性或样式，修改后，预览器会自动同步到代码编辑器中修改源码，并实时刷新UI界面；同样的，在代码编辑器中修改源码，也会实时刷新UI界面，并更新组件树信息及组件属性。 说明
>
> * 如果组件有做数据绑定，则其属性不支持在属性面板修改。
> * 如果界面有使用动画效果或者带动画效果组件，则其属性不支持在属性面板修改。
> * 多设备预览时，不支持双向预览。

