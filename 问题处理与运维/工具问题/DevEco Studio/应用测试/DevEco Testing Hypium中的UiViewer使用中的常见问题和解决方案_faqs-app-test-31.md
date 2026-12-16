# DevEco Testing Hypium中的UiViewer使用中的常见问题和解决方案

## 问题现象

使用[DevEco Testing Hypium](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines#section16890204264419)插件展开UiViewer功能面板，提示"获取视频流失败，请重新选择设备进入"，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/s26j0tLHQZuFbAWR67LecA/zh-cn_image_0000002628409626.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=499155F9E4EF82139405BA61AE55096FC8A410F73E0AA25F55C729D13C3BDDE0 "点击放大")

## 背景知识

PyCharm界面右侧栏的toolWindow区域可见UiViewer标签，点击后展开UiViewer面板。UiViewer功能目前分为4个界面：设备选择界面、单设备控件查看界面、单设备投屏界面、双设备投屏界面。详情请参考[安装向导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines#section191615399595)的UiViewer功能模块。

## 问题定位

* 查看插件版本是否为Hypium的新版本。 打开PyCharm的settings->Plugins查看版本号。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/NeZhfpSeS8Gn5-0UTKeFJQ/zh-cn_image_0000002658808885.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=A765A3492BC5E63B366F26B67E1AEEBAB5497E9B04FB6F90F518AB918E83F2AE "点击放大")
* 查看设备视频流设置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/Ds9dy1sPTeemERTYi5zM5w/zh-cn_image_0000002628569518.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4DDD62B6497B11483DEC65576C8BAEF0DA9253B5B2A9723B41266071519A23F "点击放大")

## 分析结论

* 插件版本未更新，导致投屏失败。
* 无法获取设备视频流。

## 修改建议

* 更新当前插件版本为适配Hypium新版本。 访问华为开发者联盟官网下载[DevEco Testing Hypium安装包](https://developer.huawei.com/consumer/cn/download/deveco-testing-hypium)，下载解压后找到其中的hypium-5.0.7.200.zip(请以实际版本号为准)。DevEco Testing Hypium离线安装包请参考[安装向导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines#section191615399595)的安装包离线安装模块。

* 使用视频流投屏模式设置。 将PyCharm的settings->DevEco Testing Hypium->UiViewer的是否使用视频流投屏模式设置为否，再重新使用插件进行手机投屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/AlJw-0kzTIySxkay_Lmbpw/zh-cn_image_0000002658928841.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=84679C95733CBB19129713D3FB179CDDD50ADF1E827DB9D5634D08621B0A4CC6 "点击放大")

## 常见FAQ

Q：PyCharm专业版使用DevEco Testing Hypium时，UiViewer无法看到设备如何解决？

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/cAkDrxQNSDiUXsTBkiWs9w/zh-cn_image_0000002628409628.png?HW-CC-KV=V1&HW-CC-Date=20261216T093754Z&HW-CC-Expire=31536000000&HW-CC-Sign=34D97EEEAF6165EE2023BF5D7D6C0170C43AF89A337D80A617E1792E22F5A967 "点击放大")

A：检查系统环境变量[OHOS_HDC_SERVER_PORT](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc#ohos_hdc_server_port)：如果电脑的8710端口已经被使用或希望使用其他端口，可以通过添加环境变量OHOS_HDC_SERVER_PORT到系统环境变量中来修改服务器进程启动时监听的端口号，设置完之后重启PyCharm。

