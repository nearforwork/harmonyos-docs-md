# 概述

## 场景介绍

在手机设备中，分享框通过模态弹窗方式被拉起，效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/XO3RaRhOSS-BUVHJ0F6Lvw/zh-cn_image_0000002840626177.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=713802B0742390675FC5E065A956CDCE2B4BC4C8FE01DC2891287BD9153D27D7)

在2in1设备上分享框通过Popup形式展示，效果如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/F9uk4Ou2S_W7PXWD46PQbg/zh-cn_image_0000002812586322.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=75E6ACF5C3B3225B878495F967FCBD13922157CCA5CFD82D688BCBF01015382C)

1. 宿主应用可以分享一段文本、一个文件或一条备忘录到其他应用。

2. 宿主应用可以分享多个内容，如文本、图片等到其他应用。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/FrAlACMQToSxSYmfmD1iAg/zh-cn_image_0000002812746326.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=14AC56652148B3DFB34A7C0383D10A1CA8C82130A5272575D29F631723B94621)

流程说明：

1. 宿主应用构造分享数据、构造ShareController以及注册分享面板状态监听（可选）。

2. 宿主应用拉起系统分享面板。

3. 用户可选择目标设备或者应用。

4. 目标应用处理分享数据，并关闭系统分享面板。

## 设计规范

宿主应用接入系统分享时，根据不同的内容类型，应选择恰当的分享方式。详细参见：[系统分享设计指南](https://developer.huawei.com/consumer/cn/doc/design-guides/share-0000001957076313)。

