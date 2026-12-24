# 通过Push Kit更新实况窗

## 场景介绍

本地实况窗的更新依赖于应用进程的存活，为了让实况窗在生命周期内正常完成更新和结束，我们更推荐开发者使用Push Kit实时更新实况窗状态。

通过Push Kit更新实况窗的流程如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/IgcaKwqKT465PcbtXjCtBA/zh-cn_image_0000002812746116.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6726708293C91571A76AD99D70C8AC86F22F392F423F0C50039D2816F818FCF)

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
|基础模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/OwSbWPLgT4aIM4pfHoastA/zh-cn_image_0000002840745959.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB85ADC78FD843845047F8DD3DBE7DE3FDFA026A5949433A136031191184B488)|
|进度可视化模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/ZcbEVRRZT2agJ2gRVRcA2Q/zh-cn_image_0000002840625969.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=D33A6EFF5E50F3A9B2DB652EA7D7187E4C3B3FA569C4118E3FFF9F2B01D76CDF)|
|强调文本模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/KOvG50u6SpumNrv6YBlWPA/zh-cn_image_0000002812586114.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=867AD969BF56AF1F8A99E5DA871C953FD3C924191BD91DD1717E9625B7417EAF)|
|左右文本模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/xUW_XpwrQcWanhHHWzKfZA/zh-cn_image_0000002812746118.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=837EF8D0C07666523D372B0943499C78507E382EFEA1AF776AE867F3EFC4DC6E)|
|赛事比分模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/BhPpcCy0ST6lz9qwlJZohg/zh-cn_image_0000002840745961.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D27B6DA8C2F2C5B6EA7E74D0E5F29F00B8AEE9EEB3A79DE6EA82D4CF90D83CA)|
|胶囊模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/gS4WJj5KTw68xJX2VT_bsw/zh-cn_image_0000002840625971.png?HW-CC-KV=V1&HW-CC-Date=20261221T083056Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D94CB49D38BE24E3DE0D47185C5086D3D76D60E6970DED7F4DD889895BB9F6D)|

