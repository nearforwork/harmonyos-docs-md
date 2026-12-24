# 概述

Share Kit推出碰一碰分享，支持用户通过碰一碰发起跨端分享，可实现传输图片、共享Wi-Fi等。

## 场景介绍

* 宿主应用进入一个可以分享的界面，比如打开或者选中的一个文件、一条备忘录、一个联系人详情，或个人热点/Wi-Fi等。

* 宿主应用可以分享多个内容，如选中的多张图片等。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/8Y9SXLJJTzCAODceQC9D4g/zh-cn_image_0000002812586320.gif?HW-CC-KV=V1&HW-CC-Date=20261221T083057Z&HW-CC-Expire=31536000000&HW-CC-Sign=1198D43A5588088D89425797FBC42B7333EF8E3FE0C73F9129C7BD4B49674188)

## 业务流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/SmN_NlE8RoGtG4zxlG943A/zh-cn_image_0000002812586326.png?HW-CC-KV=V1&HW-CC-Date=20261221T083057Z&HW-CC-Expire=31536000000&HW-CC-Sign=456EC43755443613689A6A28B601A1CD6100777327CA84F2840138F1475F1488)

流程说明：

1. 宿主应用注册碰一碰分享事件，并与亮屏且解锁的对端设备碰一碰。

2. 宿主应用发现设备，调用碰一碰分享事件回调，在回调事件中构造分享数据并发送。

3. 目标设备接收并处理分享数据。

4. 宿主应用解除注册碰一碰分享事件。

## 使用约束

手机应用发起碰一碰分享时，双端设备需要在**亮屏、且解锁**的状态下并且都已开启华为分享服务（系统默认开启），设备顶部轻碰即可触发。如果用户已手动关闭华为分享服务开关，轻碰事件触发时，用户会接收到系统通知提示开启。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/Eb0evJbFRsmOK6gBrPNt0A/zh-cn_image_0000002812746330.png?HW-CC-KV=V1&HW-CC-Date=20261221T083057Z&HW-CC-Expire=31536000000&HW-CC-Sign=41965DF5FDE51B9F37679BD9FB1082AEBD9D7AA919689FD3B484078D56463C2C)

Share Kit的处理机制：

* 任意一端设备不支持碰一碰能力时，轻碰无任何响应。

* 宿主应用无法获得分享结果，Share Kit会通过系统通知消息告知用户对端接收或拒绝。

## 环境要求

* 支持的手机系统：[HarmonyOS NEXT Release](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/overview-500#section62333015377)及以上版本，可使用[canIUse](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-syscap#caniuse)判断系统能力是否支持。

  ```typescript
  if (canIUse('SystemCapability.Collaboration.HarmonyShare')) {
    // 支持一碰分享的能力.
  }
  ```

* 集成开发环境：[DevEco Studio NEXT Beta1](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/overview-500#section1457031563711)及以上版本。

