# 日志收集和诊断数据

若开发过程中遇到DevEco Studio卡顿、卡死或其他故障时，可通过如下两种方式回传日志信息，帮助DevEco Studio提升稳定性体验。
> 说明
>
> 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**方式一**

可点击**DevEco Studio** **Error** 问题弹窗中的**Send Report** ，点击**OK**后向DevEco Studio回传日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/cnakf8gCRn-fn1XHqsyB9Q/zh-cn_image_0000002793023576.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=559E7F8210982289E89A66675196C781EA763A09245AD235524598EF731B24DC)

**方式二**

1. 开发者需要开启数据采集功能，请在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Appearance & Behavior > System Settings > Data Sharing** 设置界面，勾选**Send usage statistics** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/1vJkkyZxTkesrBPet3taSQ/zh-cn_image_0000002821823521.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=55DE6B9CBFCCC679FCE330D2F3A12833A75855458A46162296967AE086919E6E)
2. 回传DevEco Studio日志信息。

   * 26.0.0及以上版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data** 或点击工具窗口右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/3cbFtrBKR6qsarz2uzj3Fw/zh-cn_image_0000002792863598.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B7F71BA8E538F03DD4B3158AA0D9A9E16061B691DFE5717C0906F0F92545857)Feedback按钮。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/FrPAMl7nTXqyq2CyEk53kg/zh-cn_image_0000002793023568.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=4007C6ABDBA143281AA657F1D17CC544A6003AC80F7725107FF90FC0074DEDB1 "单击放大")
     2. 在**Problem Description** 中填写问题描述，点击**Add** 可上传图片或视频文件，点击**View Details** 查看和选择要上传的.log文件。若需上传日志文件，请勾选**Upload DevEco Studio Logs。** 点击**Submit** ，向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/SaByBuJNTjKMpfAMx7w06A/zh-cn_image_0000002792863612.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=9346B04EB567FCDA29CC57281C6D61F9BF1F579A6053BE42DA484A23BEE52EDE)
        > 说明
        >
        > 附件和日志文件最大支持上传500MB的文件，且附件仅支持上传图片或视频文件。
   * 26.0.0以下版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data。**

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/mS_ATNf7SVCaomFl2wyXHg/zh-cn_image_0000002793023572.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=97D6E200C404CBBF482B9A2FBF3CC5E21A84154E49751253CE1DE28F3E4A4548 "单击放大")
     2. 选择.log文件后，点击**OK** 向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/LSxk_V51S3-gAYMpdL9jbw/zh-cn_image_0000002792863602.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C993B3ED7F94CF25C0F9A3381B3B900EB205CE26B3F5961CB2A705B196DC372 "单击放大")

