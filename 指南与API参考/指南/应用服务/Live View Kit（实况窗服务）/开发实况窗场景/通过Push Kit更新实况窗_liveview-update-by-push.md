# 通过Push Kit更新实况窗

## 场景介绍

本地实况窗的更新依赖于应用进程的存活，为了让实况窗在生命周期内正常完成更新和结束，我们更推荐开发者使用Push Kit实时更新实况窗状态。

通过Push Kit更新实况窗的流程如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/UBWfCegvR_StYdhaB1KnLQ/zh-cn_image_0000002834466181.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=928D7CD29502616A038DF5DE23D9E04867109E5957726722A927A4BEE8724008)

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
|基础模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/eqdbb2nwQ8ePhKQF97Xobg/zh-cn_image_0000002806146428.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=D107E4DBC7D2E008DD6DE87CB17ED3A0128563CEB823AA6E03141D4E86E94A28)|
|进度可视化模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/gBbkSEs_T6C0QzFXL4l1vg/zh-cn_image_0000002834386187.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=22FECA6686448B79D8FEE2D7BA98FDB9B345872C5245AA36FADCDAE6D182A8DA)|
|强调文本模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/vYJ7865kSUuW1xETdlsFyg/zh-cn_image_0000002805986500.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1D6516DE02455115BC6C92ECB20B2E174D0F27193BC4D2862976A8CF92D0D35)|
|左右文本模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/uz2a69HLTEucZSb8um7ARw/zh-cn_image_0000002834466183.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DF152607AA241EBF083D9905185D03BF36BC02E31346091EEBFF7B8B0DFEFC6)|
|赛事比分模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/hBQpDs_pQCaz_pt1JyRkHw/zh-cn_image_0000002806146430.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=2AFDF92F354CB41F5B7C3BD0E64FDE7B53103D3055853CD8CA597654ED12567E)|
|胶囊模板|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/_2gplOa8S4y7UGkzZ1yS7w/zh-cn_image_0000002834386189.png?HW-CC-KV=V1&HW-CC-Date=20261215T061721Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DFD50C989B684C80F9A20DBFC6F8B82634388818B7D319377BE4AB4C87D5652)|

