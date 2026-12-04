# 向用户申请单次授权

基于授权最小化原则，防止应用获取和滥用用户数据。针对部分应用敏感权限，在弹窗向用户申请授权时，新增"允许本次使用"的授权选项。

开发者在开发应用时，无需额外配置，仍然调用requestPermissionsFromUser()[向用户申请授权](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/request-user-authorization)。系统会根据该能力[支持的权限](#支持范围)，弹出对应的弹窗。

授权弹窗如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/jCrMJ4z2TcyPxIYXT2RW9Q/zh-cn_image_0000002826511973.png?HW-CC-KV=V1&HW-CC-Date=20261202T085835Z&HW-CC-Expire=31536000000&HW-CC-Sign=93621C00CA0F5A89D487AE5D0A25B66BA6F946DB41535C9299BD5463581E809F)

同时，用户可以在"设置"中修改授权。修改路径：设置 > 隐私 > 权限管理 > 应用 > 目标应用 > 位置信息。

## 支持范围

当前仅支持以下权限，当应用向用户申请这些权限时，弹窗将显示"允许本次使用"的选项；在设置中修改这些权限时，系统将显示"每次询问"的选项。

* 剪贴板：["ohos.permission.READ_PASTEBOARD"](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions#ohospermissionread_pasteboard)
* 模糊位置：["ohos.permission.APPROXIMATELY_LOCATION"](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all-user#ohospermissionapproximately_location)
* 位置：["ohos.permission.LOCATION"](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all-user#ohospermissionlocation)
* 后台位置：["ohos.permission.LOCATION_IN_BACKGROUND"](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/permissions-for-all-user#ohospermissionlocation_in_background)

## 使用限制

* 当用户点击"允许本次使用"按钮后，应用将获得临时权限。

  * 当应用切换至前台、应用展开卡片且处于当前屏幕可见即[卡片可见](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-ui-widget-lifecycle)或者[设置后台长时任务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/continuous-task)的时候（当前仅支持定位导航长时任务），应用的临时权限会一直保持。

    其他情况下启动计时器，十秒后取消临时权限。若需再次获取，必须重新授予。
  * 当应用切换到后台，开始十秒计时，如果在计时期间，应用处于卡片可见状态或者设置了后台长时任务，计时停止。

    当卡片不再可见或长时任务结束时，再次启动十秒计时，计时结束后，取消临时授权。

    如下图样例所示，小艺建议处于卡片可见状态：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/QAYd0dfdSR21fmcTilN44g/zh-cn_image_0000002798151974.png?HW-CC-KV=V1&HW-CC-Date=20261202T085835Z&HW-CC-Expire=31536000000&HW-CC-Sign=07E0F2BDA8B4ECA46FB89435F1303EB881764C8720E122BC4EC703E970DB1307)
* 当用户在权限设置中选择"每次询问"时，应用将获得模糊位置和位置临时权限。取消临时授权的操作与此相同。

