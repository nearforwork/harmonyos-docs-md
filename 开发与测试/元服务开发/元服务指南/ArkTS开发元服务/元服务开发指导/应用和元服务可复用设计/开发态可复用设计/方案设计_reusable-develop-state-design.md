# 方案设计

## 多团队开发场景

应用和元服务由不同的团队开发，建议应用和元服务通过不同的工程开发，并实现代码复用。

* [元服务不分包建议的代码复用方案](#section73071752202511)


* [元服务分包建议的代码复用方案](#section1869814422611)

### 元服务不分包

当元服务不分包时，建议开发者采用此方案复用代码。

通过[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)实现代码复用。在元服务工程中通过HAR实现需要复用的功能模块，应用工程通过依赖元服务提供的HAR复用元服务的代码，具体方案设计请参考下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/lv4C4DWhQh-3CNY2_ktH5Q/zh-cn_image_0000002152728180.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B20E5E9100DFD7480FC8E302CD44F8933050DAC819D871FCA2C32424EC177F8 "单击放大")

### 元服务分包

元服务分包场景代码复用有两个方案，方案选择取决于应用是否支持按需加载，如果支持按需加载建议采用方案1；如果不支持按需加载建议采用方案2。

* **方案1：通过[集成态HSP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/in-app-hsp)实现代码复用。**

  在元服务工程中通过集成态HSP实现可复用的功能模块，应用工程通过依赖集成态HSP复用元服务的代码，具体方案设计请参考下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/1Ba2aTxOT3aVDiqoWKRQxg/zh-cn_image_0000002188087305.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=811D15A4D99E588DF37CCB3068FF356317AF3F08C5A75395543E6BB322F6D12B "单击放大")
* **方案2：通过[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)实现代码复用。**

  在元服务工程中通过HAR实现可复用的功能模块，应用工程通过依赖元服务提供的HAR复用元服务的代码，具体方案设计请参考下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/51sQwyYmSxGHWax4DvmXyA/zh-cn_image_0000002152728176.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B4326336B3A2DA0BD92D725D045F32FD2259C1C76187A9764107DEE1B1070A5 "单击放大")

## 单团队开发场景

应用和元服务由相同的团队开发，建议通过IDE提供的[多产物构建](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-customized-multi-targets-and-products)的能力实现一个工程同时开发应用和元服务。

* [元服务不分包建议的代码复用方案](#section171185216275)


* [元服务分包建议的代码复用方案](#section7849124411280)

### 元服务不分包

当元服务不分包时，建议开发者采用此方案复用代码。

通过[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)实现代码复用。在工程中通过HAR实现需要复用的功能模块，应用和元服务依赖相同的HAR模块实现代码复用，具体方案设计请参考下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/651bxta9RiWHiUxfE79YjQ/zh-cn_image_0000002152728172.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=480C1EC4FCCCBAC9667C60D3D705B3BF33CD9CB8627FD0B72E89386D195F935C "单击放大")

### 元服务分包

元服务分包场景代码复用有两个方案，方案选择取决于应用是否支持按需加载，如果支持按需加载建议采用方案1；如果不支持按需加载建议采用方案2。

* **方案1：通过[HSP](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/in-app-hsp)实现代码复用。**

  在工程中通过HSP实现可复用的功能模块，应用和元服务通过依赖相同的HSP实现代码复用，具体方案设计请参考下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/5LtS3ZnnR56CfLeSarqn7g/zh-cn_image_0000002188087297.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=C801BE5FC3EEEB9320A172793897D37E64EDE8A7A43A721BD1A3E544D4DA6651 "单击放大")
* **方案2：通过[HAR](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/har-package)实现代码复用。**

  在工程中通过HAR实现可复用的功能模块，应用和元服务通过依赖相同的HAR实现代码复用，具体方案设计请参考下图：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/FivvqqGMROuDYOztNLSr7Q/zh-cn_image_0000002188087301.png?HW-CC-KV=V1&HW-CC-Date=20261214T074731Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7147C7883918DA238902B62D27AD826D142D8E505A2198B95BB6C7AB1EC1C6A "单击放大")

