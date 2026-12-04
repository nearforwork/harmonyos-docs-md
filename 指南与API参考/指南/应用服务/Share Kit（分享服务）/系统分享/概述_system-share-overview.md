# 概述

## 场景介绍

在手机设备中，分享框通过模态弹窗方式被拉起，效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/Mldq28NsRi6zbn0BLI1s4w/zh-cn_image_0000002826632885.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2AE3AC23E97689DB38387553637E06C5708ABF5C22597A44FEB2EC2D77023FA)

在2in1设备上分享框通过Popup形式展示，效果如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/F_mYyWatQrK-7J5x8e1IUQ/zh-cn_image_0000002826512943.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=9497BC1242FA94031277476732CAC26BDA202B2364B3926CDB6F725DB8C71B50)

1. 宿主应用可以分享一段文本、一个文件或一条备忘录到其他应用。

2. 宿主应用可以分享多个内容，如文本、图片等到其他应用。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/1Jb8dBFITkSPzOzo3TkOWw/zh-cn_image_0000002798152948.png?HW-CC-KV=V1&HW-CC-Date=20261130T072730Z&HW-CC-Expire=31536000000&HW-CC-Sign=D779658D03EF21F7F4075EB33839DC0F480F431E066586B2F0C8A0D9F60F1F2D)

流程说明：

1. 宿主应用构造分享数据、构造ShareController以及注册分享面板状态监听（可选）。

2. 宿主应用拉起系统分享面板。

3. 用户可选择目标设备或者应用。

4. 目标应用处理分享数据，并关闭系统分享面板。

## 设计规范

宿主应用接入系统分享时，根据不同的内容类型，应选择恰当的分享方式。详细参见：[系统分享设计指南](https://developer.huawei.com/consumer/cn/doc/design-guides/share-0000001957076313)。

