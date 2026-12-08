# 通过Push Kit更新实况窗

## 场景介绍

本地实况窗的更新依赖于应用进程的存活，为了让实况窗在生命周期内正常完成更新和结束，我们更推荐开发者使用Push Kit实时更新实况窗状态。

通过Push Kit更新实况窗的流程如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/PJROWl3wQuKyUm4BFp3zEA/zh-cn_image_0000002801308168.png?HW-CC-KV=V1&HW-CC-Date=20261208T060755Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2041C846B7AFEFA21565F4547C696A07E6C62BDB5C777A102669E3259D22986)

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
|基础模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/usdCLUNURMisLE6RojFvPw/zh-cn_image_0000002801148228.png?HW-CC-KV=V1&HW-CC-Date=20261208T060755Z&HW-CC-Expire=31536000000&HW-CC-Sign=661A1D6B25A948E06DFB0B3221B24013DE32824E22D0D5E03FA809773C373CAF)|
|进度可视化模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/u5TdFGZ1TO-_UDl5bqRiFQ/zh-cn_image_0000002829708083.png?HW-CC-KV=V1&HW-CC-Date=20261208T060755Z&HW-CC-Expire=31536000000&HW-CC-Sign=84A5CFB9A1F67A12633BF822A02E71BF06866C44D047EEEBD7D9C9AD143FCC87)|
|强调文本模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/1NdQu_RPRy-IqzpNfOT2-Q/zh-cn_image_0000002829748025.png?HW-CC-KV=V1&HW-CC-Date=20261208T060755Z&HW-CC-Expire=31536000000&HW-CC-Sign=06934D1FBFEA6B1294DE1D0E1C9672DEAAF82FA7384E52DE3CE837F2531C171A)|
|左右文本模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/r4u0ZLvoTUyAQC2qVzuWdQ/zh-cn_image_0000002801308170.png?HW-CC-KV=V1&HW-CC-Date=20261208T060755Z&HW-CC-Expire=31536000000&HW-CC-Sign=6677B041772F0A2AD0F475D6EDA04E382EB1C5CD24C724F4C4D504B4AF850A4F)|
|赛事比分模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/ExVAKPBgRuCjwHzrwcU8mg/zh-cn_image_0000002801148230.png?HW-CC-KV=V1&HW-CC-Date=20261208T060755Z&HW-CC-Expire=31536000000&HW-CC-Sign=503E0627B8A90E5706C16C4EFCFE305EFCD046006E50AF1840D9133C5C5DE1CF)|
|胶囊模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/McajofxNSsiPmrVdpfqpPA/zh-cn_image_0000002829708085.png?HW-CC-KV=V1&HW-CC-Date=20261208T060755Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FBCA84462A780A9EF748FF1CED1FA58707C1EEB6BEBDBBCA390AE8489AAD965)|

