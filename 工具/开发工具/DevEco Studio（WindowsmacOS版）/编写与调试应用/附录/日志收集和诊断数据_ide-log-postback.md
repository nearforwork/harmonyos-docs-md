# 日志收集和诊断数据

若开发过程中遇到DevEco Studio卡顿、卡死或其他故障时，可通过如下两种方式回传日志信息，帮助DevEco Studio提升稳定性体验。
> 说明
>
> 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**方式一**

可点击**DevEco Studio** **Error** 问题弹窗中的**Send Report** ，点击**OK**后向DevEco Studio回传日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/ejKekTrwR6mEKNg_23Uq1A/zh-cn_image_0000002838711903.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=584025EC31EB19F67FA76CD2560D9E2F90E3C19431BC1B4B5FE1EE0583E24470)

**方式二**

1. 开发者需要开启数据采集功能，请在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Appearance & Behavior > System Settings > Data Sharing** 设置界面，勾选**Send usage statistics** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/ZVK1ZEQvQeS3xqlIqlsgAw/zh-cn_image_0000002838591889.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A853855267B2D36A7CBA57AAFFBB5B99B49F5665595FE0ACFBF96C63EA1FFF6F)
2. 回传DevEco Studio日志信息。

   * 26.0.0及以上版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data** 或点击工具窗口右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/Ac2GtcQwTl-jaTnLv2HnLw/zh-cn_image_0000002810591968.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3F65C5A435BC8CEEEC50D6D5E11A986D51C3D13B36C102DF9A182B8C6D03396)Feedback按钮。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/F9Z4cJnVTrGzpnViJaHnZQ/zh-cn_image_0000002810431972.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=825B296539ECB7F03982C3C221454447D1F943352D180A2DA97F73BAC32DEFCF "单击放大")
     2. 在**Problem Description** 中填写问题描述，点击**Add** 可上传图片或视频文件，点击**View Details** 查看和选择要上传的.log文件。若需上传日志文件，请勾选**Upload DevEco Studio Logs。** 点击**Submit** ，向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/pLfr2B_2SuGmI6fNFRHBqQ/zh-cn_image_0000002838711909.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=AACC50B75290864E16DDF2F45984533A90D19D77B61EE65BD7162AEE64319DF5)
        > 说明
        >
        > 附件和日志文件最大支持上传500MB的文件，且附件仅支持上传图片或视频文件。
   * 26.0.0以下版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data。**

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/aW933kR7R3aYy7Ifs5JqRg/zh-cn_image_0000002810591974.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CFB1F0A67646FD22DB9708353F124BB5D3953F1F8EA67ACC3A4ABC1B9CCE27C "单击放大")
     2. 选择.log文件后，点击**OK** 向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/sSsoh6cqQL6V69tCohWJag/zh-cn_image_0000002810431978.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDF3385CA587FA2E82EEFDA279D7DF024E57F5D21CDD6EAEE8EFC46EA3F1778D "单击放大")

