# 元服务编译打包时报错

## 问题现象

自签名后编译打包报错："hvigor ERROR: BundleName in the project configuration does not match that in the SigningConfigs"。

## 背景知识

HarmonyOS通过数字证书与Profile文件等签名信息来保证应用/元服务的完整性，应用/元服务在HarmonyOS 开发者中心上架前必须通过签名校验。因此，您需要使用发布证书和Profile文件对应用/元服务进行签名后才能发布。具体操作步骤请参见[元服务发布流程](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-service-debug-release)。

## 问题定位

根据错误信息可以确认，这是由于项目中配置的BundleName与签名文件中配置的应用包名不一致所致。可在[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)中查看Profile绑定的应用包名和项目中配置是否匹配，具体步骤如下：

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)，选择"证书、APP ID和Profile"。
2. 选择查看Profile中绑定的包名是否正确。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/ugfFq-yrRhegr_Due7No6Q/zh-cn_image_0000002628409402.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=537E2192C537F2BB34F039889F96BA6F519AD0C2A9AED6B26811E0D020B5EF22 "点击放大")

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/3LLeDnk-S06WDhfrReLlAQ/zh-cn_image_0000002658808671.png?HW-CC-KV=V1&HW-CC-Date=20261204T072905Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2550E5874248160CEAA57EE085D3DFC4695F41051845AE1CDB9F0167424FC36 "点击放大")
3. 如果当前Profile绑定的应用包名不符合要求，可以重新[申请发布Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-cert-0000002283336729)。

## 分析结论

配置的BundleName和签名配置中绑定的应用包名不一致，应当修改为保持一致。

## 修改建议

方案一：修改项目中配置的BundleName配置和Profile文件中保持一致。

方案二：参考[发布应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app)重新申请Profile，配置签名信息。

