# 概述

## 场景介绍

Share Kit支持Phone和PC/2in1之间的碰一碰分享。利用PC/2in1设备的屏幕感知能力，识别Phone轻碰屏幕的动作及位置，实现PC/2in1窗口级的交互。

**从6.1.0(23)版本开始，支持Phone与Tablet设备之间的碰一碰分享。支持机型的产品型号也可以参考[社区问答贴](https://developer.huawei.com/consumer/cn/forum/topic/0204230812498813456?fid=0104164651529951067)。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/Ie2u7WWbTQWnuxN3g1XYMA/zh-cn_image_0000002834466389.gif?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=4650E27950A64EE09A77EADF70C799AE80E2ED7BB938D1679FBA1B88B215B65F)

## 业务流程

* PC/2in1设备作为数据接收端

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/n0AhBShsSNW3s3-B0isyqA/zh-cn_image_0000002806146648.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC7D5DE3EF75FFA746CAAD71BA3D368FA6223AD9FF08F6A0BBC8284690FED688)
* PC/2in1设备作为数据发送端

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/ZgkyynrVQReMX1luJB2IKg/zh-cn_image_0000002834386409.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=01F4CEF2910B683F3ECBB8B59275BD81181366360B24318CA47D7122F0CA096A)

## 双向分享限制

从6.0.0(20) Beta5版本开始，手机与PC/2in1设备之间不支持双向分享。遵循以下机制：

* 当手机前台有可分享内容时，无论PC/2in1设备前台窗口是否有可分享内容，优先将手机作为发送端，PC/2in1设备作为接收端。

* 当手机前台无可分享内容且PC/2in1设备前台窗口有可分享内容时，PC/2in1设备作为发送端，手机作为接收端。

* 当手机前台和PC/2in1设备前台窗口均无可分享内容时，遵循无内容分享逻辑。

对于6.0.0(20) Beta3及之前的版本，当手机前台和PC/2in1设备前台窗口均有可分享内容时，支持双向分享（发送分享内容的同时也可接收到分享内容）。

## 使用约束

* 手机与PC/2in1设备间碰一碰分享需登录相同的华为账号。

* 仅支持直板手机或折叠手机直板态与PC/2in1屏幕碰一碰分享。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/kKBsweLHRP-szahWtHL6VA/zh-cn_image_0000002805986720.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=D038AEB80492E32D3E48A00FC006CDC9142C40A8239432D152BE54B072881D10)
* 轻碰屏幕交互约束：

  * 手机与PC/2in1屏幕俯视夹角应≤5°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/zMu0lZX1RZ2EcymZR3muRQ/zh-cn_image_0000002834466403.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=0EB084AC092D8EA4B574A1E075554ECED025C24A3C47D7B87FD29E1C210E81AE)
  * 手机与PC/2in1屏幕侧视夹角应＞35°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/SqhYu1UEQgCL0XwkixNyug/zh-cn_image_0000002806146650.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC0FC085375E879C8F3E7C0832B1F2BF592C36C3695D02A5967C288896D9247D)
  * 手机与PC/2in1屏幕正视夹角应≤25°。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/yDGAq10tS1eVjOjKnesvow/zh-cn_image_0000002834386411.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D7FC87225A0B4FC80FB1294EAA8E3B78EEE1257614FB644A1A62E578EFB0858)
  * 手机不能超出PC/2in1设备屏幕。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/EL3wQ-zOTCmw_RtwpiWpEQ/zh-cn_image_0000002805986722.png?HW-CC-KV=V1&HW-CC-Date=20261215T061723Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C545033B5C68771FC320A992C8BBC1A3FC7BD7CF2A3754077FD998928D89795)
* 支持官方手机保护壳，不支持过厚的手机外壳。

## 环境要求

* 支持的PC/2in1系统：[HarmonyOS 6.0.0 Beta1](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/overview-600#section1836613212578)及以上版本。

* 集成开发环境：[DevEco Studio 6.0.0 Beta1](https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/overview-600#section1836613212578)及以上版本。

## 代码示例

* PC/2in1作为发送端接入参考：[发送分享数据](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/knock-share-between-phones-content#发送分享数据)

* PC/2in1作为接收端接入参考：[分享内容直达应用界面](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/knock-share-pc-phones-sandbox)

