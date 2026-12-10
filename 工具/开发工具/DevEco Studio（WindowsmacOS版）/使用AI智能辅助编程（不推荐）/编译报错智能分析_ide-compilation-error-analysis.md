# 编译报错智能分析

当DevEco Studio构建ArkTS工程出现失败时，CodeGenie仅能够对ArkTS语法相关的错误进行智能分析，提供错误原因及修复方案，帮助开发者快速解决编译构建问题。

在DevEco Studio 6.0.2 Beta1版本，编译报错修复的交互过程进一步优化，支持编辑区显示修改前后的差异点，以及开启自动编译验证。

从DevEco Studio 6.0.2 Release版本开始，编译报错智能修复能力使用的是HarmonyOS Act智能体。

从DevEco Studio 6.1.0 Beta2开始，不支持在编辑区点击Accept/Reject来接受/拒绝AI提供的修复方案；支持使用和切换模型。

## 操作步骤

1. 如需开启编译报错智能分析和自动修复，进入**File > Settings** （macOS为****DevEco Studio > Preferences/Settings**** ）**> CodeGenie** **> General** 页面，勾选**Enable AI** **auto-fix for build errors** 和**Allow AI to modify local files for auto-fix**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/DNxoxFcpRxO8ZX5TgEwBjA/zh-cn_image_0000002821743451.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFFC85AABC90AD47BCAB345B2CE66A6352C50C5C2BCB8A2B0EC94DC1626EABEB)

2. 当ArkTS工程出现构建报错时，点击报错信息后方**Add To Chat**图标，CodeGenie将自动引用构建报错信息。

   开发者可在输入框中选择对当前报错修复任务进行补充指令，帮助开发者进行定制化修复，使修复更准确，如"当前工程为API 24工程，注意兼容性"等，点击或回车发送对话后，CodeGenie会分析该报错及开发者输入信息，并提供可能的错误原因，针对语法错误问题将参考开发者诉求，提供恰当的修复方案。

   若弹窗提醒"Please sign in to access DevEco CodeGenie"，请先登录CodeGenie后，再次点击**Add To Chat**图标查看解决方案。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/q0Cl_nUrRMyagdVSbf_IXA/zh-cn_image_0000002821823455.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4036B51FB57303223A9E6A268D6F0F2ABBE7752C77DFC1C17DC8F9FEBB60E32 "单击放大")

3. CodeGenie提供的修复方案被自动应用到代码中。

   * DevEco Studio 6.1.0 Beta2之前版本：
     * 点击编辑区**Accept** （或使用快捷键**Ctrl+Shift+Y** ），确认和接受AI提供的修复方案；点击**Reject** （或使用快捷键**Ctrl+Shift+N**）拒绝。
     * 点击右侧对话框中的**Accept All** **/Reject All** 按钮，接受或拒绝所有文件的修改；将鼠标悬浮在文件路径上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/327SCFZ7SdemPr17tKTy_w/zh-cn_image_0000002821823461.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B1132F3134B880FEC3A43B0803A0E443F8D7ECB9E21621EB00E798833D0CC96)可接受或拒绝该文件的修改。
   * DevEco Studio 6.1.0 Beta2及之后版本：
     * 点击右侧对话框中的**Accept All** **/Reject All** 按钮，接受或拒绝所有文件的修改；将鼠标悬浮在文件路径上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/7cvZ5K-HSvmhZtL-vyUnUQ/zh-cn_image_0000002793023512.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7F0BE90F9427BD0D6BDF8C24329A732FD512DE7BF223692E1D0A79F05EADD0E)可接受或拒绝该文件的修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/m2_H9oQ9TkWeXx-LiCB_Ug/zh-cn_image_0000002793023508.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DED097B4B260698F4244CEEBF5A4BC4F21FE642B6E53AC81037F77E9B186C93 "单击放大")

4. 点击**Run**编译验证，所需时间见提示，时间单位是秒。

   DevEco Studio 6.1.0 Beta2及之后版本，勾选对话问答结果中的**Auto Run** ，或者Agent中**Auto Run** ，开启自动编译验证开关。取消勾选Agent中**Auto Run**选项，关闭自动编译验证开关。

   DevEco Studio 6.1.0 Beta2之前版本，勾选对话问答结果中的**Automatically compile and verify without prompting** ，或者**File** **>** **Settings** **> CodeGenie >** **General** 中的**Allow AI to automatically run compilation verification during auto-fix** ，开启自动编译验证开关。取消勾选**File** **>** **Settings** **> CodeGenie >** **Genera** **l** 中**Allow AI to automatically run compilation verification during auto-fix**选项，关闭自动编译验证开关。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/67b0j39UTA2KMrpdwTYp5Q/zh-cn_image_0000002792863546.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=4257FFBAAC84A92311CFB018F7AB17CA8985FA34B80AAB496DF1EBBDE662D6AB)

