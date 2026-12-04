# 华为分享将应用的页面分享到另一个手机后不能引导下载应用

## 问题现象

应用内点击分享，可通过华为分享将页面链接分享到其他华为手机，但是在手机收到的就是一个链接文字，而且只有WPS能打开，并不能跳转应用市场下载该应用，从应用内打开页面，方便阅读。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/tkMAaY-gT1GQvog4_tAR2Q/zh-cn_image_0000002789419845.png?HW-CC-KV=V1&HW-CC-Date=20261201T073119Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1AD09A2456FBF94141EC7A8DD430C845DC55308467B8590637F705950B63015 "点击放大")

## 定位过程

* 对端设备接收到分享内容后，会得到一个txt文本，只有WPS能打开txt文件的原因可能是手机上除了WPS，未安装其他可以打开txt文件的应用。
* 打开文本里面只有一个https链接，该链接可以用浏览器打开。 链接在手机上打开后不能直接跳转到应用市场中该应用的详情页，可能是分享的内容只是一个普通的H5页面。

## 分析结论

应用的分享功能只是分享一个包含网页链接的txt文本，并且H5页面User-Agent并没有适配HarmonyOS设备，也就无法识别并跳转应用市场。

## 修改建议

* 建议使用分享App Linking直达应用方式，目标设备接收后可直达应用。在配置App Linking服务后，宿主应用需要[通过分享面板发起分享](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/share-mobilephone-app-share)，目标应用在[应用内处理分享内容](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/share-interface-description)并跳转指定页面。
* [配置直达应用市场](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/applinking-direct-to-ag)：为提升用户未安装应用时的体验，可配置直达应用市场功能，引导用户下载安装应用。在HarmonyOS 开发者中心控制台的App Linking服务中，开启"直达应用市场"功能。配置完成后，当用户点击应用中分享的App Linking链接时，若设备未安装目标应用，系统将直接跳转至应用市场的应用详情页，支持一键下载安装。
* 当应用未安装且未配置直达应用市场时，系统会打开浏览器Web页面。Web页面可以通过UserAgent中的{OSName}和{OSVersion}字段[识别HarmonyOS系统及版本](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/web-default-useragent#如何通过user-agent来识别harmonyos操作系统中不同设备)，然后[跳转应用市场应用详情页](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/social-sharing-redirection#场景三目标应用未安装未配置直达应用市场有web页面)。

