# 概述

## 场景介绍

在手机设备中，分享框通过模态弹窗方式被拉起，效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/nIqmLl-gSYCqZQjXsV4ytg/zh-cn_image_0000002810365176.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1C871CC6DAC7678AFE7F9AFD417289039BCB417B936ED3397B456E3783721B5)

在2in1设备上分享框通过Popup形式展示，效果如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/MFQDGvzdSyqprU51IvtFAQ/zh-cn_image_0000002838525075.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EA6BBE222781A1D4BDA37098B09FDDE77B430E00299887643C6CDCB146C589A)

1. 宿主应用可以分享一段文本、一个文件或一条备忘录到其他应用。

2. 宿主应用可以分享多个内容，如文本、图片等到其他应用。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/O8ZKa8nLQH2-Zr-cXuA62w/zh-cn_image_0000002810525172.png?HW-CC-KV=V1&HW-CC-Date=20261217T121131Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C99BEE03463BB0D1BFD5B454CEA670D04E80C49BB62FC3448FA758C59D8865C)

流程说明：

1. 宿主应用构造分享数据、构造ShareController以及注册分享面板状态监听（可选）。

2. 宿主应用拉起系统分享面板。

3. 用户可选择目标设备或者应用。

4. 目标应用处理分享数据，并关闭系统分享面板。

## 设计规范

宿主应用接入系统分享时，根据不同的内容类型，应选择恰当的分享方式。详细参见：[系统分享设计指南](https://developer.huawei.com/consumer/cn/doc/design-guides/share-0000001957076313)。

