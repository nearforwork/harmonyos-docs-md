# 端插件配置

## 工具基本信息

新建工具后填写工具名称：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/vk7Ui6MkS0WfzBy2KBO_dQ/zh-cn_image_0000002733287210.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=55A652FB2302ABFF441FD04892A492D68B4088E3A278B9B8839DBF585EA2AC6A "点击放大")

添加版本-填写工具版本号、工具描述、执行方式、选择涉及端侧app页面操控开或关

工具描述：填写该工具的功能，用于大模型更好地理解，精准匹配与之对应的业务场景下调用该工具。

执行方式：前台执行、后台执行、卡片执行。

1、前台执行：拉起端侧应用到前台页面；

选择前台执行时，配置工具选择实现方式有三种：标准实现、Applink实现、Deeplink实现。

① 标准实现：标准实现需要进行意图声明和意图调用相关代码开发。意图声明开发者需要编辑对应的意图配置insight_intent.json文件实现意图注册。具体实现参考[插件工具的对应代码实现](https://developer.huawei.com/consumer/cn/doc/service/corresponding-code-implementation-of-plug-in-tools-0000002733287138)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/rpWZRMgzRUCdtfhqm0B6IQ/zh-cn_image_0000002762846723.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=5970D717A8E5F5C858F68479E692C1AF086791618CAB1112F5EBA16431A173DE "点击放大")

② Applink实现：[可以通过App Linking应用链接拉起指定应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-linking-startupapp)，实现应用间跳转。当应用已安装时，优先通过应用展示内容；若应用未安装，则通过系统浏览器展示网页版内容。已经实现了Applink的应用可以直接配置成端插件使用，Applink携带的参数要以端插件入参的形式呈现，需要配置支持app的最小版本号，长短链接最少填一个。

实现参照：[参考文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-linking-startup)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/QeU-qM-hTfCGkth3IxvdZw/zh-cn_image_0000002763006613.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE326338B019DB58F6069D1FCC0257254CBFF61F6C2BEFA69600B61839E73A44 "点击放大")

③ Deeplink实现：采用Deeplink进行跳转时，系统会根据接口中传入的uri信息，在本地已安装的应用中寻找到符合条件的应用并进行拉起。已经实现了Deeplink的应用可以直接配置成端插件使用，Deeplink携带的参数要以端插件入参的形式呈现，需要配置支持的app最小版本号，跳转链接必填。

实现参照：[参考文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-linking-startup)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/Irt4Qu5MQ3O3ZM2GsJd7mA/zh-cn_image_0000002733447090.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=26E3A3550A5608CD159746B817FA12BB359C9CF5F651E0530ADB4CCD602C8BDA "点击放大")

2、后台执行：后台执行该工具，后续使用该工具的时候，可以绑定卡片把返回的数据以卡片形式呈现出来；

3、卡片执行：调用端侧应用渲染卡片。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/iIvFtCLLS928ocXPrfr2qw/zh-cn_image_0000002733287212.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CB4FD6753C7124D1D7E4B4ED8409ED0E1FC4CEE5F4104F76B5F7546B9911D21 "点击放大")

涉及端侧app页面操控：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/kserg_eWRLOUFGA6vkn35A/zh-cn_image_0000002755118316.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=0A20110A4F0CAACE023B394D0F19982AFFCEAB7425A6CA67EE3239231580ED53 "点击放大")

样例效果：

### 输入输出参数配置

输入参数：大模型会根据用户输入的词和参数描述进行匹配，在调用插件时传入参数；

输出参数：返回数据必须包含code和result字段，code用于表示业务状态码， result用于承载具体业务数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/YTgB-e_OTXqjfc2IPh9J1Q/zh-cn_image_0000002733447094.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=86041BDEDF39C2B8B7EBD7C0592E10E2E4585FE1F19D779E18AEE43B7C9B0B6A "点击放大")

某些插件参数值较为稳定，不需要动态传入参数值，建议为参数设置默认值，并关闭开启开关（参数对模型不可见），减少Agent中的大模型调用插件时的流程，提高调用效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/gs_rPkboQGqYt3IcUKzaGA/zh-cn_image_0000002733287220.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BBDDAE9531F27852167A8E5CFF65D3DAB0FED6A104FF37F5EE4924D77BB45C6 "点击放大")

但对于必填的输入参数，如果想关闭开启开关，则需要填写缺省值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/n4axuSi-S0uxjqe41zpsGw/zh-cn_image_0000002762846733.png?HW-CC-KV=V1&HW-CC-Date=20261123T082031Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EDF3B8AF83C6929F762873E0A584F203ADEA270A4E7EEA7226BD0A9FA50B07B "点击放大")

