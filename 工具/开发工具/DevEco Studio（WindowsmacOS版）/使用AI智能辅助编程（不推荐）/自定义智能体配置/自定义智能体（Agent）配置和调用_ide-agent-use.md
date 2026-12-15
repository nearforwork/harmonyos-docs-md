# 自定义智能体（Agent）配置和调用

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持用户添加模型和自定义Agent，增强AI问答能力，提升AI辅助编程和分析能力。

从DevEco Studio 6.0.2 Release（6.0.2.646）开始，支持智能体切换模型和配置三方模型。

## Agent配置

1. 可以通过如下两种方式进入Agent配置页面。

   * 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/rGozj0IrTXCD3cohjXwtqQ/zh-cn_image_0000002793023144.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=545C2364309BA304315F3B0406B822E3BFA55D5B758D04085FE91FBD519C89C4 "单击放大")按钮或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/R4-vsFFeT0ax0F3lUG9DEA/zh-cn_image_0000002821823099.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E7E68E1DA3677AC5B26D3E53921F1638001977B1D443ECCD1BE0E4768286A96)按钮，选择**Agent**。
   * 在输入框左下角下拉框选择**Create Agent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/0hWuUQTAQlyKwzFwwUpSdQ/zh-cn_image_0000002793023152.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A5ED2639A3EABCEAF35B92F5A304C2C50C543CF308F5FC9AF75BB460C847667 "单击放大")

2. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/hMhIc5tpR16rndHuALfpEg/zh-cn_image_0000002821823107.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6C6D4BBF834B32B15569A3A64AAD06D5CB1A710F05DB2444F8C9E2C10F0A221 "单击放大")按钮，填写自定义Agent的相关信息。点击**Add**，将创建自定义Agent。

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/kAlMLKCaRIC4b_Dd784zcQ/zh-cn_image_0000002821743107.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3F476DFEF997BE8BC3FF20544064AA7C6834EB41AAE27A7A50864EA11A4AC27 "单击放大")

3. 在**All Agents**下展示所有智能体。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/r-cS7djMQUCd-1ZTuBHp7g/zh-cn_image_0000002821743105.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD5ED65F09EC6A270DD631331DCA1BF3FDB227FB78C1704A886D0567B8E1DA6F)

4. 设置自动执行开关和白名单列表。

   * **Auto Run**：DevEco Studio 6.0.2 Beta1新增，内置工具（命令行工具除外）和MCP工具被调用过程中，自动执行的开启开关。开启时，工具被调用可自动执行和输出内容；关闭时，工具被调用需开发者授权。默认关闭。
   * **AllowList** ：DevEco Studio 6.0.2 Beta1新增，白名单列表，开启Auto Run后，白名单中的命令同样会自动执行。点击**Enter Command** 中输入命令，点击**Add**可将命令添加至白名单列表；点击命令后×，可将命令从白名单列表中删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/za22QNIrTzaHv23lP8xwxQ/zh-cn_image_0000002793023154.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=680738C69C646A9FFF3797594DFE4B6A16CDEDFDC186C583205AF414FCE695AE "单击放大")

5. 选择自定义智能体后，开发者可以切换模型，包括内置模型/默认模型（deepseek-v4-flash、glm-5.2）和三方模型（如deepseek-v4-pro）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/q6l95ZxlQE6oPMiRQ8XArg/zh-cn_image_0000002792863184.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FD05C4E816AD1670A4BB8262DB50D9166A216B9FEF19B05006F07F6A9A5DE2D)

6. 点击置灰的三方模型会跳转到Service Provider配置界面（如**deepseek-chat** ），填写**API Key**字段即可添加模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/cNDNu7mJR52JM3s7HNh-xA/zh-cn_image_0000002793023148.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=B97D7A70C5826871A981302F4E6E20DB5846ADC1CC2C4B66CD09206779559D9A "单击放大")

## Agent调用

1. Agent配置完成后，可以通过如下两种方式开启调用：

   * 在对话区域输入"/"调出命令，选择自定义的Agent（如**figma2code**）。从DevEco Studio 6.1.0 Beta2开始不支持。
   * 在输入框左下角HarmonyOS Ask处下拉框中选择自定义的Agent（如**figma2code**）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/-tacUlpET32sA4yvKOhiqg/zh-cn_image_0000002821823093.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2D175BCFDD000BA4CED596FA5C6CCCEE5C608C25BD46CEF7723C3FFD948BC8D)

2. 选择自定义Agent后，在右侧可以切换模型，默认使用配置Agent时添加的模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/-8guYKiHQF6ywPAwjk49lw/zh-cn_image_0000002821823097.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EF0DD5DEA6DA50E56C41092B0C9E16CD55CE9CC01C4EA4EEEA9BFEBADD1A5FC)

3. 根据业务需要，进行智能问答、代码生成、代码智能解读等，CodeGenie将会调用自定义Agent和选择的模型生成内容。

