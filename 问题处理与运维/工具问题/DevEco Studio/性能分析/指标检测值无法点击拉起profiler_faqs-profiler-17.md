# 指标检测值无法点击拉起profiler

**问题现象**

报告详情页，指标检测值无法点击，如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/7q5OOqHDQBa2MNFRHHjAZQ/zh-cn_image_0000002654798183.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0D019F6F115157D34D73A407EA5D66E418EF49DB8E99F51EC3D4216FA8095CB)

预期是可以点击指标检测值并拉起profiler，如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/kBe57oKnR8uzmAGE3RmEdg/zh-cn_image_0000002624638722.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=61E96EE0C28F1253C42B937D9EE78EBE5871519BAFBBCA602B59FF3FB75CDBD2)

**问题原因**

体检卡片勾选冷启动场景，但在录制开始时未重启应用，导致堆栈抓取失败。

**解决措施**

1、建议冷启动场景，使用"手动性能冷启动体检"卡片进行检测。

2、如果是自定义卡片场景勾选"冷启动"场景，需要在录制开始时，强制重启应用，之后再进行体检。

