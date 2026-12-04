# 概述

发布应用/元服务时，您需要提供隐私政策，以便用户了解应用的数据收集和使用情况。

* **HarmonyOS应用** ：支持选择自定义隐私政策，或者使用隐私声明托管服务生成隐私声明。
  * 如果已经有专门描述隐私政策和用户隐私权利的网站：在发布时，可以直接填写网址，无需参考本章节进行隐私声明托管。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/eRnPkQpjT2GwlTSdKZdmHA/zh-cn_image_0000002757067303.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2D534CA7257F1B59A76EB3662BEBBB5142FF3D3B3602023DA73E187A3AB752D)


  * 如果没有：当应用发布地区包含中国大陆区域，且分发设备为手机、平板或PC/2in1时，可以使用HarmonyOS 开发者中心的隐私声明托管服务，基于标准化模板生成自己的隐私声明。在发布时，选择创建的内容即可。具体请参见[配置隐私政策（HarmonyOS应用）](https://developer.huawei.com/consumer/cn/doc/app/agc-help-privacy-policy-app-0000002282162168)和[配置用户协议](https://developer.huawei.com/consumer/cn/doc/app/agc-help-privacy-user-agreement-0000002282265450)。"用户协议"非必须配置项，您可以根据实际情况进行选择是否配置。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/uXzY8uwVT0-wopwFLHTXcg/zh-cn_image_0000002727667600.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FCB177F68A96604433479D6D3249360F6E8FB523A6388496A6C939CDC5AEEB8)

* **元服务** ：必须使用HarmonyOS 开发者中心的隐私声明托管服务，基于标准化模板生成自己的隐私声明。在发布时，选择创建的内容即可。具体请参见[配置隐私政策（元服务）](https://developer.huawei.com/consumer/cn/doc/app/agc-help-privacy-policy-atomic-0000002317135133)和[配置用户协议](https://developer.huawei.com/consumer/cn/doc/app/agc-help-privacy-user-agreement-0000002282265450)。"用户协议"非必须配置项，您可以根据实际情况进行选择是否配置。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/jJ8FK5MxRZq3n9H5mP6dJg/zh-cn_image_0000002748530095.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=F41698011BD6DE978A63A72E237AB91ACA6B880940D0EC55B15C38D863ED0F17)

  若账号下的部分元服务无需使用隐私托管服务，请联系华为申请。在收到申请后，华为将在1-3个工作日内安排对接人员。申请方法如下：
  * 申请邮箱地址：agconnect@huawei.com。
  * 邮件标题：[托管隐私声明禁用清单]-[应用类型]-[应用名称]-[应用包名]-[应用ID]-[Developer ID]，应用包名等查询方法可参见[查看应用信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-view-app-info-0000002282674569)。
  * 邮件正文：请说明申请原因。

如果在应用/元服务中使用了隐私托管服务，则首次打开应用/元服务，会默认显示标准化隐私弹窗，您可以在应用/元服务中集成AppGallery Kit的[隐私管理服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-privacy)实现查询隐私链接、查询隐私签署状态、停止隐私协议和拉起标准化隐私弹窗等功能。
> 注意
>
> * 请在应用/元服务上架前，使用debug模式模拟接入[隐私管理服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-privacy#未上架应用接入隐私管理服务)，验证隐私弹窗效果。
> * 请在应用/元服务启动时，主动监听[隐私弹框签署结果公共事件](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-privacy#隐私弹框签署结果公共事件)或[查询隐私签署状态](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-privacy#查询隐私签署状态-1)，确保用户同意隐私声明之后，再执行业务代码，如申请设备权限。
> * 请勿在应用/元服务中自行实现弹窗展示隐私声明，否则会因为重复弹窗问题导致上架审核被驳回。

|应用隐私弹窗|元服务隐私弹窗|
|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/B0lv3muNQVCtXXwMgKB0eQ/zh-cn_image_0000002719090186.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E7BB313B03546E700C2FF72F349F8F6DF6938BAA109D0913F5A5F69724A6E09 "点击放大")|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/9NSxhpljSa21SUc5vX9XLA/zh-cn_image_0000002719090188.png?HW-CC-KV=V1&HW-CC-Date=20261009T134731Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E050BFDE58B14332D437DC98DED0801FC4F42493D7830E0F91DEC008DCB71C5 "点击放大")|

当您使用隐私托管服务完成隐私声明配置后，您可以在应用/元服务中集成AppGallery Kit的[隐私管理服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/store-privacy)实现查询隐私链接、查询隐私签署状态、停止隐私协议和拉起标准化隐私弹窗等功能。
