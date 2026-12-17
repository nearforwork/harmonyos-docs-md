# 日志收集和诊断数据

若开发过程中遇到DevEco Studio卡顿、卡死或其他故障时，可通过如下两种方式回传日志信息，帮助DevEco Studio提升稳定性体验。
> 说明
>
> 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**方式一**

可点击**DevEco Studio** **Error** 问题弹窗中的**Send Report** ，点击**OK**后向DevEco Studio回传日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/_vqxsiSzSj-aGpIsI-QUYQ/zh-cn_image_0000002793023576.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB16541EECEED1637B127EE37158974BCD5D2BFB4EDD006292CFBB81E52CA9A2)

**方式二**

1. 开发者需要开启数据采集功能，请在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Appearance & Behavior > System Settings > Data Sharing** 设置界面，勾选**Send usage statistics** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/QKSWCrQdQvGD1wD9v8kDKg/zh-cn_image_0000002821823521.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=500C1F74B0DAC4901B48F8C5B4FF140C7DA61CD0EA520C8E631A4A0B9165D252)
2. 回传DevEco Studio日志信息。

   * 26.0.0及以上版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data** 或点击工具窗口右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/5M8aYeVQRj6-gDirHrUNUQ/zh-cn_image_0000002792863598.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=A895931C33B6CD480A800346B100B7252AF4DB4D72DF0EE65BC48E09B604EAA2)Feedback按钮。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/GOQ8h8uDSoiIugkLT_VXRg/zh-cn_image_0000002793023568.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BBA8F8EDAB9A8153D95BA558AB64BE38E1065B64F896D634C4334706F4A4400 "单击放大")
     2. 在**Problem Description** 中填写问题描述，点击**Add** 可上传图片或视频文件，点击**View Details** 查看和选择要上传的.log文件。若需上传日志文件，请勾选**Upload DevEco Studio Logs。** 点击**Submit** ，向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/TrLRh3sMTH-fZMyob9W4Mg/zh-cn_image_0000002792863612.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=94E5773081671622D7428341ABF88EE4935438DD1A11061B99B15A96357CC229)
        > 说明
        >
        > 附件和日志文件最大支持上传500MB的文件，且附件仅支持上传图片或视频文件。
   * 26.0.0以下版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data。**

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/4Za0xEmFT1K5SXg1UzPUQA/zh-cn_image_0000002793023572.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AD2F542E9A221154356EB5C82EE5ACCF3C23938841BFEF47C6B7EE7746FA928 "单击放大")
     2. 选择.log文件后，点击**OK** 向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/morR_rV4RMeGZBG9LJGooQ/zh-cn_image_0000002792863602.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA31D3D2E33905D178050A31C1114D0C788A8D3F9656FB10AFE3AE5EF065CDA0 "单击放大")

