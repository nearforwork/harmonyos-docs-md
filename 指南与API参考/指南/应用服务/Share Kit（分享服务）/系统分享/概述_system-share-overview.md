# 概述

## 场景介绍

在手机设备中，分享框通过模态弹窗方式被拉起，效果如下图所示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/rxpoBEHzT4iGLFdTwJylmw/zh-cn_image_0000002815739274.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=65E81F61D67E05F7F2BA122EC7B10A14998C33A0ECEAA4B74B86643AFC478FC5)

在2in1设备上分享框通过Popup形式展示，效果如图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/_6PDQ23qQVG7V2BPlwnTHA/zh-cn_image_0000002815579304.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF7F882479820E8E06D05D4DBB78A62FB66EB6AC6703E41C0D5CB1F20F5FAB9C)

1. 宿主应用可以分享一段文本、一个文件或一条备忘录到其他应用。

2. 宿主应用可以分享多个内容，如文本、图片等到其他应用。

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/vjXSiEATTRq2EmSxmRMMqA/zh-cn_image_0000002843859047.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=E726592470A577F1F906DA6CA6352E67C6076BFAD53EA48D2760CE5CDB93B6B0)

流程说明：

1. 宿主应用构造分享数据、构造ShareController以及注册分享面板状态监听（可选）。

2. 宿主应用拉起系统分享面板。

3. 用户可选择目标设备或者应用。

4. 目标应用处理分享数据，并关闭系统分享面板。

## 设计规范

宿主应用接入系统分享时，根据不同的内容类型，应选择恰当的分享方式。详细参见：[系统分享设计指南](https://developer.huawei.com/consumer/cn/doc/design-guides/share-0000001957076313)。

