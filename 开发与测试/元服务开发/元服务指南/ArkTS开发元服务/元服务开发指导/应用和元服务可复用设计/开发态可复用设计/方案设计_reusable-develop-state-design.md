# 方案设计

## 多团队开发场景

应用和元服务由不同的团队开发，建议应用和元服务通过不同的工程开发，并实现代码复用。

* [元服务不分包建议的代码复用方案](#section73071752202511)


* [元服务分包建议的代码复用方案](#section1869814422611)

### 元服务不分包

当元服务不分包时，建议开发者采用此方案复用代码。

通过[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)实现代码复用。在元服务工程中通过HAR实现需要复用的功能模块，应用工程通过依赖元服务提供的HAR复用元服务的代码，具体方案设计请参考下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/Jthb5h13TbS0oWMBzMrgMg/zh-cn_image_0000002152728180.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EFDBDEE9B9484F7C98FCB33718316BD4A9B4A7528FE95D441E844E99C115208 "单击放大")

### 元服务分包

元服务分包场景代码复用有两个方案，方案选择取决于应用是否支持按需加载，如果支持按需加载建议采用方案1；如果不支持按需加载建议采用方案2。

* **方案1：通过[集成态HSP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/in-app-hsp)实现代码复用。**

  在元服务工程中通过集成态HSP实现可复用的功能模块，应用工程通过依赖集成态HSP复用元服务的代码，具体方案设计请参考下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/dLPr5-GnS3ekgfNFVJlddw/zh-cn_image_0000002188087305.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=77A6CEAD3CFE6EA2172ECDC3537429DE60010A3798547C01DA4DE88AF872ECE5 "单击放大")
* **方案2：通过[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)实现代码复用。**

  在元服务工程中通过HAR实现可复用的功能模块，应用工程通过依赖元服务提供的HAR复用元服务的代码，具体方案设计请参考下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/nkUv03xBSTW51X7VG9FJdg/zh-cn_image_0000002152728176.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CA792837E83C92980542CBC1A7FB94729BBEA7FC86B497FDBB0C963BFF54CB8 "单击放大")

## 单团队开发场景

应用和元服务由相同的团队开发，建议通过IDE提供的[多产物构建](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-customized-multi-targets-and-products)的能力实现一个工程同时开发应用和元服务。

* [元服务不分包建议的代码复用方案](#section171185216275)


* [元服务分包建议的代码复用方案](#section7849124411280)

### 元服务不分包

当元服务不分包时，建议开发者采用此方案复用代码。

通过[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)实现代码复用。在工程中通过HAR实现需要复用的功能模块，应用和元服务依赖相同的HAR模块实现代码复用，具体方案设计请参考下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/0PHtzT03Rm6gIL0wE-EqPQ/zh-cn_image_0000002152728172.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBB5E09BE42468E262B6526A738EB9460A41C57D9AD059C5368DF59F9944297C "单击放大")

### 元服务分包

元服务分包场景代码复用有两个方案，方案选择取决于应用是否支持按需加载，如果支持按需加载建议采用方案1；如果不支持按需加载建议采用方案2。

* **方案1：通过[HSP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/in-app-hsp)实现代码复用。**

  在工程中通过HSP实现可复用的功能模块，应用和元服务通过依赖相同的HSP实现代码复用，具体方案设计请参考下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/WWDDmtF_TkiPevF7cYh8BA/zh-cn_image_0000002188087297.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA4AE83090B820A77F707048E295ED2F63625FAA2451EE38E69C6888CCE291A9 "单击放大")
* **方案2：通过[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)实现代码复用。**

  在工程中通过HAR实现可复用的功能模块，应用和元服务通过依赖相同的HAR实现代码复用，具体方案设计请参考下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/uUunH8cnS3iVj7Qhf8E3FQ/zh-cn_image_0000002188087301.png?HW-CC-KV=V1&HW-CC-Date=20261221T030332Z&HW-CC-Expire=31536000000&HW-CC-Sign=538C6CC6B198FC7A2BCB07DCB2DC4EA7A6F2A50D271FE2E84CAB123CFADCAC21 "单击放大")

