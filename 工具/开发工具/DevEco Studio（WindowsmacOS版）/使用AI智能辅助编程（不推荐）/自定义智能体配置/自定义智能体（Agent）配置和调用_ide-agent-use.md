# 自定义智能体（Agent）配置和调用

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持用户添加模型和自定义Agent，增强AI问答能力，提升AI辅助编程和分析能力。

从DevEco Studio 6.0.2 Release（6.0.2.646）开始，支持智能体切换模型和配置三方模型。

## Agent配置

1. 可以通过如下两种方式进入Agent配置页面。

   * 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/wtCswgkfQeq9j69-ARGVdg/zh-cn_image_0000002793023144.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=F32BA8A34567FA8C425E27C62BB65FC0F83D622A2238A9C0C8412DCFE1C8A91F "单击放大")按钮或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/BIiPQntiRxW9BpZyk6qVOw/zh-cn_image_0000002821823099.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7F4DA5E26946729F7A63CB5835AB858BFB7D652E4D7006D75F8D340094D8285)按钮，选择**Agent**。
   * 在输入框左下角下拉框选择**Create Agent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/qefETwsWRTWnVy0YN-DWmQ/zh-cn_image_0000002793023152.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=34C33E351A3CF2393043BA81B29C58DD9391381F484151561BAEC225850F8C87 "单击放大")

2. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/BkvH_uo4QB6qqcgzHTLSlA/zh-cn_image_0000002821823107.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=98D788F1696E2D3A82B0976020D4B550A790B9E74E03AE4B3BAA4332B1D90759 "单击放大")按钮，填写自定义Agent的相关信息。点击**Add**，将创建自定义Agent。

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/GOfCTaZvQqOqVgFZ00nCHA/zh-cn_image_0000002821743107.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B6600F117C48D4841DAFE56BA6C106E69E5F42889DE0C7C68B8EC418D665388 "单击放大")

3. 在**All Agents**下展示所有智能体。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/jtVvSrrHSqWY15oAaF5qdw/zh-cn_image_0000002821743105.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=C634E55DE1B2E598E163782B8FBC8BAE05DE45810C5510C4305D3B8FCD08B193)

4. 设置自动执行开关和白名单列表。

   * **Auto Run**：DevEco Studio 6.0.2 Beta1新增，内置工具（命令行工具除外）和MCP工具被调用过程中，自动执行的开启开关。开启时，工具被调用可自动执行和输出内容；关闭时，工具被调用需开发者授权。默认关闭。
   * **AllowList** ：DevEco Studio 6.0.2 Beta1新增，白名单列表，开启Auto Run后，白名单中的命令同样会自动执行。点击**Enter Command** 中输入命令，点击**Add**可将命令添加至白名单列表；点击命令后×，可将命令从白名单列表中删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/8CI2ecoMTHuP7Ilqlo_vlg/zh-cn_image_0000002793023154.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDD8C4F36A272DAC06B7BA43BC2D555C0E59DF9D41935A6E424538372E55F312 "单击放大")

5. 选择自定义智能体后，开发者可以切换模型，包括内置模型/默认模型（deepseek-v4-flash、glm-5.2）和三方模型（如deepseek-v4-pro）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/hwc0gZ9gSPyxE0c0Z7fuVQ/zh-cn_image_0000002792863184.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=C59988EDFE5BF1D91AC7369A3B0B4842F4E9DDDCFEFD6353A3C0D520B4D97980)

6. 点击置灰的三方模型会跳转到Service Provider配置界面（如**deepseek-chat** ），填写**API Key**字段即可添加模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/e_twNsWXSeC_fj98u3-hQA/zh-cn_image_0000002793023148.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=123B9C21D3601B17182C46BEE761DF1C612CF2E4D10D92B4CAB4A4AEA7356D04 "单击放大")

## Agent调用

1. Agent配置完成后，可以通过如下两种方式开启调用：

   * 在对话区域输入"/"调出命令，选择自定义的Agent（如**figma2code**）。从DevEco Studio 6.1.0 Beta2开始不支持。
   * 在输入框左下角HarmonyOS Ask处下拉框中选择自定义的Agent（如**figma2code**）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/q6OdWIZIQUSX2FO22hFpHA/zh-cn_image_0000002821823093.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=585F89E643D5B9ABE5036FCC67513C6BCA6A8F83E62A1783C09DA00B94AD58CE)

2. 选择自定义Agent后，在右侧可以切换模型，默认使用配置Agent时添加的模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/SZdJLnDBRQqjSPBEWmr74w/zh-cn_image_0000002821823097.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA78568A1C459AB6B5B9A48E19F8688E22A7D89EE1E5F39E5A8C2C9B8BADDB4C)

3. 根据业务需要，进行智能问答、代码生成、代码智能解读等，CodeGenie将会调用自定义Agent和选择的模型生成内容。

