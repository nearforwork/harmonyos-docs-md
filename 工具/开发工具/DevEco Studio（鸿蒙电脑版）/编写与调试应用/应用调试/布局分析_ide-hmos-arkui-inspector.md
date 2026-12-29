# 布局分析

开发者可以使用ArkUI 界面检查器，在鸿蒙电脑DevEco Studio上查看应用在真机上的UI显示效果，并通过查看多次操作后的界面状态，快速分析定位UI界面存在的问题。

ArkUI 检查器支持的功能包括：

* [查看设备上应用的UI显示效果](#section754645394618)。
* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* [UI组件源码跳转](#section44774145517)，选中UI组件后点击源码跳转按钮即可跳转至源码位置。
* [查看当前页面上所有组件显示区域](#section141101548183310)。
* 在组件树上选择自定义组件，属性列表显示当前组件配置的[状态变量信息以及影响组件](#section1267731618213)。

## 使用场景

针对界面较复杂的应用：

* 通过组件树查看组件的父子关系，检查是否存在冗余组件。
* 针对应用在真机上运行出现UI界面显示异常，尤其经过多次界面复杂操作后产生的界面错误以及后台逻辑错误，进行问题分析定位。

## 约束与限制

* 已连接设备并运行应用或启动调试。
* 仅支持全屏应用。
* 不支持应用市场上架的发布签名应用。

## 操作步骤

1. 在DevEco Studio右侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/kE5jEi7IQz-uUokMJ_MU3Q/zh-cn_image_0000002838447093.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A045348E20A9842C878B7CFDEDED6EC5FE99918A0084E5348B5AEFBF19462FA2 "单击放大")图标展开ArkUI 界面检查器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/ThU8yUU8TWKjoMjQoDTJFA/zh-cn_image_0000002838447087.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FC0B954E9DE51B376D998584564BB4923A532CAF29EF6E21A778335C8D6264F)
2. 在设备应用列表选择要查看的设备和设备上的进程。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/ch7BxF-nQAuXe_8EjCkyLw/zh-cn_image_0000002810167164.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=055669A49B893FB7FF6775CAE84281A80C5B01E709485A7361E4DB0AB1F9F8C1)

3. ArkUI 界面检查器上方区域显示当前设备的UI界面，左下方区域为当前的组件树结构，右下方区域为选中组件的属性信息。 可以在左下方区域组件树上或在上方UI界面点击选择组件。当设备上UI发生变化时，可点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/R7UqOJnsSvKsioXDsRymNA/zh-cn_image_0000002838367079.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBFCF1165202ADD5F7704FC38ADE2903195E78E251C505F3E18E3DD92E1EF360 "单击放大")按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/IXvGjn40TzCmwvYxuZgHQQ/zh-cn_image_0000002810167170.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BFFD739E3C3797C09C5737F69F59A44D885F22999C0DE249902624A3846C36F)
4. 点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/APtKWcnuSsygduWijHXJXA/zh-cn_image_0000002810327140.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD7E81561F1426A865F76C3206FC21D854E335C403C14AEAFC59D9C1D9978660)按钮，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/P_bdpjL0SViItVWvDkT2Gg/zh-cn_image_0000002838447099.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED71A0AA25400A3BFB35443AAD1D643133FD04644F0C3E8E6E5C46D3824B8023)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/f7blFEqbSC2q3QyxKs_pHw/zh-cn_image_0000002810327152.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDD10F15522782128D2EFB84C3D985058CDF150CFD8F8591D28E6536A89564FE)，勾选**显示统计数据** ，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/PPxdR0feSIugqWbZaGtSIg/zh-cn_image_0000002838367087.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=59EAC4C135C5F4B23B3252A43D58CBCB3B2ED7DCE1C8E84D47A82E2D1E84BF34)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/XjuTLUNTQzWjuoSCV4yFHA/zh-cn_image_0000002838367077.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=22F879755948C1A46362FD8E5BBFDAAC9392A258AAC219EA9F2FB9112A3497A1)，勾选**显示隐藏组件** ，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/g0CEtNjWTSKgXSa-GL8TsA/zh-cn_image_0000002838447085.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4A511DD48BCF7FEBF2DEF76388715E7E909EBFC1EE69478D6A5AA5C4C922EC4)

## UI组件源码跳转

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/5pVMGENhTeOr8ZAv035SJw/zh-cn_image_0000002838447089.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=806939732089254FCD767C54294B739ED9E2F5F090754514C969D56651CA0DF1)按钮，在菜单中点击**Application** 并选择相应模块，点击右侧编辑![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/T_7wBE8zQrSpay8p-gEIvg/zh-cn_image_0000002838367075.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D972A7FF64C864F60142BB5304CEDBEABDCB648294C2FCE711F38D70E418643)按钮打开配置界面。在**通用** 中，勾选**启用源码行跳转** ，重新运行工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/gi0h55xoSfK1FAwarJEhZA/zh-cn_image_0000002838367071.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED398A33CCFA306C9DC8FFE4B4707F71026248DC5083C75F774FE9F227143B54)
2. 在ArkUI 检查器中，选中要进行源码跳转的UI组件。点击右下方的源码跳转，即可跳转到UI组件源码位置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/HYUuDJM3TTaKx4J_Pzu30Q/zh-cn_image_0000002810167154.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=4445F84658B0166EE71D1C79A312C52BA6B3FFE7783B8AF716E89868EDE9CFDE)

## 显示布局边框

点击组件树上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/hIBJ5CqVTtWPv9sq-f2Dtw/zh-cn_image_0000002810327138.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=514EBE4AB4BE2112E7645AA3D3EA9B0B6434221F90C12520024CD9259E5D9EE4 "单击放大")按钮，可显示当前页面组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/t_JOEg3AT3i7JZ1VjtLaAg/zh-cn_image_0000002810167156.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=3522AAC938E7F79EC93E96FAA5776EF1FB3123BEEC58EAF83B087423616D46A7)

## 查看UI组件的状态变量

点击组件，可以查看组件的状态变量，以及状态变量影响的下一层组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/7hCkL8CNRVaiqZ6lMrGdCg/zh-cn_image_0000002838367081.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=987E3FD50EBB690B9E60194CD5D67E2834B5B83717789493993DCFF7E3D95EEE)

