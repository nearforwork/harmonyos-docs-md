# 配置签名和指纹

请先参考" **[元服务开发准备](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-dev-preparation)** "章节，完成以下操作步骤：

1. 创建元服务、使用DevEco Studio创建元服务工程（如已完成，请跳过此步骤）。

2. 配置签名信息。针对开发调试场景，从DevEco Studio 26.0.0 Beta2版本开始，新增了更高效的自动签名方案，开发者可以选择以下其中一种方式进行调试阶段的应用签名。

   * [自动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto)：

     元服务运行的HarmonyOS系统版本低于HarmonyOS 6.0.0(20)时，仅未成年人模式接口支持自动签名。

     元服务运行的HarmonyOS系统版本为HarmonyOS 6.0.0(20)及以上时，所有接口均支持使用自动签名方式进行配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/HKYmSzuORnG1_DgPeVzzzw/zh-cn_image_0000002801150438.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=DEE2399B4F86F0DFC60EA354AF59480A00C94D94540E1F8000680C57EC3FB76A)
   * [手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)：

     所有接口均支持使用手动签名方式配置签名。
3. 添加公钥指纹。

   > 注意
   >
   > **发布阶段** ，请参考[发布应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app)，重新配置用于元服务发布的签名信息、添加公钥指纹（必选）。
   * 检查是否需要配置公钥指纹：元服务仅接入未成年人模式或compatibleSdkVersion>=20不需要配置公钥指纹，其他场景均需配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/k_X9h8JyQeK4eEZP1E5NYg/zh-cn_image_0000002829710295.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=681831CAC6C4354EB005E0C47EA91D28F1CC2EA828E7D9A6F275DAA1C07A3D04)
   * 检查公钥指纹是否配置成功：请在[开发与服务](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/myProject)中选择对应的项目和元服务，检查是否已成功配置该元服务的公钥指纹。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/KApajfkzSaK16wwjh11u4g/zh-cn_image_0000002829750235.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=54AA004869E0DCE2A8A9A1D305D4AF866845A7846B8B0C8946B0DBE3D1006914)
   * 公钥指纹最迟会在25小时后生效。

     **（可选）** 配置公钥指纹10分钟后，您可通过修改元服务工程 > app.json5中的versionCode触发公钥指纹生效。

     **图1** 修改前

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/aqdP0VUoTvaZzmWdhVYvjg/zh-cn_image_0000002829710293.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=C08C89314A00377F4354E2750EA78224B153808A0D28DC7C4E9B6B5FBD21747F)

     **图2** 修改后

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/4kGDS0_tQXiLo31R-fLopg/zh-cn_image_0000002829750233.png?HW-CC-KV=V1&HW-CC-Date=20261204T123201Z&HW-CC-Expire=31536000000&HW-CC-Sign=71AA7B7B14F49ABF5A470C617008E8F090E9545E61E10DACD9F9B63C067DCEF4)

