# 应用发布选取新包时提示较低版本包，无法选择

## 问题现象

版本包上传成功后，在新版本发布选择版本包时，无法勾选新版本包，提示"该状态为较低版本包，不能选择使用"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/aHlWspdsRO6V4JR0bKWwpQ/zh-cn_image_0000002628394610.png?HW-CC-KV=V1&HW-CC-Date=20261209T083834Z&HW-CC-Expire=31536000000&HW-CC-Sign=0732928A80EAE2A62FC0B0C6B2585A3C2432DD0FAA1BE8149FB6481DC7A23435 "点击放大")

## 背景知识

[选择待发布软件包](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-app-choose-pkg-0000002278981434)：上传软件包并通过基础合法检查后，就可以从上传的版本中选择需要发布的软件包。

## 问题定位

* 查看应用当前在架版本号，为12920000。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/rwo05GJuRFCLCcjO15uwog/zh-cn_image_0000002628554500.png?HW-CC-KV=V1&HW-CC-Date=20261209T083834Z&HW-CC-Expire=31536000000&HW-CC-Sign=54CD7F3315574883A5C471BFD25C911820541ECC60C655852919E04AF5E6198C "点击放大")

* 问题现象中可以知道新上传的包版本为11940000。

## 分析结论

当前新版本包的版本号小于在架版本，HarmonyOS 开发者中心版本发布需要新包版本大于等于在架版本，所以无法选取。

## 修改建议

新包版本不能小于在架版本，打包前应将新包的版本设置大于等于在架版本。版本信息在app.json5中versionCode配置，数值大于等于在架版本数值即可。

