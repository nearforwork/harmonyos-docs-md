# 日志收集和诊断数据

若开发过程中遇到DevEco Studio卡顿、卡死或其他故障时，可通过如下两种方式回传日志信息，帮助DevEco Studio提升稳定性体验。
> 说明
>
> 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**方式一**

可点击**DevEco Studio** **Error** 问题弹窗中的**Send Report** ，点击**OK**后向DevEco Studio回传日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/ing_JIHbRQy2hNIXjdamJA/zh-cn_image_0000002793023576.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF0887E86646F39CF522F1147803E86239094274FBFFA87505425C181839C47B)

**方式二**

1. 开发者需要开启数据采集功能，请在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Appearance & Behavior > System Settings > Data Sharing** 设置界面，勾选**Send usage statistics** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/JeJnr_y0Ta-qIQcEvf3Ovg/zh-cn_image_0000002821823521.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E266EAB3743DCD00AB64B6CC0B9024B171E42CDEBF5711227EB4002A7DB6FC7)
2. 回传DevEco Studio日志信息。

   * 26.0.0及以上版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data** 或点击工具窗口右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/RpRtbzyjR6KimdZU350Z4w/zh-cn_image_0000002792863598.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=425B4766723D2C181733DB8170747ECE6E3998D0B711CDA0D472C253593A347D)Feedback按钮。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/zNm8n3EtRiSiqQk5F9Lkrw/zh-cn_image_0000002793023568.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=92747E3F52C369E27E6D404894F8840FF90844F928E72AA5E6C727FD1178D425 "单击放大")
     2. 在**Problem Description** 中填写问题描述，点击**Add** 可上传图片或视频文件，点击**View Details** 查看和选择要上传的.log文件。若需上传日志文件，请勾选**Upload DevEco Studio Logs。** 点击**Submit** ，向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/BWWtRSV_RRWHzcTaK9ooYQ/zh-cn_image_0000002792863612.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E1ADCFF9B50B06593769FA634CD1E4C738EC256FDEB62C6286F6E12DD7479D6)
        > 说明
        >
        > 附件和日志文件最大支持上传500MB的文件，且附件仅支持上传图片或视频文件。
   * 26.0.0以下版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data。**

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/RcajORPtRnWPkNyzTQO__Q/zh-cn_image_0000002793023572.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFE4F967C937F2B82E5A91970D8C3F9E058BC2D273DC321678D415976F9D3FD5 "单击放大")
     2. 选择.log文件后，点击**OK** 向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/6sih4Z9jTm-c4RIVPPQEag/zh-cn_image_0000002792863602.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=A4E7FFC73C290D99F5ACAA8E85F4BD4F4B380745C7CAAF274108E342B8DEF32F "单击放大")

