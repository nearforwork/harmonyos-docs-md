# 通过Push Kit更新实况窗

## 场景介绍

本地实况窗的更新依赖于应用进程的存活，为了让实况窗在生命周期内正常完成更新和结束，我们更推荐开发者使用Push Kit实时更新实况窗状态。

通过Push Kit更新实况窗的流程如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/l2LxdzfTSwq7wt9-hER5OA/zh-cn_image_0000002798152738.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=734C6BBFE5CBCDB35CD839F5C7FD878695F5FB22D0300C41BDCDE988E62F81CA)

1. 使用Push Kit，获取Push Token。

2. 使用Live View Kit创建实况窗成功后，开发者需要将实况窗id、pushToken、实况窗场景event以及业务服务的相关的状态属性保存到业务服务端。

3. 当业务服务的用户订单状态发生变化时，通过Push Kit通道推送更新消息，更新/结束实况窗。

详细开发流程请参见Push Kit[推送实况窗消息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/push-update-liveview)。

具体的Live View Kit ArkTS API和Push Kit REST API的字段关联关系请参见[Live View Kit ArkTS API与Push Kit REST API的字段关联关系表](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/liveview-api-map)。

## 支持网络图片下载

从26.0.0开始，实况窗支持通过Push Kit下载网络图片，存在以下限制条件：

1. 支持下载的网络图片大小不大于512KB。

2. 支持下载的网络图片文件格式包括jpg、jpeg、png、bmp、webp。

3. 仅支持HTTPS协议的网络图片下载，即只支持以"https://"开头的图片网址。

4. 仅如下1到7位置支持网络图片下载，具体请参考[请求体参数说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/push-scenariozed-api-request-param)。

|模板类型|示意图|
|:------|:----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|基础模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/Xz-ZnznKRRa20K0hU5BRIA/zh-cn_image_0000002797992810.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D7EFDF469BD626A4026D5BD21A6ECC74A0B848911D3966EF9FD961049D77870)|
|进度可视化模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/02/v3/wMY_XLBYTESYWdGYs3hz4g/zh-cn_image_0000002826632677.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=B976CD3C3B2B6E443FFF27E1B6984191112618EF3CB8867B25C36C7BF244F081)|
|强调文本模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/_JdU9SPnQz67kBc167CJdg/zh-cn_image_0000002826512735.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2DC066BE4B78551B331F7B0CE546DADAB2EC16A838D41B736CB172E099E3AF4)|
|左右文本模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/BOT-o6x_TqeJW-ufh8V5lA/zh-cn_image_0000002798152740.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=D33B83D47924942C3B7083B3398B1B4800C159E6B9915F609FD4A597331CD582)|
|赛事比分模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/2hYADo8zQDO1i3e53AV_Dw/zh-cn_image_0000002797992812.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=BEB52AEF5F903293FC1C659A7BC3616821FE9C5D4A06393020C26F358A9DC665)|
|胶囊模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/Xoq8kG_FQL6NXaV8sfTJyA/zh-cn_image_0000002826632679.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=541C8335E0F48B16B8783706E10796542FA3F5C7C6625629CF5D67FD151B99DD)|

