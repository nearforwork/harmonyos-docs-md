# 开发者自验证

## 简介

在开发的过程中，当开发者完成所需[适配流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/adaptation-process)后，可导入提前准备好的APK应用沙箱数据，自验证HarmonyOS应用数据迁移适配结果。

在HarmonyOS应用适配完成并上架到华为应用市场之后，开发者仍需要将终端设备从HarmonyOS 4.X升级到HarmonyOS 5.0及以上版本，[端到端验证](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/e2e-verification)应用数据迁移结果。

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/mef8-pU0RSS2EBMAgl8dwg/zh-cn_image_0000002843777951.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B89D1524DF63DEAEA4A65431A0DCDCC764B1FC15411368AED63DAC5ABE879E3)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/AVeJvHfRT764J2lQpUWhfA/zh-cn_image_0000002815738162.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BD4191430025E1AC76CA716F698135F1F6878C8ABA771E3363CF8E7C02428C3)
3. 单击"复制"按钮，将数据复制到文件管理器的"下载"目录下，作为后续自验证的测试数据源。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/OlAqLXKiSJSSmmVU8KmFnA/zh-cn_image_0000002815578192.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=855D9C0395BC643B49D7F2636B6F948D2DD5AD7A9270F02F1E855DBE04721B4B) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/KbvigNLHTh2PUzxdUBk_pw/zh-cn_image_0000002843857935.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D08A5408530E0521054F11EC361957C9CC4F11E52A5FA837C4BC9A89958F571)

## HarmonyOS 5.0及以上版本模拟验证应用数据迁移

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/IbTW0dPETsihu8-l7kuzhA/zh-cn_image_0000002843777953.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4E6102C3AF94D5EB92B28138554BA2F7D09C67D4DB40F4414D202F657125B39)
3. 在"迁移工具"应用的首页，开发者通过单击"选择"按钮进入设备文件管理界面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/vM65WcQyRsGgrUcdf6J7FA/zh-cn_image_0000002815738164.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=61928CCAEC7FA533C9D66555800DF536C5CC4E1C2B1D98FF98C886F14091C436)
4. 在设备文件管理界面，单击"浏览"按钮，进入浏览手机内部存储界面。单击"我的手机"，根据之前导入数据的路径，进入手机存储的相应路径，选择需要导入的APK应用数据zip包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/Bqf3zZVyTmaS2hNxscTjBw/zh-cn_image_0000002815578194.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=F36F199A3F7FA65205F929556D44594CA09F99D28D9B5E23E8C372D9315F53A6) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/lK5qqMCKScW33zYIiV7hfg/zh-cn_image_0000002843857937.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=722F415F42B74AEE8155A9AB7D86D0A536238A21292199081D32741C856C3D0C)
5. 单击需要导入的APK应用数据zip包后，会返回"迁移调试"工具首页，已选择的需要导入的APK应用数据会显示在第一栏中。选择好需要导入的APK应用数据后，单击"请输入应用包名"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/FG3DXxImQcWKJ_1xiUGDWg/zh-cn_image_0000002843777955.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C2258DC2B63957427B64C959A53F0F9084E2BDE84D20C6B6F32AEA325A50209)
6. 输入需要验证的目标HarmonyOS应用包名，目标HarmonyOS应用会显示在"迁移调试"工具首页的第二栏中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/lqJskPpITX6FGgMxV7pSjw/zh-cn_image_0000002815738166.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=855F21176585EE5EA952E0CF22B37C474F2B299EEC93AF679EFDB7081A35EEC7)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/ARe772N2T_mj5roRGJFX0g/zh-cn_image_0000002815578196.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=47E7A285112BE2FDDC7EAE011762611791F746EDBE4940642046B27D6FA24ED4)
7. 选择需要导入的APK数据和目标HarmonyOS应用后，单击"启动迁移"按钮，开始模拟数据迁移，页面切换为数据优化界面，应用数据迁移的进度在数据迁移进度条中显示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/suCZJ7UCS6OQHQ_gejQp7w/zh-cn_image_0000002815738166.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=57DC3695ADF024F9C06F40274E3D93C4A2A7B9E5D6DDCC1C7E1C0B69F3765C73) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/DdX6F5vgSgqUf2jzU6FzJA/zh-cn_image_0000002843857939.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D455A8C01AF02A74A93612A18B6CE07FF03825BE15FBBCD1EF7D4AC5E069ED0)
8. 应用数据迁移完成之后，数据迁移进度条上方显示"已优化完成"，进度更新为100%。数据迁移成功的情况下，界面中无异常提示。单击"完成"按钮，切换回"迁移调试"工具首页，在下方的"迁移日志"版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   > 注意
   >
   > **1、此处的数据迁移成功，仅表示"备份恢复框架"接入成功，APK应用的数据成功迁移到"备份恢复框架"需要的指定目录。开发者需要通过从应用的沙箱中获取数据并解析，判断应用适配"备份恢复框架"的结果**。
   >
   > **2、单个应用数据迁移执行超过十五分钟，超过设定的单个应用最长数据迁移时间，会导致任务执行失败。开发者需要优化应用BackupExtensionAbility的代码实现，在十五分钟内完成应用数据迁移。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/iogRyA21QbKhttxJC59zLA/zh-cn_image_0000002843777957.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=376B2A9AF4274BF32EC64EF547E638D366336F643425F36022F58936B7C41EC3) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/wVYXGcVPT86QRe5sDbKZEw/zh-cn_image_0000002815738168.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=92F5FA7AFE9D445F6465DDEFDFD4383F890F0D6EAC7E3A064675AC7C144EA413)
9. 数据迁移失败的情况下，应用图标上方的状态显示"优化失败"。单击"完成"按钮，切换回"迁移工具"应用首页，在下方的"迁移日志"版块中显示详细迁移信息。result字段表示数据迁移结果，costTime字段表示数据迁移时长（单位ms）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/U5r4r5ivQY6fEZbygsI5NA/zh-cn_image_0000002815578198.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=138B74E476F6E91D53C6285229DE3149BD7388F2B0BD22E761053083F48474E1) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/xLib4AJwTEql7arnEP9v6A/zh-cn_image_0000002843857941.png?HW-CC-KV=V1&HW-CC-Date=20261225T101716Z&HW-CC-Expire=31536000000&HW-CC-Sign=6586857FF2C46C631B31417B0B60826DD10431AD5901B88A11B34197FF2C42E1)

