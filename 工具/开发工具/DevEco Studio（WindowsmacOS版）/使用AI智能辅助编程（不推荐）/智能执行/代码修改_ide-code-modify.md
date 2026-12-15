# 代码修改

CodeGenie提供代码修改能力，在**对话框内**输入需求描述，生成符合要求的代码，提升代码质量与开发效率。

在DevEco Studio 6.0.1 Beta1和Release版本，生成的代码与原文件代码可快速对比和采纳。

从DevEco Studio 6.0.2 Beta1开始，生成的内容直接被应用到代码文件中。

从DevEco Studio 6.0.2 Release开始，代码修改使用的是HarmonyOS Act智能体。

**操作步骤**

1. 选择HarmonyOS Act智能体，在对话框输入**@** 符号选择**Files** ，或点击**@** **Add Context** > **Files**，或在对话框输入文件路径，指定需要分析的代码文件。未指定代码文件时，分析当前代码文件。
2. 在对话框输入描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/vCPL_DsZRAKHcz1i_VKCsg/zh-cn_image_0000002793023314.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=145061D6D57E1CE78A2458D854D837213D9D7C00B034270C8A553C09B76D3A4C)发送。
3. 在问答区域的**Changed Files** 可以查看被修改的文件；点击**Accept All** **/Reject All** 按钮，接受或拒绝所有文件的修改；将鼠标悬浮在文件路径上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/0qOvHMbXSlyqXufIu7-l9Q/zh-cn_image_0000002821743257.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF5485B8E6E2A3D9336C9910CBC0D63D2404E024FDCAF5D69C08A08DA99BF64B)可接受或拒绝该文件的修改。
4. 点击问答区域中**Run** ，可以编译验证；开启**Auto Run** 开关，可以进行自动编译验证。Auto Run更多描述可参考[Agent配置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-use#section2075893021715)。

**示例**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/HwP68KX5TNCGLzy5UW7e7A/zh-cn_image_0000002821823255.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=E638589721233190237671B4FA1A2D19C5ED15DB1D140FDB91CE9E69991532DB "单击放大")

