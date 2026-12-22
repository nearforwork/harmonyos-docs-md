# Map Kit使用报错1002600003如何解决

**Q：使用地图显示、地点搜索、逆地理编码、路径规划、地图选点等功能时，报错1002600003："App authentication failed."，如何解决？**

**A**：1002600003错误码表示应用身份校验失败。

常见原因：

1. 未开通地图服务。使用@kit.MapKit的[map（地图显示功能）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-map)、[navi（路径规划）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-navi-api)、[sceneMap（场景化控件）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-scenemap)、[site（地点搜索）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-site)、[staticMap（静态图）](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/map-staticmap)能力，均需要应用开通地图服务，参见[开通地图服务](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/map-config-agc#开通地图服务)章节，通过DevEco Studio或HarmonyOS 开发者中心网站开通地图服务，并进行签名。
2. 在HarmonyOS 开发者中心网站开通地图服务后，未重新生成Profile文件进行重新签名。在HarmonyOS 开发者中心网站重新生成[调试Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-profile-0000002248181278)或[发布Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-profile-0000002248341090)文件，重新[配置签名](https://developer.huawei.com/consumer/cn/doc/doccenter-deveco-studio/ide-signing)。
3. 如果使用HarmonyOS 5.0.2(14)及以前版本，请检查client_id或公钥指纹配置不正确。参见[1002600003 应用身份校验失败](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-map#section1002600003-应用身份校验失败)指导中处理步骤1-4解决。
4. 工程级build-profile.json5文件中signingConfigs的name与products中signingConfig不匹配，导致签名无效。在DevEco Studio中打开工程级[build-profile.json5](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-build-profile-app#section45865492619)文件，将products中signingConfig的值修改为与signingConfigs中name保持一致。

