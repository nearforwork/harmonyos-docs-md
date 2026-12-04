# 自定义智能体（Agent）配置和调用

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持用户添加模型和自定义Agent，增强AI问答能力，提升AI辅助编程和分析能力。

从DevEco Studio 6.0.2 Release（6.0.2.646）开始，支持智能体切换模型和配置三方模型。

## Agent配置

1. 可以通过如下两种方式进入Agent配置页面。

   * 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/AfsM5O8YS7aIIi3Tpj1cIg/zh-cn_image_0000002793023144.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=534E5CBDA359FABC9963B3E99935607BB2EC9964585C49EB41A9FCA3564E68DD "点击放大")按钮或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/wNy3sAnmTtuBNeq7yawYZw/zh-cn_image_0000002821823099.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=095D3F77C7D0B9D1C3C1CB66FC64D24754D6EA4B3B4A33FD4FEED4FE42974309)按钮，选择**Agent**。
   * 在输入框左下角下拉框选择**Create Agent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/EAnhatJzSUK0eagvnOa2CQ/zh-cn_image_0000002793023152.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A6CA2F1EDFC6A430CF9CCE3576DECC8CD76631A0013D61DBF6390091C1BC5C3 "点击放大")

2. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/5PCwMR35Rvmv9kQCWjRAEQ/zh-cn_image_0000002821823107.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=198A1035A1093741DDB5317A21353EA8F47EB5C3AA8B1095A247F4E441229643 "点击放大")按钮，填写自定义Agent的相关信息。点击**Add**，将创建自定义Agent。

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/6bk3i6PPS-GfxCSK0FBF8Q/zh-cn_image_0000002821743107.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCED6CA0A986A8B522A2C5D17735FA0BA40576D83052E5401119D896CA814A18 "点击放大")

3. 在**All Agents**下展示所有智能体。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/ThyAjI3iTwOS9GfGNqYtvQ/zh-cn_image_0000002821743105.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE3434686950944B2E5175BFA3E488978969E9D3FFE121FC05EAAC9F3E91F96A)

4. 设置自动执行开关和白名单列表。

   * **Auto Run**：DevEco Studio 6.0.2 Beta1新增，内置工具（命令行工具除外）和MCP工具被调用过程中，自动执行的开启开关。开启时，工具被调用可自动执行和输出内容；关闭时，工具被调用需开发者授权。默认关闭。
   * **AllowList** ：DevEco Studio 6.0.2 Beta1新增，白名单列表，开启Auto Run后，白名单中的命令同样会自动执行。点击**Enter Command** 中输入命令，点击**Add**可将命令添加至白名单列表；点击命令后×，可将命令从白名单列表中删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/W5coDq0zQE-BHmaFRuK8AQ/zh-cn_image_0000002793023154.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=C98B17E171581C1C34C630A513B9CD75456E6FCB59EF24D063F20FEE0DDEA01B "点击放大")

5. 选择自定义智能体后，开发者可以切换模型，包括内置模型/默认模型（deepseek-v4-flash、glm-5.2）和三方模型（如deepseek-v4-pro）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/gB_Qquk6Rc6-y8VdmjzqGg/zh-cn_image_0000002792863184.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E9DA6DF03165B91EBF2B5BDB95630AA87F7239F3DB989673CD9A5023C54953E)

6. 点击置灰的三方模型会跳转到Service Provider配置界面（如**deepseek-chat** ），填写**API Key**字段即可添加模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/3LUfKzeiTNGbVh1TgO2zbw/zh-cn_image_0000002793023148.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D4A62852E582499225045287FB209D17D755D3EF0C15E7B08D0B0B71950B238 "点击放大")

## Agent调用

1. Agent配置完成后，可以通过如下两种方式开启调用：

   * 在对话区域输入"/"调出命令，选择自定义的Agent（如**figma2code**）。从DevEco Studio 6.1.0 Beta2开始不支持。
   * 在输入框左下角HarmonyOS Ask处下拉框中选择自定义的Agent（如**figma2code**）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/0ElhxO2sQ8WLbjRWI1HeGA/zh-cn_image_0000002821823093.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE3195042413917C7B771E6377D6A0E95F65C203E99777165B3378163CF532ED)

2. 选择自定义Agent后，在右侧可以切换模型，默认使用配置Agent时添加的模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/-ubp5t1bSjqQUOwZYNecUg/zh-cn_image_0000002821823097.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=836D4DC342B40D536A8C4460BCBEEF058D7538BA36B49BAA370D2CF0BD6DBBC5)

3. 根据业务需要，进行智能问答、代码生成、代码智能解读等，CodeGenie将会调用自定义Agent和选择的模型生成内容。

