# 日志收集和诊断数据

若开发过程中遇到DevEco Studio卡顿、卡死或其他故障时，可通过如下两种方式回传日志信息，帮助DevEco Studio提升稳定性体验。
> 说明
>
> 该功能仅支持中国境内（香港特别行政区、澳门特别行政区、中国台湾除外）。

**方式一**

可点击**DevEco Studio** **Error** 问题弹窗中的**Send Report** ，点击**OK**后向DevEco Studio回传日志信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/tHZF8-V-QueTt7vEVAwYcA/zh-cn_image_0000002793023576.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=86898527ACFC5FB2376C330EB9259FCA4110C911D1615DB54C785EF1517C37BD)

**方式二**

1. 开发者需要开启数据采集功能，请在**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> Appearance & Behavior > System Settings > Data Sharing** 设置界面，勾选**Send usage statistics** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/lQRViN39SFWdcvBMHs0jRQ/zh-cn_image_0000002821823521.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D5C02260B3B82C82E197EA073215EA2A1DF1292D954450E56BC3728BEF1AAC3)
2. 回传DevEco Studio日志信息。

   * 26.0.0及以上版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data** 或点击工具窗口右侧的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/P0l01uMIRkmuXa5M92NO0Q/zh-cn_image_0000002792863598.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=471BAF5814692131C5F4AF2E218459E6C8483C47A0CD32CB695FB6FA35A61B93)Feedback按钮。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/tYIQSSSCR_ujPoTUC6Pftw/zh-cn_image_0000002793023568.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=93B803B67EC23C428CFC61D03086E0C494AF009B460BB78CA3AE3E9580ECDBBF "单击放大")
     2. 在**Problem Description** 中填写问题描述，点击**Add** 可上传图片或视频文件，点击**View Details** 查看和选择要上传的.log文件。若需上传日志文件，请勾选**Upload DevEco Studio Logs。** 点击**Submit** ，向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/ITs-tltvRoKx15Sg7jEgNg/zh-cn_image_0000002792863612.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BC3F609B0C1B312812D5304C7BF525268F0BE1EAFA3360CB4F7298996CE2359)
        > 说明
        >
        > 附件和日志文件最大支持上传500MB的文件，且附件仅支持上传图片或视频文件。
   * 26.0.0以下版本
     1. 点击菜单栏**Help > Collect Logs and Diagnostic Data。**

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/WjQzEAS3Q_SQlATS01jBOA/zh-cn_image_0000002793023572.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=527EE05156118EE71FC3F75E22F3EA99DCDFEC235BCD957183A9DA8058E0EE92 "单击放大")
     2. 选择.log文件后，点击**OK** 向DevEco Studio回传日志信息。

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/X3MHPmU0RuCelTfwWRzYcg/zh-cn_image_0000002792863602.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB61870284D39B2513A1230B309AC163D2D1457A3E8C895B5674C17DDE0A326E "单击放大")

