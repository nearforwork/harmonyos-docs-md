# 方案设计

## 多团队开发场景

应用和元服务由不同的团队开发，建议应用和元服务通过不同的工程开发，并实现代码复用。

* [元服务不分包建议的代码复用方案](#section73071752202511)


* [元服务分包建议的代码复用方案](#section1869814422611)

### 元服务不分包

当元服务不分包时，建议开发者采用此方案复用代码。

通过[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)实现代码复用。在元服务工程中通过HAR实现需要复用的功能模块，应用工程通过依赖元服务提供的HAR复用元服务的代码，具体方案设计请参考下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/19V6Y18nQEaixNHzfeQ9og/zh-cn_image_0000002152728180.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=E74E6925722E281016F951EA5E118CEF28BD99776C73CEE7436847DA92AB01FC "点击放大")

### 元服务分包

元服务分包场景代码复用有两个方案，方案选择取决于应用是否支持按需加载，如果支持按需加载建议采用方案1；如果不支持按需加载建议采用方案2。

* **方案1：通过[集成态HSP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/in-app-hsp)实现代码复用。**

  在元服务工程中通过集成态HSP实现可复用的功能模块，应用工程通过依赖集成态HSP复用元服务的代码，具体方案设计请参考下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/OTTd1v4pSm-LhBzTvu6zIg/zh-cn_image_0000002188087305.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3B052BDB1DC729AA7C30CF33CB157E14F1C6188040D00D79F6BAB02F3676A30 "点击放大")
* **方案2：通过[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)实现代码复用。**

  在元服务工程中通过HAR实现可复用的功能模块，应用工程通过依赖元服务提供的HAR复用元服务的代码，具体方案设计请参考下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/5pwty_ytRimu3Q1yET4Arw/zh-cn_image_0000002152728176.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A137A6E345EB6E6193B82A642ABCCAF03D644EB809424EA70031D4FCFD5AB5F "点击放大")

## 单团队开发场景

应用和元服务由相同的团队开发，建议通过IDE提供的[多产物构建](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-customized-multi-targets-and-products)的能力实现一个工程同时开发应用和元服务。

* [元服务不分包建议的代码复用方案](#section171185216275)


* [元服务分包建议的代码复用方案](#section7849124411280)

### 元服务不分包

当元服务不分包时，建议开发者采用此方案复用代码。

通过[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)实现代码复用。在工程中通过HAR实现需要复用的功能模块，应用和元服务依赖相同的HAR模块实现代码复用，具体方案设计请参考下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/zYp-znaoTy6DYlins6U5Mw/zh-cn_image_0000002152728172.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=346698C953315D30B7F1E088034D28BCEACF36DC09F53703419CFC1EFF78A957 "点击放大")

### 元服务分包

元服务分包场景代码复用有两个方案，方案选择取决于应用是否支持按需加载，如果支持按需加载建议采用方案1；如果不支持按需加载建议采用方案2。

* **方案1：通过[HSP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/in-app-hsp)实现代码复用。**

  在工程中通过HSP实现可复用的功能模块，应用和元服务通过依赖相同的HSP实现代码复用，具体方案设计请参考下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/_dt6xy_CSvan66k6bjj3QQ/zh-cn_image_0000002188087297.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=93E77AAFFF227216C20A99700D632F548E3875FEEE4BAF3E94B7D0B9F05AC364 "点击放大")
* **方案2：通过[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)实现代码复用。**

  在工程中通过HAR实现可复用的功能模块，应用和元服务通过依赖相同的HAR实现代码复用，具体方案设计请参考下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/ut1e-T_XSD2x7yrZW7HftA/zh-cn_image_0000002188087301.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=69E76F1250C775C6FD59F9783771F2402E2B4A5A1C7BB1F7A5C22EC68D4D49E1 "点击放大")

