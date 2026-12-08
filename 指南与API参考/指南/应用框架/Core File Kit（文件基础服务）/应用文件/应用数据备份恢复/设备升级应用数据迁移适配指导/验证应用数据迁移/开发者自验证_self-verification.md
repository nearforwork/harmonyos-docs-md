# 开发者自验证

## 简介

在开发的过程中，当开发者完成所需[适配流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/adaptation-process)后，可导入提前准备好的APK应用沙箱数据，自验证HarmonyOS应用数据迁移适配结果。

在HarmonyOS应用适配完成并上架到华为应用市场之后，开发者仍需要将终端设备从HarmonyOS升级到HarmonyOS NEXT，[端到端验证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/e2e-verification)应用数据迁移结果。

## 开发者自验证流程

### 应用沙箱数据准备

请自行构造APK应用沙箱数据，并将构造好的APK应用沙箱数据按指定格式打包成"{APK包名}.zip"。
> 说明
>
> 在打包'{APK包名}.zip'文件时，必须使用UTF-8编码格式进行压缩，否则压缩中文命名的文件时，文件名会出现乱码。

|**APK应用沙箱目录**|{APK包名}.zip目录|
|:-----------------------------------------|:-------------|
|/data/user_de/{userId}/{APK包名}/|{APK包名}/de|
|/data/user/{userId}/{APK包名}/|{APK包名}/ce|
|/data/media/{userId}/Android/data/{APK包名}/|{APK包名}/A/data|
|/data/media/{userId}/Android/obb/{APK包名}/|{APK包名}/A/obb|

打包好的"{APK包名}.zip"解压后，要满足包含一个"APK包名"根目录，根目录下包含对应沙箱目录文件夹，文件结构如下。

```text
─com.demo.demo
    ├─A
    │  ├─data
    │  └─obb
    ├─ce
    └─de
```

1. 将打包好的"{APK包名}.zip"推送到外部存储设备（U盘或者移动硬盘），连接终端设备和外部存储设备。

   > 说明
   >
   > 当前终端设备支持识别NTFS格式的外部存储设备，请使用NTFS格式的外部存储设备连接终端设备。
2. 在终端设备中，打开"文件管理"应用，长按选中外部存储设备中的"{APK包名}.zip"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/L66lmWRHQjueQUhYTStzAg/zh-cn_image_0000002801307254.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=902C870EE694A44EE207A15A240931A29737D46F52F989113C373E7E62BCCF1F)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/PPYvISbWRQWylGjunPnpOQ/zh-cn_image_0000002801147308.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=29A855D0CDFA51A267897006AA951553E004DFE7B364149EBC4DE3501091C4DC)
3. 单击"复制"按钮，将数据复制到文件管理器的"下载"目录下，作为后续自验证的测试数据源。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/6doVVFKuQqWbL1Mj-3SV6Q/zh-cn_image_0000002829707167.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5B5CB6DD27161BA55B8208628A0CB0F8B652B135E81DBE884034E25B87993CA) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/Kc_8d_rERD-jAnO-MLDl2Q/zh-cn_image_0000002829747107.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=896E24C8F2B19A46BB5BC5B9DFF1A4899BB41FA1851293F51ADC11459376FD93)

## HarmonyOS NEXT上模拟验证应用数据迁移

在应用沙箱数据准备好之后，开发者需要先完成所需[适配流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/adaptation-process)，再模拟验证应用数据迁移。

1. 安装目标HarmonyOS应用到终端设备。

   > 注意
   >
   > "迁移调试"工具"205.0.0.110"之前的版本，仅支持调试release签名的应用。
   >
   > 从"205.0.0.110"版本开始，"迁移调试"工具仅支持调试debug签名的应用。请开发者升级到最新版本，并使用debug签名的包验证。
   >
   > "迁移调试"工具版本查看方式：**设置** >**应用和元服务** >**MigrateTool** >**版本**
2. 打开迁移调试工具。迁移调试工具图标如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/okC-Hqz5TzeiBCmNVY1uqA/zh-cn_image_0000002801307256.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EEA9EE5EB5DE9467E3ECBC990E04FEB10700367BCAC068FAE701B36568CB992)
3. 在"迁移工具"应用的首页，开发者通过单击"选择"按钮进入设备文件管理界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/HwqITj2bQbC91RNJXPNk9A/zh-cn_image_0000002801147310.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=76547DF30862E0E02B181B96E910C005C0ABDE1C0E079FEA79163B095CC3514F)
4. 在设备文件管理界面，单击"浏览"按钮，进入浏览手机内部存储界面。单击"我的手机"，根据之前导入数据的路径，进入手机存储的相应路径，选择需要导入的APK应用数据zip包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/mjTlPuFMSfOE2dqtC2w2ow/zh-cn_image_0000002829707169.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=9408A384C753653ED25B998861A3ED80FD66EF2CA96F6D35BAC90F4F12F7F9D4) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/UOZ_eD9yQ4Onm4H_xyTZoQ/zh-cn_image_0000002829747109.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=60E99400F414F759564B8AEDCF1335DAB9DB04DD6E064D4D5C7E1F3DD48D4B0A)
5. 单击需要导入的APK应用数据zip包后，会返回"迁移调试"工具首页，已选择的需要导入的APK应用数据会显示在第一栏中。选择好需要导入的APK应用数据后，单击"请输入应用包名"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/uRWVYQ-SS8ymKEu_G3kp4w/zh-cn_image_0000002801307258.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1C2B8BE91392E9A520EF72F031516D497B3226FA27E29609E142382115332F5)
6. 输入需要验证的目标HarmonyOS应用包名，目标HarmonyOS应用会显示在"迁移调试"工具首页的第二栏中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/pqj_rsXGSael88Mr9cPuGw/zh-cn_image_0000002801147312.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCCB483E2EF004BF845808563215E2367956DDB419A64A87FE5B0B888FE7E1D4)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/kXPf6EYFSNGxCLcTrja6bw/zh-cn_image_0000002829707171.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=43D2A95D31CB141FDFA53CD5D1E44F31F1BE2E4A441F6F9C53653504A25FACED)
7. 选择需要导入的APK数据和目标HarmonyOS应用后，单击"启动迁移"按钮，开始模拟数据迁移，页面切换为数据优化界面，应用数据迁移的进度在数据迁移进度条中显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/lmNrqgD_SdW6-bIlP57Tvw/zh-cn_image_0000002801147312.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA9CBC9601FFF8364086A3BAC540CE639A2778FA8BDB509CFF258ECA5741E783) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/I8QglblwSg2fUGePFj9zrw/zh-cn_image_0000002829747111.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=29C763FFF3AD1CCEA9374DBC2C5BE4608481D299C3AA007B4C4B3543FA547E8B)
8. 应用数据迁移完成之后，数据迁移进度条上方显示"已优化完成"，进度更新为100%。数据迁移成功的情况下，界面中无异常提示。单击"完成"按钮，切换回"迁移调试"工具首页，在下方的"迁移日志"版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   > 注意
   >
   > **1、此处的数据迁移成功，仅表示"备份恢复框架"接入成功，APK应用的数据成功迁移到"备份恢复框架"需要的指定目录。开发者需要通过从应用的沙箱中获取数据并解析，判断应用适配"备份恢复框架"的结果**。
   >
   > **2、单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，会导致任务执行失败。开发者需要优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/BUSGo_mvQrGUC5yvVo5Dhg/zh-cn_image_0000002801307260.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=912E2C8BD3633049C96CA60B42AF129549E6C42CA45BFDA79DB4A8710BC30334) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/2D8Jm8CZSEK-1qCoKX7xcw/zh-cn_image_0000002801147314.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=00B4F718A8E37496FA1B2303FC42828E6F03E396015A3492AB5CC6F2FC47EDAD)
9. 数据迁移失败的情况下，应用图标上方的状态显示"优化失败"。单击"完成"按钮，切换回"迁移工具"应用首页，在下方的"迁移日志"版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/45ehM7ExQ46IKsb7Yv2Ukw/zh-cn_image_0000002829707173.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=15E6716A7DFDF95B55A6BE928BC456F65BAE6A8672EF9DAEA55673FFE86A847C) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/6iGMA-w8Qo6utJCXpRwphg/zh-cn_image_0000002829747113.png?HW-CC-KV=V1&HW-CC-Date=20261208T060802Z&HW-CC-Expire=31536000000&HW-CC-Sign=688E660A845F2A89F91A2BDE73C02713EC97FD70B6F174ADF76E369C8B5BB114)

