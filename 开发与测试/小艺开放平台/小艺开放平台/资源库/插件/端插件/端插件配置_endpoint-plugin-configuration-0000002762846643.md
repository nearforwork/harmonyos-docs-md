# 端插件配置

## 工具基本信息

新建工具后填写工具名称：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/vk7Ui6MkS0WfzBy2KBO_dQ/zh-cn_image_0000002733287210.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=85099B6C584A8A46B81858AB308D642F6E2BF0563BF067F1218055C2584399D8 "点击放大")

添加版本-填写工具版本号、工具描述、执行方式、选择涉及端侧app页面操控开或关

工具描述：填写该工具的功能，用于大模型更好地理解，精准匹配与之对应的业务场景下调用该工具。

执行方式：前台执行、后台执行、卡片执行。

1、前台执行：拉起端侧应用到前台页面；

选择前台执行时，配置工具选择实现方式有三种：标准实现、Applink实现、Deeplink实现。

① 标准实现：标准实现需要进行意图声明和意图调用相关代码开发。意图声明开发者需要编辑对应的意图配置insight_intent.json文件实现意图注册。具体实现参考[插件工具的对应代码实现](https://developer.huawei.com/consumer/cn/doc/service/corresponding-code-implementation-of-plug-in-tools-0000002733287138)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/rpWZRMgzRUCdtfhqm0B6IQ/zh-cn_image_0000002762846723.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1B12BA270D3AD9557F726EC3AD41AB3774E63DD3BD91242B4E550D482C7599A "点击放大")

② Applink实现：[可以通过App Linking应用链接拉起指定应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-linking-startupapp)，实现应用间跳转。当应用已安装时，优先通过应用展示内容；若应用未安装，则通过系统浏览器展示网页版内容。已经实现了Applink的应用可以直接配置成端插件使用，Applink携带的参数要以端插件入参的形式呈现，需要配置支持app的最小版本号，长短链接最少填一个。

实现参照：[参考文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-linking-startup)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/QeU-qM-hTfCGkth3IxvdZw/zh-cn_image_0000002763006613.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC04709DDE8E7D6CA350CDEF4C635CA6E4EBF759110953AC3FBCEDE335B66CC0 "点击放大")

③ Deeplink实现：采用Deeplink进行跳转时，系统会根据接口中传入的uri信息，在本地已安装的应用中寻找到符合条件的应用并进行拉起。已经实现了Deeplink的应用可以直接配置成端插件使用，Deeplink携带的参数要以端插件入参的形式呈现，需要配置支持的app最小版本号，跳转链接必填。

实现参照：[参考文档](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/deep-linking-startup)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/Irt4Qu5MQ3O3ZM2GsJd7mA/zh-cn_image_0000002733447090.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F798FAC080E3AF9C7A16B6735C2AAF23948A658D390E2A5C255C0303EAF35E7 "点击放大")

2、后台执行：后台执行该工具，后续使用该工具的时候，可以绑定卡片把返回的数据以卡片形式呈现出来；

3、卡片执行：调用端侧应用渲染卡片。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/iIvFtCLLS928ocXPrfr2qw/zh-cn_image_0000002733287212.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=75AA13EE1A1453599AF00B1CD6EA195340B96FADB1A1C611F97EB89E870E87D1 "点击放大")

涉及端侧app页面操控：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/kserg_eWRLOUFGA6vkn35A/zh-cn_image_0000002755118316.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=77F85AE7375BA5D6B04E86E22331BAD3B6F8E79D45900A1BAA2809F48631454D "点击放大")

样例效果：

### 输入输出参数配置

输入参数：大模型会根据用户输入的词和参数描述进行匹配，在调用插件时传入参数；

输出参数：返回数据必须包含code和result字段，code用于表示业务状态码， result用于承载具体业务数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/YTgB-e_OTXqjfc2IPh9J1Q/zh-cn_image_0000002733447094.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=3922C13E56A20020B46F011BC7D67905D77B4A9E237B8B52AA608B684764C1C9 "点击放大")

某些插件参数值较为稳定，不需要动态传入参数值，建议为参数设置默认值，并关闭开启开关（参数对模型不可见），减少Agent中的大模型调用插件时的流程，提高调用效率。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/gs_rPkboQGqYt3IcUKzaGA/zh-cn_image_0000002733287220.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=F91C132C442E7E066FC1F4E68CFE0CCD686C1E5F423E05A96003B164B458FD18 "点击放大")

但对于必填的输入参数，如果想关闭开启开关，则需要填写缺省值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/n4axuSi-S0uxjqe41zpsGw/zh-cn_image_0000002762846733.png?HW-CC-KV=V1&HW-CC-Date=20261225T030831Z&HW-CC-Expire=31536000000&HW-CC-Sign=69ED451C9DD08B73967EEE831CD15AF95DDC018619197B397619281DC8F6DD77 "点击放大")

