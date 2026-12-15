# 编辑区对话

CodeGenie提供Inline Edit能力，支持在ArkTS文件的编辑窗口中通过自然语言进行问答，基于上下文智能生成代码片段，提升代码可读性。

从DevEco Studio 6.0.2 Beta1开始，Inline Edit支持选择三方模型，根据指定的模型生成代码。

从DevEco Studio 6.1.0 Beta1开始，Inline Edit入口名称变更为Inline Chat。

1. 当前有以下两种方式唤醒Inline Chat对话框：

   * 若未选中代码片段，在代码编辑区域右键选择**CodeGenie > Inline Chat** （或使用快捷键**Alt+I** ，macOS中为**Command+I** ）。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/NcXseHaCTfm2E17MwCSsrQ/zh-cn_image_0000002821743187.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=638BE84AB9BA9D9B22354592E670697A940567FE6E88B32BC1BAA7FDF97B811A)
   * 若选中一段代码，点击**Inline Chat（** 或使用快捷键**Alt+I** ，macOS中为**Command+I）** 浮框，如未出现浮框，请参考如下操作启用。
     * 从26.0.0 Beta1版本开始，如未出现浮框，可在**File** > **Settings** > **CodeGenie >** **Inline Chat** （macOS中为**DevEco Studio** > **Prefe** **rences/Settings** > **CodeGenie** >**Inline Chat** ）中勾选**Show inline chat floating hints**启用浮窗。
     * 从DevEco Studio 6.1.0 Release版本开始，如未出现浮框，可在**File** > **Settings** > **CodeGenie > Code Suggestion** **& Inline Chat** （macOS中为**DevEco Studio** > **Prefe** **rences/Settings** > **CodeGenie** >**Code Suggestion & Inline Chat** ）中勾选**Show inline chat floating hints**启用浮窗。
     * 从DevEco Studio 6.1.0 Beta2版本开始，如未出现浮框，可在**File** > **Settings** > **CodeGenie > Code Completion** **& Inline Chat** （macOS中为**DevEco Studio** > **Prefe** **rences/Settings** > **CodeGenie** >**Code Completion & Inline Chat** ）中勾选**Show Inline Chat tips**启用浮窗。
     * 在DevEco Studio 6.1.0 Beta2之前版本，如未出现浮框，可在**File** > **Settings** > **CodeGenie** > **Code Generation** （macOS中为**DevEco Studio** > **Prefe** **rences/Settings** > **CodeGenie** >**Code Generation** ）中取消勾选**Hide Inline Chat Overlay**选项。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/gfXjDhf3TSqfaS8Sia3vDQ/zh-cn_image_0000002821743189.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=01BC1F2DA99095EA4F5478CAB99FB2C97036298D66F9E176B0F09CBBF56F0705)

2. 选择在CodeGenie中已配置的三方模型，或者使用内置模型。三方模型配置具体请参考[模型（Model）配置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-model)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/asZRmVIbS3eePsNOqnGcdg/zh-cn_image_0000002792863280.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=B916CE2F0C1007C3051D4D96A2C87B14305DCC4F8F0377F3743507FA3B9B1B0C "单击放大")

3. 在对话框中输入代码功能描述，点击发送或在键盘输入回车，等待代码生成；或在对话框中输入"/"，选择不同的快捷指令，进行代码文件分析或生成分析报告等。内置模型从26.0.0 Beta1版本开始，支持使用快捷指令。

   快捷指令的具体操作如下：
   * 未选中代码片段，在对话框中输入"/"，在键盘输入回车或点击发送，对当前代码文件开始分析。点击**Stop Generation** ，中断本轮代码生成过程。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/gqIr8QLmSby4MPXr1ThlZw/zh-cn_image_0000002792863278.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FEF6B08949691E5963BA67885313E806058F19C9885326E002B968C2675EF05)
   * 选中一段代码，在对话框中输入"/"，选择**Parameter Validation** （参数校验）、**Code Explanation** （代码注释）、**Code Optimization** （代码优化），可输入或不输入功能描述，在键盘输入回车或点击发送后等待生成，分析报告和参数校验等结果跟模型有关。点击**Stop Generation** ，中断本轮代码生成过程。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/wQyWQnHgSSeCMNHEB0iT4g/zh-cn_image_0000002821823187.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=9020EF7AE6CFA68364A807C833AA16D6D6D8E6E50E08A87703F36A621D449141 "单击放大")

4. 生成完毕将在编辑区展示本轮生成的代码内容，并通过不同颜色体现与当前代码的对比差异。

   * 绿色区域：新生成的代码内容。
   * 蓝色区域：对现有代码进行修改的内容。
   * 红色区域：删除的代码内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/nD--AfplQ0-vvi5R7qmKlQ/zh-cn_image_0000002821823191.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=18BDA14F54DECD4A076F01C16AA80C9014D223B3B5716EE8BD90FE6F18A3B48F)
   * 点击Inline Chat对话框中**Accept All** （或使用快捷键**Alt+Enter**），接受当前生成的全部内容；
   * 点击Inline Chat对话框中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/w8p_yjFQSFGnWM4gk8KatQ/zh-cn_image_0000002821743191.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=577E95620A30D9143A83FE48077E047158D3ADFB817997E8EC5E1943B75BF12F)刷新按钮**/** **Regenerate**，将根据当前描述重新生成代码片段；
   * 点击编辑区中**Accept** （或使用快捷键**Shift+Ctrl+Y** ，macOS上为**Shift+Command+Y**），分段逐一接受并保留生成内容；
   * 点击编辑区中**Reject** （或使用快捷键**Shift+Ctrl+N** ，macOS上为**Shift+Command+N**），分段逐一拒绝并删除当前生成内容；
   * 点击**Further Edit** （或使用快捷键**Ctrl+K** ，macOS上为**Command+K**），重新进行输入，开始新一轮问答。

