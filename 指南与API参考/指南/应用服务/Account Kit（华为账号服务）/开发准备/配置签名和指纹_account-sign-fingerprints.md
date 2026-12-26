# 配置签名和指纹

请参考"[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)"章节，完成以下操作步骤：

1. 创建项目和工程（如已完成，请跳过此步骤）。

2. 配置签名信息。针对开发调试场景，从DevEco Studio 26.0.0 Beta2版本开始，新增了更高效的自动签名方案，开发者可以选择以下其中一种方式进行调试阶段的应用签名。

   * [自动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto)：

     应用运行的HarmonyOS系统版本低于HarmonyOS 6.0.0(20)时，仅未成年人模式接口支持自动签名。

     应用运行的HarmonyOS系统版本为HarmonyOS 6.0.0(20)及以上时，所有接口均支持使用自动签名方式进行配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/rJddo_5wQRui64qKBkI9aQ/zh-cn_image_0000002815738810.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0BEDA4770D961AD694B647C276D618D88DD5B11C149FE1C8DF1131FA0A47258)
   * [手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)：

     所有接口均支持使用手动签名方式配置签名。
3. 添加公钥指纹。

   > 注意
   >
   > **发布阶段** ，请参考[发布应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app)，重新配置用于应用发布的签名信息、添加公钥指纹（必选）。
   * 检查是否需要配置公钥指纹：应用仅接入未成年人模式或compatibleSdkVersion>=20不需要配置公钥指纹，其他场景均需配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/GxLP16acTTqsyAUYRRNAbw/zh-cn_image_0000002815578840.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CB0A03DBC2FAE1CC2D369CE4E22E0E942C4FF27A481215CD7E99C5EF2F1282A)
   * 检查公钥指纹是否配置成功：请在HarmonyOS 开发者中心的[应用管理](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/app)中，选择对应的应用，检查是否已成功配置该应用的公钥指纹。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/fMt3tC1USDeV6FJtzQSUXg/zh-cn_image_0000002843858583.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=28C7C7B32CB1A7D43890D0A12500539F6CE445AB3BEC7D1EDDB341D0420A6D37)
   * 公钥指纹最迟会在25小时后生效。

     **（可选）** 配置公钥指纹10分钟后，您可通过修改应用工程中app.json5配置文件的versionCode触发公钥指纹生效。

     **图1** 修改前

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/ctN242wVRFS2ANzVELo7IA/zh-cn_image_0000002815578838.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EDD571EEC11C0F2CB09ECFF5820CF6DCD3719D623602CAEB541444EEF7AC0B3)

     **图2** 修改后

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/z8HAsNAFT-itDJPpFtbQaw/zh-cn_image_0000002843858581.png?HW-CC-KV=V1&HW-CC-Date=20261225T101707Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC49FED96973BE421FB09D202DE97C173F4C8D67A9E1A1CEA7BF6124BA1166DA)

