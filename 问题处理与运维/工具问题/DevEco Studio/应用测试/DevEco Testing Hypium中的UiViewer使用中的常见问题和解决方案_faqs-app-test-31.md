# DevEco Testing Hypium中的UiViewer使用中的常见问题和解决方案

## 问题现象

使用[DevEco Testing Hypium](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines#section16890204264419)插件展开UiViewer功能面板，提示"获取视频流失败，请重新选择设备进入"，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/s26j0tLHQZuFbAWR67LecA/zh-cn_image_0000002628409626.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=58C8AB97A1E1D3554D2369E60CA714B8B6E045BF5E2BD12208BE448ACCBD0E2C "点击放大")

## 背景知识

PyCharm界面右侧栏的toolWindow区域可见UiViewer标签，点击后展开UiViewer面板。UiViewer功能目前分为4个界面：设备选择界面、单设备控件查看界面、单设备投屏界面、双设备投屏界面。详情请参考[安装向导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines#section191615399595)的UiViewer功能模块。

## 问题定位

* 查看插件版本是否为Hypium的新版本。 打开PyCharm的settings->Plugins查看版本号。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/NeZhfpSeS8Gn5-0UTKeFJQ/zh-cn_image_0000002658808885.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC0AC5EB1E59D330AA36AE33742FF034CF8678E94F29C316E09F0735D4D44D99 "点击放大")
* 查看设备视频流设置。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/Ds9dy1sPTeemERTYi5zM5w/zh-cn_image_0000002628569518.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=C594138FB7C27E833B38496FCCD95A12B3E7D761218B546EAB536AEA0522735F "点击放大")

## 分析结论

* 插件版本未更新，导致投屏失败。
* 无法获取设备视频流。

## 修改建议

* 更新当前插件版本为适配Hypium新版本。 访问华为开发者联盟官网下载[DevEco Testing Hypium安装包](https://developer.huawei.com/consumer/cn/download/deveco-testing-hypium)，下载解压后找到其中的hypium-5.0.7.200.zip(请以实际版本号为准)。DevEco Testing Hypium离线安装包请参考[安装向导](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hypium-python-guidelines#section191615399595)的安装包离线安装模块。

* 使用视频流投屏模式设置。 将PyCharm的settings->DevEco Testing Hypium->UiViewer的是否使用视频流投屏模式设置为否，再重新使用插件进行手机投屏。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/AlJw-0kzTIySxkay_Lmbpw/zh-cn_image_0000002658928841.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=590A125F095126A36B9DCACB72275DA8EB7DFC7DDD025BB3F1A6D8E918555073 "点击放大")

## 常见FAQ

Q：PyCharm专业版使用DevEco Testing Hypium时，UiViewer无法看到设备如何解决？

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/cAkDrxQNSDiUXsTBkiWs9w/zh-cn_image_0000002628409628.png?HW-CC-KV=V1&HW-CC-Date=20261218T061637Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6AC8226A628C14108493D6D559514C9781CB810F70929B7B2C5EC8C01212370 "点击放大")

A：检查系统环境变量[OHOS_HDC_SERVER_PORT](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hdc#ohos_hdc_server_port)：如果电脑的8710端口已经被使用或希望使用其他端口，可以通过添加环境变量OHOS_HDC_SERVER_PORT到系统环境变量中来修改服务器进程启动时监听的端口号，设置完之后重启PyCharm。

