# 编辑区对话

CodeGenie提供Inline Edit能力，支持在ArkTS文件的编辑窗口中通过自然语言进行问答，基于上下文智能生成代码片段，提升代码可读性。

从DevEco Studio 6.0.2 Beta1开始，Inline Edit支持选择三方模型，根据指定的模型生成代码。

从DevEco Studio 6.1.0 Beta1开始，Inline Edit入口名称变更为Inline Chat。

1. 当前有以下两种方式唤醒Inline Chat对话框：

   * 若未选中代码片段，在代码编辑区域右键选择**CodeGenie > Inline Chat** （或使用快捷键**Alt+I** ，macOS中为**Command+I** ）。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/t7ZVBAvsSACd4alJYsdDMg/zh-cn_image_0000002821743187.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=951C3FEEB71CBFC81F230EF92E45F465FE306218BC869FB1E51E625D5C62171F)
   * 若选中一段代码，点击**Inline Chat（** 或使用快捷键**Alt+I** ，macOS中为**Command+I）** 浮框，如未出现浮框，请参考如下操作启用。
     * 从26.0.0 Beta1版本开始，如未出现浮框，可在**File** > **Settings** > **CodeGenie >** **Inline Chat** （macOS中为**DevEco Studio** > **Prefe** **rences/Settings** > **CodeGenie** >**Inline Chat** ）中勾选**Show inline chat floating hints**启用浮窗。
     * 从DevEco Studio 6.1.0 Release版本开始，如未出现浮框，可在**File** > **Settings** > **CodeGenie > Code Suggestion** **& Inline Chat** （macOS中为**DevEco Studio** > **Prefe** **rences/Settings** > **CodeGenie** >**Code Suggestion & Inline Chat** ）中勾选**Show inline chat floating hints**启用浮窗。
     * 从DevEco Studio 6.1.0 Beta2版本开始，如未出现浮框，可在**File** > **Settings** > **CodeGenie > Code Completion** **& Inline Chat** （macOS中为**DevEco Studio** > **Prefe** **rences/Settings** > **CodeGenie** >**Code Completion & Inline Chat** ）中勾选**Show Inline Chat tips**启用浮窗。
     * 在DevEco Studio 6.1.0 Beta2之前版本，如未出现浮框，可在**File** > **Settings** > **CodeGenie** > **Code Generation** （macOS中为**DevEco Studio** > **Prefe** **rences/Settings** > **CodeGenie** >**Code Generation** ）中取消勾选**Hide Inline Chat Overlay**选项。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/6q9N9YIqRRquRC1Zxg0IfQ/zh-cn_image_0000002821743189.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDA4420B856A9F7CD9AB5778151B916D5E70D4CC96F78FF498470E8BD766A441)

2. 选择在CodeGenie中已配置的三方模型，或者使用内置模型。三方模型配置具体请参考[模型（Model）配置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-model)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/AjNo-mTzQFyJbz5vkuh5Lg/zh-cn_image_0000002792863280.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=8545298E9B786F190CE9F5B6156E18BFA047FEC5FBB7B50F9D144C8919F2E14E "单击放大")

3. 在对话框中输入代码功能描述，点击发送或在键盘输入回车，等待代码生成；或在对话框中输入"/"，选择不同的快捷指令，进行代码文件分析或生成分析报告等。内置模型从26.0.0 Beta1版本开始，支持使用快捷指令。

   快捷指令的具体操作如下：
   * 未选中代码片段，在对话框中输入"/"，在键盘输入回车或点击发送，对当前代码文件开始分析。点击**Stop Generation** ，中断本轮代码生成过程。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/sCrZCzHNQ0OotFpX_iHEKg/zh-cn_image_0000002792863278.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA2871EC0BE0273B77FC4B5148F5895EAF3DAB7531C6D2D836702649F1FCACC6)
   * 选中一段代码，在对话框中输入"/"，选择**Parameter Validation** （参数校验）、**Code Explanation** （代码注释）、**Code Optimization** （代码优化），可输入或不输入功能描述，在键盘输入回车或点击发送后等待生成，分析报告和参数校验等结果跟模型有关。点击**Stop Generation** ，中断本轮代码生成过程。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/vwA3fUGuQY2GAOIaruFn6A/zh-cn_image_0000002821823187.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=C57ECAF25667D57EC478BA24CC0F2B15ED64F4366EC352EADF0A74248E725774 "单击放大")

4. 生成完毕将在编辑区展示本轮生成的代码内容，并通过不同颜色体现与当前代码的对比差异。

   * 绿色区域：新生成的代码内容。
   * 蓝色区域：对现有代码进行修改的内容。
   * 红色区域：删除的代码内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/HmxzjZUwTNi979r4fE4JUg/zh-cn_image_0000002821823191.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF742D8989BA7111C5D55E5A332AB57B7579A915E8D57F9DAEF6E00B3474325A)
   * 点击Inline Chat对话框中**Accept All** （或使用快捷键**Alt+Enter**），接受当前生成的全部内容；
   * 点击Inline Chat对话框中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/tD6z5Y4jTCWXJGzOF1-Lnw/zh-cn_image_0000002821743191.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=5835B4C40626B7111C3D206C01A2EC335807209831009066E8C462605D1F59D1)刷新按钮**/** **Regenerate**，将根据当前描述重新生成代码片段；
   * 点击编辑区中**Accept** （或使用快捷键**Shift+Ctrl+Y** ，macOS上为**Shift+Command+Y**），分段逐一接受并保留生成内容；
   * 点击编辑区中**Reject** （或使用快捷键**Shift+Ctrl+N** ，macOS上为**Shift+Command+N**），分段逐一拒绝并删除当前生成内容；
   * 点击**Further Edit** （或使用快捷键**Ctrl+K** ，macOS上为**Command+K**），重新进行输入，开始新一轮问答。

