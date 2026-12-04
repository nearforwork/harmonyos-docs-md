# 编辑区对话

CodeGenie提供Inline Edit能力，支持在ArkTS文件的编辑窗口中通过自然语言进行问答，基于上下文智能生成代码片段，提升代码可读性。

从DevEco Studio 6.0.2 Beta1开始，Inline Edit支持选择三方模型，根据指定的模型生成代码。

从DevEco Studio 6.1.0 Beta1开始，Inline Edit入口名称变更为Inline Chat。

1. 当前有以下两种方式唤醒Inline Chat对话框：

   * 若未选中代码片段，在代码编辑区域右键选择**CodeGenie > Inline Chat** （或使用快捷键**Alt+I** ，macOS中为**Command+I** ）。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/wkCExM_PTPif_Vpu6JTq2A/zh-cn_image_0000002821743187.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1740356D9BF1E9E4C0C5B9A69DB5435FD9D54CFA6B2656303F10966648C5A07B)
   * 若选中一段代码，点击**Inline Chat（** 或使用快捷键**Alt+I** ，macOS中为**Command+I）** 浮框，如未出现浮框，请参考如下操作启用。
     * 从26.0.0 Beta1版本开始，如未出现浮框，可在**File** > **Settings** > **CodeGenie >** **Inline Chat** （macOS中为**DevEco Studio** > **Prefe** **rences/Settings** > **CodeGenie** >**Inline Chat** ）中勾选**Show inline chat floating hints**启用浮窗。
     * 从DevEco Studio 6.1.0 Release版本开始，如未出现浮框，可在**File** > **Settings** > **CodeGenie > Code Suggestion** **& Inline Chat** （macOS中为**DevEco Studio** > **Prefe** **rences/Settings** > **CodeGenie** >**Code Suggestion & Inline Chat** ）中勾选**Show inline chat floating hints**启用浮窗。
     * 从DevEco Studio 6.1.0 Beta2版本开始，如未出现浮框，可在**File** > **Settings** > **CodeGenie > Code Completion** **& Inline Chat** （macOS中为**DevEco Studio** > **Prefe** **rences/Settings** > **CodeGenie** >**Code Completion & Inline Chat** ）中勾选**Show Inline Chat tips**启用浮窗。
     * 在DevEco Studio 6.1.0 Beta2之前版本，如未出现浮框，可在**File** > **Settings** > **CodeGenie** > **Code Generation** （macOS中为**DevEco Studio** > **Prefe** **rences/Settings** > **CodeGenie** >**Code Generation** ）中取消勾选**Hide Inline Chat Overlay**选项。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/KeN8_UhZTVaGRXf7kJvwRA/zh-cn_image_0000002821743189.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=4738623D2B25D088EDA72454DE1473E9E92F51B54C858029CF4A05F98E9C3722)

2. 选择在CodeGenie中已配置的三方模型，或者使用内置模型。三方模型配置具体请参考[模型（Model）配置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-model)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/CfJVMZfeSH2yhSLkvs96eA/zh-cn_image_0000002792863280.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F9C0BD2379229C72C49B1AEACD3EB59634C2AA2986B87CAAEA2F849803A37AC "点击放大")

3. 在对话框中输入代码功能描述，点击发送或在键盘输入回车，等待代码生成；或在对话框中输入"/"，选择不同的快捷指令，进行代码文件分析或生成分析报告等。内置模型从26.0.0 Beta1版本开始，支持使用快捷指令。

   快捷指令的具体操作如下：
   * 未选中代码片段，在对话框中输入"/"，在键盘输入回车或点击发送，对当前代码文件开始分析。点击**Stop Generation** ，中断本轮代码生成过程。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/QnS1LDzZRYmJDJZY6hR7Jg/zh-cn_image_0000002792863278.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAEEA15717D7628E691117AFD09C817FFB93D8D8A73E10030F4FCFD1C8653F34)
   * 选中一段代码，在对话框中输入"/"，选择**Parameter Validation** （参数校验）、**Code Explanation** （代码注释）、**Code Optimization** （代码优化），可输入或不输入功能描述，在键盘输入回车或点击发送后等待生成，分析报告和参数校验等结果跟模型有关。点击**Stop Generation** ，中断本轮代码生成过程。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/uIY3ZFc3Q6WYOd9Y713aig/zh-cn_image_0000002821823187.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D68AE958097C1AF3072263B322914C48D87FE77102E762982110D5BF8359DBC "点击放大")

4. 生成完毕将在编辑区展示本轮生成的代码内容，并通过不同颜色体现与当前代码的对比差异。

   * 绿色区域：新生成的代码内容。
   * 蓝色区域：对现有代码进行修改的内容。
   * 红色区域：删除的代码内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/Yf3gzzEmSzeQvVhqiQ1q4g/zh-cn_image_0000002821823191.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE2F94710F6260F6DCC935C447A049D4FFED1868F9B15B0F815625323C7BFBB0)
   * 点击Inline Chat对话框中**Accept All** （或使用快捷键**Alt+Enter**），接受当前生成的全部内容；
   * 点击Inline Chat对话框中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/F2iPC_jHTgS_AoykDUOlvw/zh-cn_image_0000002821743191.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF6EA78D7073483D88A772AEE6B8B5C58561345334D30422C3E611E54D6337BE)刷新按钮**/** **Regenerate**，将根据当前描述重新生成代码片段；
   * 点击编辑区中**Accept** （或使用快捷键**Shift+Ctrl+Y** ，macOS上为**Shift+Command+Y**），分段逐一接受并保留生成内容；
   * 点击编辑区中**Reject** （或使用快捷键**Shift+Ctrl+N** ，macOS上为**Shift+Command+N**），分段逐一拒绝并删除当前生成内容；
   * 点击**Further Edit** （或使用快捷键**Ctrl+K** ，macOS上为**Command+K**），重新进行输入，开始新一轮问答。

