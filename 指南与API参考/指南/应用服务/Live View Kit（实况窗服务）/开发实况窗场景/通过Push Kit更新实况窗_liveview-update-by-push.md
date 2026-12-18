# 通过Push Kit更新实况窗

## 场景介绍

本地实况窗的更新依赖于应用进程的存活，为了让实况窗在生命周期内正常完成更新和结束，我们更推荐开发者使用Push Kit实时更新实况窗状态。

通过Push Kit更新实况窗的流程如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/izDS7YDMREy9i1CpUlFkCA/zh-cn_image_0000002810524962.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB0283901E8C9217B8ABD75051C662E07E4029F6949F81FDE3BBC45BCD13F229)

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
|基础模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/hsOwPaPrR3Ch5xsvU5wXrw/zh-cn_image_0000002838484895.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA7E02E7B1C2236C07C1F674DE5503454E8AB5989346FD9AF67C6C907739549C)|
|进度可视化模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/Sqgtjuh2Tue233kH-DRXkg/zh-cn_image_0000002810364968.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7A05766CFA9C36CE1A9E9C013349DCBD77C89D1BAA5B9DCC528EDAC65C2829B)|
|强调文本模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/wlbgzrjNRTaXPDvRxmXLAQ/zh-cn_image_0000002838524867.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BE554F19D19C6201F6F8975094A61633B4236496938331F7A11C39A19CDE971)|
|左右文本模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/F63Wb5qgRRqiVBBvfZtF8g/zh-cn_image_0000002810524964.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=353774D7B539C2A93F14CF31C7642AE1E4FD197528F6008C328793232E5D1911)|
|赛事比分模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/Ctww85S6SI-bkAef5DGHvg/zh-cn_image_0000002838484897.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D017F4BFA0A86D141F6B923AE559D9A160F24A54535B39A048B55A3E1D76F27)|
|胶囊模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/R64eSQVzSSeOWXymPRgcfw/zh-cn_image_0000002810364970.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=B91C1D083123CBB15F52DADCB72F68D8AB23971A9FADB08162F578606074A09B)|

