# 项目入口的Ability配置错误，导致项目启动白屏

## 问题现象

工程中存在多个模块，其中包括HAP模块hapA中依赖了HAR模块harA，现在选择模块hapA，然后启动项目后，应用界面呈现白屏。工程目录如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/yIvezrz1S5mha6U1q-9x6A/zh-cn_image_0000002628567966.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6F536D0CBE5DAED11A3E6BD05BFF3E455D1146446103DFE830763CD631D200D "点击放大")

## 背景知识

* HAP是应用安装和运行的基本单元。HAP包是由代码、资源、第三方库、配置文件等打包生成的模块包，其主要分为两种类型：entry和feature。详情可参考[HAP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hap-package)。
* HAR是静态共享包，可以包含代码、C++库、资源和配置文件。通过HAR可以实现多个模块或多个工程共享ArkUI组件、资源等相关代码。HAR不支持在设备上单独安装或运行，只能作为应用模块的依赖项被引用。详情可参考[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)。
* Stage模型应用程序中，HAR模块支持在配置文件中声明UIAbility组件，但不支持在配置文件中声明page页面，可以包含page页面，并通过[命名路由](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-routing#命名路由)的方式进行跳转，详情可参考[Stage模型应用程序包结构](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-package-structure-stage)选择合适的包类型。

## 问题定位

* 在DevEco中展开HAR模块harA的模块目录，检查下是否模块创建后手动添加了UIAbility组件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/OVIbH4HfRjK9Ek_AA81QVw/zh-cn_image_0000002658927287.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD8F60E6A3E18187E017BA7C4F1FDB45230CC7147E450235193422A968B7E190)

* 在DevEco中依次选择"hapA"-"Edit Configurations"-"Launch Options"-"Ability",查看项目入口的Ability配置的是否正确。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/qzM6LSF3Sf61uiwHvD89_A/zh-cn_image_0000002658807331.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=D899A1BFD99B125A4134B1DC960807A263E3B905AE946CCED1864E1C1B9B0020)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/pwQNto-pTb2pJHmGf3F6vg/zh-cn_image_0000002628408070.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A8C65ACCF9F681A6837E99F532153BC4971D9B38DD790EEDABE0D1D50ED7EB9 "点击放大")

## 分析结论

在选择模块hapA启动项目时，由于模块harA中手动添加并声明了UIAbility组件，而HAR模块中不支持在配置文件中声明page页面，模块hapA依赖了harA，项目入口的Ability配置成了模块harA的UIAbility，所以启动后应用呈现白屏。

## 修改建议

在DevEco中依次选择"hapA"-"Edit Configurations"-"Launch Options"-"Ability",将项目入口的Ability配置成模块hapA的UIAbility。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/CRm6aNcIR-CloVLalh59cw/zh-cn_image_0000002628567970.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=C757F9360D9EA5E7F9654070A4936B43A4B43BF78F4D08F23B526FA2342B4440)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/hl7pxYkpRw66UmQgYyOiHw/zh-cn_image_0000002658927289.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D79D1347748959CBF236A324395FD1649BB4980AD9F311C079B7603169B4B93 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/n9FnXiIPTfC58pLH7Udh4A/zh-cn_image_0000002658807335.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA8624A7B82244579F258BF30FCADA4BBB6503718CA6E6CD1FFC90BFC3219F3F "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/I8kpg_KaQGy3rlNh1hqTLw/zh-cn_image_0000002628408074.png?HW-CC-KV=V1&HW-CC-Date=20261201T073121Z&HW-CC-Expire=31536000000&HW-CC-Sign=67AEA26F61CFFA95998952F2FB6521CA61BA64F864D657AC1F10728BBB4372D2 "点击放大")

