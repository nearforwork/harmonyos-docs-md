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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/JhBNZWZvTIasXKiPx3TuwQ/zh-cn_image_0000002798151840.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=195A8E3F0C283656B349800DDD7215487F165C6E4803F61598FB058C674F108A)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/Md0iebdnQcazbc9p_91STA/zh-cn_image_0000002797991910.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=84055DDF0E9A521F57DFC6480E42F1EFB94CD3C173B44095219A3A21F91A5846)
3. 单击"复制"按钮，将数据复制到文件管理器的"下载"目录下，作为后续自验证的测试数据源。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/0jMnADdxTSqrFa4GJTtsUQ/zh-cn_image_0000002826631781.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=FAF66B860C956C916FD89B2DA2170D799AD71702B00407FDA666CFB40172BA32) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/PWCqOTtGRKaNUFH9wf3xXQ/zh-cn_image_0000002826511839.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=50FA09E050DE8111E94F4F029325CFD7F5EB29A097E4EA231A117D60E2C6AF59)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/LUoALqmbS2qISdH3U3MfMA/zh-cn_image_0000002798151842.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAE26AEA3590454483C71958E3824271D05DBAF0784EC6BBD40B657943EE0F61)
3. 在"迁移工具"应用的首页，开发者通过单击"选择"按钮进入设备文件管理界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/eeOslBq9RnG15eS8E1FReA/zh-cn_image_0000002797991912.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=77E5340DF7658AD1BE3D32E3514AA4CBD24133A3091AE003C94BD2006F263C09)
4. 在设备文件管理界面，单击"浏览"按钮，进入浏览手机内部存储界面。单击"我的手机"，根据之前导入数据的路径，进入手机存储的相应路径，选择需要导入的APK应用数据zip包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/mTFaWXsnS4iEnJeDK3fsfw/zh-cn_image_0000002826631783.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0774639C97E8340E9AFB97B0FD860105BE0110A4F77420BB416455303F328CB) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/9UEPFSCDSYmAZCXZPaXqfg/zh-cn_image_0000002826511841.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B3C695645481EC78641421BE9B1A299D6A9C5BA0DD67857162ADB9A9E1C5541)
5. 单击需要导入的APK应用数据zip包后，会返回"迁移调试"工具首页，已选择的需要导入的APK应用数据会显示在第一栏中。选择好需要导入的APK应用数据后，单击"请输入应用包名"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/c5Z11_ngTmaWOTTAntJSrg/zh-cn_image_0000002798151844.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=24043F477DC1BB02D8A39867B4D6B0813EA874A7B7D6DE1B8D3736E130EC78DB)
6. 输入需要验证的目标HarmonyOS应用包名，目标HarmonyOS应用会显示在"迁移调试"工具首页的第二栏中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/IQNukCQORVKuFj0pM3G9XQ/zh-cn_image_0000002797991914.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F5E31D10B7D2CC6651ED2C9E3FD0999C16F8C817BA8AEDC4E16990DB8433252)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/ITBwIBH5QYCRehypULy_tQ/zh-cn_image_0000002826631785.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D2BD499D5D8E7A9A109C7D4807D87D4128743FB4167CBE939DF1EB0D7A7E1CC)
7. 选择需要导入的APK数据和目标HarmonyOS应用后，单击"启动迁移"按钮，开始模拟数据迁移，页面切换为数据优化界面，应用数据迁移的进度在数据迁移进度条中显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/XAboOKC8T-qsGIsHhHqyLw/zh-cn_image_0000002797991914.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=E86940B378528813CFAFDB2452C88DA4C62EBC029F70E890B0AB553EF55D66F6) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/HTuuD8WgR8uP-fDva6r1OQ/zh-cn_image_0000002826511843.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA0A2211848AA443AC3148A38D31AF2E1B4735175CE77C32751010C77999F2C4)
8. 应用数据迁移完成之后，数据迁移进度条上方显示"已优化完成"，进度更新为100%。数据迁移成功的情况下，界面中无异常提示。单击"完成"按钮，切换回"迁移调试"工具首页，在下方的"迁移日志"版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   > 注意
   >
   > **1、此处的数据迁移成功，仅表示"备份恢复框架"接入成功，APK应用的数据成功迁移到"备份恢复框架"需要的指定目录。开发者需要通过从应用的沙箱中获取数据并解析，判断应用适配"备份恢复框架"的结果**。
   >
   > **2、单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，会导致任务执行失败。开发者需要优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/_dR-SK86SoWxMAM93oCJGQ/zh-cn_image_0000002798151846.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECB91829C5913292B626CC0E6DC55A596CDDBB4CAE4C854A55A474C8270674A1) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/idWM23OLQ3ei8Z85Of-WaA/zh-cn_image_0000002797991916.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=20727C1214F6C6D6945AB9AABE8D9F3DD9123D7497D53A7B6706225C6140D553)
9. 数据迁移失败的情况下，应用图标上方的状态显示"优化失败"。单击"完成"按钮，切换回"迁移工具"应用首页，在下方的"迁移日志"版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/gZcFkvB9QKS2q4_zIlqZsQ/zh-cn_image_0000002826631787.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=9695DD5A86286F9A24A7F175748ADFD0B6AC31A39835FE48202DF26BF9CC2FAA) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/DdV682ywStKgpYMx42vWAA/zh-cn_image_0000002826511845.png?HW-CC-KV=V1&HW-CC-Date=20261130T072740Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8B49C08A66E6F210EC0153A2D1FCB8EBD4A0D13E8F0487A3E4108B41965F5A8)

