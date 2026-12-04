# 配置签名和指纹

请先参考" **[元服务开发准备](https://developer.huawei.com/consumer/cn/doc/atomic-guides/atomic-dev-preparation)** "章节，完成以下操作步骤：

1. 创建元服务、使用DevEco Studio创建元服务工程（如已完成，请跳过此步骤）。

2. 配置签名信息。针对开发调试场景，从DevEco Studio 26.0.0 Beta2版本开始，新增了更高效的自动签名方案，开发者可以选择以下其中一种方式进行调试阶段的应用签名。

   * [自动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-auto)：

     元服务运行的HarmonyOS系统版本低于HarmonyOS 6.0.0(20)时，仅未成年人模式接口支持自动签名。

     元服务运行的HarmonyOS系统版本为HarmonyOS 6.0.0(20)及以上时，所有接口均支持使用自动签名方式进行配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/v-CfIyd8QpuKxevZXWxl8g/zh-cn_image_0000002797058342.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=12392D0C59BFFEDFE475BAF210167589B767995248DC1FF28347C18178671769)
   * [手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)：

     所有接口均支持使用手动签名方式配置签名。
3. 添加公钥指纹。

   > 注意
   >
   > **发布阶段** ，请参考[发布应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app)，重新配置用于元服务发布的签名信息、添加公钥指纹（必选）。
   * 检查是否需要配置公钥指纹：元服务仅接入未成年人模式或compatibleSdkVersion>=20不需要配置公钥指纹，其他场景均需配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/mv_S8z1QTXe-04Ucz9v2RQ/zh-cn_image_0000002796898404.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F5E91D148BF4D234DC37242CA927D16B6A3779853A8825941EC2C28D7ADE0FA)
   * 检查公钥指纹是否配置成功：请在[开发与服务](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html#/myProject)中选择对应的项目和元服务，检查是否已成功配置该元服务的公钥指纹。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/dyHLUms0SoeqRRmk17yrmQ/zh-cn_image_0000002825418363.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBCD16CD8A6B4FC3D948DA1284AC7729578382C8E5292D678BAA79C842977A95)
   * 公钥指纹最迟会在25小时后生效。

     **（可选）** 配置公钥指纹10分钟后，您可通过修改元服务工程 > app.json5中的versionCode触发公钥指纹生效。

     **图1** 修改前

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/zDCWeMLGQACbjEYiYKec0A/zh-cn_image_0000002825418361.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=92A4D0F47C9A496A501D1AB6AE92886D427E99A9193B47BF07801DFA608E0F5C)

     **图2** 修改后

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/DARTftpbSm6Qhas57hgM3g/zh-cn_image_0000002825338339.png?HW-CC-KV=V1&HW-CC-Date=20261127T071531Z&HW-CC-Expire=31536000000&HW-CC-Sign=E629D0E31F133D53AC68DA82D12553A0C293EED1C33CDD53D2A62BA73ACFE0F9)

