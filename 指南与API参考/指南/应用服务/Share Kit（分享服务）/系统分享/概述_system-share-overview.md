# 概述

## 场景介绍

在手机设备中，分享框通过模态弹窗方式被拉起，效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/a1I9KrU4SPuBqwC3y9pGnQ/zh-cn_image_0000002834386397.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0250F6E7CC07B3C45836CCA4253C1CABFBAFD781E5FE2516D94B5A972D37F9C)

在2in1设备上分享框通过Popup形式展示，效果如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/JKeoRBcpT9-jdwHmQNU3NQ/zh-cn_image_0000002805986708.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDC4B50517C81914DCE2BB7AEE558D7532EDA13B08809E7761C0F10D554AF75B)

1. 宿主应用可以分享一段文本、一个文件或一条备忘录到其他应用。

2. 宿主应用可以分享多个内容，如文本、图片等到其他应用。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/KAcAw7LARvGkulQU43V_EQ/zh-cn_image_0000002834466391.png?HW-CC-KV=V1&HW-CC-Date=20261215T061720Z&HW-CC-Expire=31536000000&HW-CC-Sign=675CF4B8015799E090561F63AC87DA9032F056E0C4E9E7B1C589E84F60DDF449)

流程说明：

1. 宿主应用构造分享数据、构造ShareController以及注册分享面板状态监听（可选）。

2. 宿主应用拉起系统分享面板。

3. 用户可选择目标设备或者应用。

4. 目标应用处理分享数据，并关闭系统分享面板。

## 设计规范

宿主应用接入系统分享时，根据不同的内容类型，应选择恰当的分享方式。详细参见：[系统分享设计指南](https://developer.huawei.com/consumer/cn/doc/design-guides/share-0000001957076313)。

