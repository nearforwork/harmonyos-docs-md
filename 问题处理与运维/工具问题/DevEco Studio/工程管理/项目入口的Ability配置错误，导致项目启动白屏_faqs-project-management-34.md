# 项目入口的Ability配置错误，导致项目启动白屏

## 问题现象

工程中存在多个模块，其中包括HAP模块hapA中依赖了HAR模块harA，现在选择模块hapA，然后启动项目后，应用界面呈现白屏。工程目录如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/yIvezrz1S5mha6U1q-9x6A/zh-cn_image_0000002628567966.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=A454259F2C2836DC9E97E3E7848CEBD0DA0E089E4619C9F1ED620CAD660F3BEF "点击放大")

## 背景知识

* HAP是应用安装和运行的基本单元。HAP包是由代码、资源、第三方库、配置文件等打包生成的模块包，其主要分为两种类型：entry和feature。详情可参考[HAP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hap-package)。
* HAR是静态共享包，可以包含代码、C++库、资源和配置文件。通过HAR可以实现多个模块或多个工程共享ArkUI组件、资源等相关代码。HAR不支持在设备上单独安装或运行，只能作为应用模块的依赖项被引用。详情可参考[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)。
* Stage模型应用程序中，HAR模块支持在配置文件中声明UIAbility组件，但不支持在配置文件中声明page页面，可以包含page页面，并通过[命名路由](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-routing#命名路由)的方式进行跳转，详情可参考[Stage模型应用程序包结构](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-package-structure-stage)选择合适的包类型。

## 问题定位

* 在DevEco中展开HAR模块harA的模块目录，检查下是否模块创建后手动添加了UIAbility组件。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/OVIbH4HfRjK9Ek_AA81QVw/zh-cn_image_0000002658927287.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FAA2076266B2364BF7121CD728AEE9590B0D6E4EF838FD4F86EA72ED154F2A6)

* 在DevEco中依次选择"hapA"-"Edit Configurations"-"Launch Options"-"Ability",查看项目入口的Ability配置的是否正确。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/qzM6LSF3Sf61uiwHvD89_A/zh-cn_image_0000002658807331.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=59FEFC28A7D20DB2331212A60121F480981902E90F0DBA515BB60291170AD684)

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/pwQNto-pTb2pJHmGf3F6vg/zh-cn_image_0000002628408070.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=241BB8C258F1EE2747FE5EC7F23C3791B418E4D4EEA268A398EA96449BFB72A2 "点击放大")

## 分析结论

在选择模块hapA启动项目时，由于模块harA中手动添加并声明了UIAbility组件，而HAR模块中不支持在配置文件中声明page页面，模块hapA依赖了harA，项目入口的Ability配置成了模块harA的UIAbility，所以启动后应用呈现白屏。

## 修改建议

在DevEco中依次选择"hapA"-"Edit Configurations"-"Launch Options"-"Ability",将项目入口的Ability配置成模块hapA的UIAbility。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/CRm6aNcIR-CloVLalh59cw/zh-cn_image_0000002628567970.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=1314A14C5C42315041CBF179F591538015A5089A93FDE07727B1D383D0DD82A3)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/hl7pxYkpRw66UmQgYyOiHw/zh-cn_image_0000002658927289.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B8F6D7D206B2968974ADD216C2887EA39B746AF5BE5A670E1A76B8D13107099 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/n9FnXiIPTfC58pLH7Udh4A/zh-cn_image_0000002658807335.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=33CA9BDFD0A010A06C910B180819627F3C08102F275CB295727BD7B148E17353 "点击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/I8kpg_KaQGy3rlNh1hqTLw/zh-cn_image_0000002628408074.png?HW-CC-KV=V1&HW-CC-Date=20261211T092743Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7BA6A66E8A0F1EF4AD65599F2B25A24C7FF5B2B31ED64A6E7748E9CBDC1EAE0 "点击放大")

