# 多设备工程部署与发布

## 概述

本章介绍一多应用在工程结构设计及应用上架配置中的方法。在开发"一多"应用时，除了需要针对手机、平板、电脑、智能穿戴、智慧屏等不同设备的硬件特性进行适配外，还需合理组织代码工程，以提升开发效率与部署灵活性。为保障多设备间一致的用户体验，系统提供了相应的配置能力。
> 说明
>
> 本章的内容基于DevEco Studio 6.0.0 Release版本进行介绍，如使用DevEco Studio其它版本，可能存在文档与产品功能界面不一致、操作不一致的情况，请以实际功能界面为准。

## 创建三层架构工程

建议在应用开发过程中使用[架构设计](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview#section73681810173312)中介绍的"三层架构工程"，在common层存放基础公共代码，features层存放相对独立的功能模块代码，products层存放完全独立的产品代码。通过在products层依赖features和common提供的公共能力，可最大化实现代码复用与职责分离。

"三层架构工程"将项目工程以common、features、products三个层级进行组织，以提升代码复用性与开发效率。工程结构示例如下所示：

```screen
/application
 ├── common                  # 公共特性目录
 │
 ├── features                # 功能模块目录
 │   ├── feature1            # 子功能
 │   ├── feature2            # 子功能2
 │   └── ...                 # 子功能n
 │
 └── products                # 产品层目录
     ├── default             # 默认设备泛类目录
     ├── tv                  # 智慧屏泛类目录
     └── wearable            # 智能穿戴泛类目录
```

建议使用DevEco Studio直接创建出三层架构的新工程。在编译器创建工程弹框中选择Flexible Layout Ability工程模板，该模板可以创建跨设备应用开发的三层工程结构。更多工程模板介绍内容可参考[工程模板介绍](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-template)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/bmOK_5CNTSC9RoN3P1lRuw/zh-cn_image_0000002800685352.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D2B24CAB0389F288306444D614EB441A091F31573523486CA8201A1CD2AF0D0)

配置工程名称、包名等基本信息，选择目标支持设备，完成设置后即可创建项目。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/myxwRACTTYCtX2ougYaTKQ/zh-cn_image_0000002829085267.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2A908749BF17CE8C11E663BE3A4DF0421576D9123E7FA445C6E419CF5D1D919)

创建后的工程目录如下图所示：

* common层为[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)（Harmony Archive）类型的Module，提供通用组件和工具类等基础能力支撑；
* features层默认创建两个HAR类型的Module，用于封装独立的功能模块与业务逻辑，提升模块化程度与复用性；
* products层创建一个entry类型的[HAP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hap-package)（Harmony Ability Package）Module，作为应用的主入口模块，承载设备与场景差异化的个性化配置和启动逻辑。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/4kFBdYLVQASGioyKxwH05A/zh-cn_image_0000002800685350.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C4A0ECA22C5C19D8DBCAB6B923D343098B7274140110D9EE73970A959398C2B)

根据业务需求，应用可以灵活规划新增或删除Module，具体操作步骤可以参考[添加和删除模块](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-add-new-module)。
> 说明
>
> 在一多应用开发中，可以根据设备类型的设计差异选择是否创建独立HAP包。例如，手机和平板的布局与功能设计类似，可共用一个HAP包；而智慧屏（TV）和智能穿戴设备（Wearable）因与其他设备相比差异较大，建议分别创建独立的HAP包。

## 修改Module类型及设备类型

**修改Module类型**

在新增Module时，可选择不同类型的Module进行创建。若需修改已创建Module的类型，只需编辑其module.json5配置文件中的"type"字段即可。"type"支持"entry/feature/har/shared"四个取值，分别表示应用的主模块、动态特性模块、静态共享包模块、动态共享包模块，开发者可参考[应用程序包开发与使用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-package-dev)，根据具体使用场景来选择或修改Module的类型。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/4zJn0ZBhRcunn1u5x7IV8A/zh-cn_image_0000002800685354.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=20DD3A34B358230DEF3897AC5A945FC4B19A423397492CC54EE0F6436805ED25)

**修改设备类型**

在新增Module时，可指定该Module支持运行的设备类型；对于已创建的Module，可通过修改其module.json5配置文件中的[deviceTypes标签](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file#devicetypes标签)，修改支持运行的设备类型，支持"phone/tablet/2in1/tv/wearable/car"，分别对应手机、平板、电脑、智慧屏、智能穿戴、智能座舱设备。修改后需要点击右上角的"Sync Now"，否则改动不会生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/PpUP2QSYTpS3LtOOsbfCrQ/zh-cn_image_0000002800525402.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCEA92D6A387184144B8034234F07C36588D8E4156AA0D2A89239C33F9FBAF5B)
> 说明
>
> module.json5配置文件中定义了Module的各项基本配置信息，更多字段的详细说明可参考[module.json5配置文件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/module-configuration-file)。

## 修改依赖关系

采用[架构设计](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-overview#section73681810173312)中介绍的"三层架构工程"设计原则，在Module中引用其他Module时，需在其oh-package.json5文件中配置依赖关系。使用Flexible Layout Ability工程模板创建的三层架构，模板会默认配置好依赖关系。若要引入新的依赖关系，修改"dependencies"字段，添加新的依赖关系，格式为：

```screen
"依赖名称": "本地相对路径"
```

配置完成后，在代码中可直接通过该依赖名称使用features或common的功能模块。

修改oh-package.json5文件后，请点击右上角的"Sync Now"，否则改动不会生效。更多详情参考[引用及管理共享包](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-har-import)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/DPt7_-oyQ2O6zkjZpz9uHw/zh-cn_image_0000002800685356.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=F292569D72B04687BE29461BB0E2CBD2921A4C7B09CC5127BA71AE03BF36A525 "单击放大")

## 配置增强启动页

启动页（Starting Window）在应用冷启动、进程未就绪或内容未加载完成时显示，是首个呈现给用户的界面。开发一多应用时，多端设备共用一套代码，由于不同设备的[断点](https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-multi-device-responsive-layout#section1532120147301)存在差异，启动页在各端呈现的效果可能有所不同，如下表所示：

|横向断点|sm|md|lg|xl|
|:---|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|效果图|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/0xIigr3TQv2r40qinMHv1g/zh-cn_image_0000002800525400.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=323CC4D3179292273A9CB039FC9F34560C3B5542EB71A3AFC928852197D425C9 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/DzpszR6yQCyP180uvmQ0pg/zh-cn_image_0000002800525396.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=012087325F3EAC82073FD72FF41C48840BC7DDD03287878A2D924A7B7F34016B "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/NiD9zCTqRQiNB7X5-5Kqrg/zh-cn_image_0000002829085269.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF90EE0A8C07D31A987E7587CA864CA1C020B22CCF72E0584E35B16F28F47322 "单击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/7sdzZt6mS4G2rmAStutDVA/zh-cn_image_0000002829205211.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=A019489025520A379EC3B11CC2D1047DD730CF42CB0E273A04697402013C1EDA "单击放大")|

系统提供增强启动页配置能力，旨在保障应用在多端设备上启动页体验的一致性，减少开发者的手动适配工作。开发者可根据设计需求配置启动资源，相应资源也具备根据窗口尺寸进行缩放的能力，更易于多设备适配设计。

增强启动页通过配置json文件的方式实现，json文件需要由开发者自行创建并放置到工程目录下，配置文件中可设置图标、插画、背景颜色、背景图片、品牌标识等多元化元素，有助于提升用户对产品的认知。详细的配置步骤可参考[配置增强启动页](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/launch-page-config#配置增强启动页)。
> 说明
>
> 增强启动页从API version 19开始支持，低版本下配置不会生效。

## 发布一多应用

发布一多应用时，可以配置应用分发至多种设备。默认分发设备为创建项目时所选的设备类型，但可根据实际需求调整。只需发布一次，用户即可在所有支持的设备上安装和使用您的应用。详细的发布流程可参考[发布HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-0000002271695230)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/-n-RisPXT5Sbf26-9aYs_A/zh-cn_image_0000002829085273.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C58B6B80268DECED059C643AA77DC31298C481C477BBBDE4F22F6DF19221967)

构建的一多工程若包含多个根据设备区分的HAP，且在[配置支持设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-devicetype-0000002271592112)时一并勾选了相关设备，应用程序（.app文件）在流水线或应用市场上被解包为N个Entry类型的HAP，根据HAP中的deviceTypes声明的设备类型，分发到不同设备。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/yi5xfwhwTsiE16faA2UchA/zh-cn_image_0000002800525398.png?HW-CC-KV=V1&HW-CC-Date=20261207T043205Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0748152E429CFE02683EBD6AAF3523629D9F3A108BAC79A98B615AD6995FDC3 "单击放大")
> 说明
>
> * 请确保软件包中声明的支持设备范围（即module.json5文件中"deviceTypes"字段的枚举值）包含HarmonyOS开发者中心上最终勾选的设备类型。若声明范围小于勾选范围，超出部分将不会生效。若要新增支持的设备，可参考[修改Module类型及设备类型](#section9471571818)。
> * 在应用提交上架前可以修改分发的设备，应用一旦发布，升级版本只支持增加设备，无法删除已选择的设备。
> * 当工程中存在多个entry类型的Module时，IDE会校验各Module所支持的设备类型，并确保每种设备仅归属于一个entry类型的Module，避免设备支持冲突。
