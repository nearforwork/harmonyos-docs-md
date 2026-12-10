# 自定义智能体（Agent）配置和调用

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持用户添加模型和自定义Agent，增强AI问答能力，提升AI辅助编程和分析能力。

从DevEco Studio 6.0.2 Release（6.0.2.646）开始，支持智能体切换模型和配置三方模型。

## Agent配置

1. 可以通过如下两种方式进入Agent配置页面。

   * 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/i_yPCicTQ4GBl_vHU9L21g/zh-cn_image_0000002793023144.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=19EC7B451E8C8A71B7AB2AA59BE1E4247926AAC6692C7B4E3A3A8ADACBD6D5E1 "单击放大")按钮或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/Q_DMor4NRvC8X_UtCUBBUw/zh-cn_image_0000002821823099.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DC7C9CABB7CCAAA27DB965D92995396DAE9EC2ACA6F3683D1353118E69FB311)按钮，选择**Agent**。
   * 在输入框左下角下拉框选择**Create Agent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/NCSxeFJfReKCtWxJttqUsA/zh-cn_image_0000002793023152.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=554ED57C68CEA934765EAB7C4052FF67F56BFD44A7485689B09F7761689BDBF3 "单击放大")

2. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/ZqdIFQ06SNi3ONiKWPksKQ/zh-cn_image_0000002821823107.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=117B3066ADF17A14BBE86E2B6DFCBA9DE65EBB7EE722365880DFEEC6572BD67B "单击放大")按钮，填写自定义Agent的相关信息。点击**Add**，将创建自定义Agent。

   * **Name**：必填，自定义Agent的名称。
   * **Prompt Description**：可选，自定义Agent的提示词。
   * **MCP Tools** ：可选，添加MCP工具，具体请参考[MCP配置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-mcp)。
   * **Built-in Tools** ：可选，内置工具，包含File Manager、Terminal、Compile and Build、Web Rag、To Do、Skill、UI Verification，默认开启。

     |工具名称|说明|
     |:----------------|:-----------------------------------------------------------------------------------------------------------------------------------------|
     |File Manager|DevEco Studio 6.0.2 Beta1新增。开启后，支持读写本地的代码文件。|
     |Terminal|DevEco Studio 6.0.2 Beta1新增。开启后，在CodeGenie对话框执行命令时可自动拉起Terminal终端。|
     |Compile and Build|DevEco Studio 6.0.2 Beta1新增。开启后，支持编译与构建项目。|
     |Web Rag|DevEco Studio 6.1.0 Beta2新增。开启后，支持在问答过程中检索鸿蒙相关的资料，提升答复准确性。|
     |To Do|DevEco Studio 6.0.2 Release（6.0.2.646）新增。开启后，支持把一个复杂任务拆解成多步执行，帮助CodeGenie聚焦任务，避免遗忘任务，提升答复准确性。|
     |Skill|DevEco Studio 6.1.0 Release（6.1.0.830）新增。开启后，支持在自定义智能体中使用配置的Skill。|
     |UI Verification|26.0.0 Beta1新增。开启后，支持通过自然语言描述测试步骤，自动在HarmonyOS设备上执行UI操作并验证结果。 从26.0.0 Beta2版本开始，支持折叠、展开特性，适用于双折叠/阔折叠/三折叠的模拟器；以及支持动态效果分析（如视频是否正常播放、是否出现弹窗）。|

   * **Select Model** ：必填，选择需要使用的模型，具体请参考[模型（Model）配置](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-agent-model)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/exTLnPzgSdaap_8s9d-g4g/zh-cn_image_0000002821743107.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=C244FB68B52BA9C9F5C96CB08BC056AF9FC2E60A7CBB710192BF2A1010BE01C0 "单击放大")

3. 在**All Agents**下展示所有智能体。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5/v3/kJKldg0hTzCH-s3RiyZqTg/zh-cn_image_0000002821743105.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=6703C82B253A1206D73EA70A59133CB5C05C7B63689F9920ABF74117A123682E)

4. 设置自动执行开关和白名单列表。

   * **Auto Run**：DevEco Studio 6.0.2 Beta1新增，内置工具（命令行工具除外）和MCP工具被调用过程中，自动执行的开启开关。开启时，工具被调用可自动执行和输出内容；关闭时，工具被调用需开发者授权。默认关闭。
   * **AllowList** ：DevEco Studio 6.0.2 Beta1新增，白名单列表，开启Auto Run后，白名单中的命令同样会自动执行。点击**Enter Command** 中输入命令，点击**Add**可将命令添加至白名单列表；点击命令后×，可将命令从白名单列表中删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/esp9SRKQTP-goTPBx_6jWQ/zh-cn_image_0000002793023154.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9D76632140EB38F6DD885D11278B19B082BF185A5F38131DA8903E6341018E9 "单击放大")

5. 选择自定义智能体后，开发者可以切换模型，包括内置模型/默认模型（deepseek-v4-flash、glm-5.2）和三方模型（如deepseek-v4-pro）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/adhYWF_gRc23_wz-tVh6CQ/zh-cn_image_0000002792863184.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=87B74698241A543C1482D9BE7407BF42275030B00AA415FCF03C83DCF3E43EE1)

6. 点击置灰的三方模型会跳转到Service Provider配置界面（如**deepseek-chat** ），填写**API Key**字段即可添加模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/hkZgRXC3Q7aCClFr4UYLiQ/zh-cn_image_0000002793023148.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DC339778B258E98C5111666D100A0F9ADAF8B9BE65EDCEE1FECE5B7D671AFDD "单击放大")

## Agent调用

1. Agent配置完成后，可以通过如下两种方式开启调用：

   * 在对话区域输入"/"调出命令，选择自定义的Agent（如**figma2code**）。从DevEco Studio 6.1.0 Beta2开始不支持。
   * 在输入框左下角HarmonyOS Ask处下拉框中选择自定义的Agent（如**figma2code**）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/RAPiaucDSI6hAzgni940kQ/zh-cn_image_0000002821823093.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=934FC7A278CF1AE438320C14CF918474B43C22C2B5E5B78482D2B98D74D4FA5D)

2. 选择自定义Agent后，在右侧可以切换模型，默认使用配置Agent时添加的模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/MnA8k6NHSK-OU_TNdYXEHQ/zh-cn_image_0000002821823097.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=734001F0EDD59829D4CDA2CF774D998F4B3B521D68B081BED9C1DEB152AAF205)

3. 根据业务需要，进行智能问答、代码生成、代码智能解读等，CodeGenie将会调用自定义Agent和选择的模型生成内容。

