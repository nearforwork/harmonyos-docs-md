# 自定义智能体（Agent）配置和调用

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持用户添加模型和自定义Agent，增强AI问答能力，提升AI辅助编程和分析能力。

从DevEco Studio 6.0.2 Release（6.0.2.646）开始，支持智能体切换模型和配置三方模型。

## Agent配置

1. 可以通过如下两种方式进入Agent配置页面。

   * 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/j8NjN0xWR9CtRiTEHaHCKg/zh-cn_image_0000002793023144.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=0440A71B41876A94D26B8AA101A9AFF091E18D4A370645457A3C8A1C74442613 "单击放大")按钮或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/3yFQkq3yTEaHckmp8mPRGw/zh-cn_image_0000002821823099.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=C098E1EABC0B336ACEAA8CDF984120F184477572FC9D47BD21F5AE64B170E11E)按钮，选择**Agent**。
   * 在输入框左下角下拉框选择**Create Agent**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/Upv7K9FWQSOG-7wIdTBV9g/zh-cn_image_0000002793023152.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD4FCF3462D6D099DDEDC125D897B26B1AB07B0232A67769C4531A356EB16B62 "单击放大")

2. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/dZHt6ICQSOCUdwizEYReyQ/zh-cn_image_0000002821823107.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=7ABA7AB2A14E6F9E6C9B7BEEF57042E5C3FE135115FAAEF6C60EA697C04437E1 "单击放大")按钮，填写自定义Agent的相关信息。点击**Add**，将创建自定义Agent。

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/5lTYUIzwRmirRwWXEcV7Ag/zh-cn_image_0000002821743107.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=4101322BED818485FD3D657F0235AA0937D08AAFBAAC291D5FE14E310FD70E09 "单击放大")

3. 在**All Agents**下展示所有智能体。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/9NOSnrsPQbiXaiCdPTIYmQ/zh-cn_image_0000002821743105.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC47300A3AEB5A14337FF65F320396D5DAACE668DAD5061FF8B5ECC5B58F9124)

4. 设置自动执行开关和白名单列表。

   * **Auto Run**：DevEco Studio 6.0.2 Beta1新增，内置工具（命令行工具除外）和MCP工具被调用过程中，自动执行的开启开关。开启时，工具被调用可自动执行和输出内容；关闭时，工具被调用需开发者授权。默认关闭。
   * **AllowList** ：DevEco Studio 6.0.2 Beta1新增，白名单列表，开启Auto Run后，白名单中的命令同样会自动执行。点击**Enter Command** 中输入命令，点击**Add**可将命令添加至白名单列表；点击命令后×，可将命令从白名单列表中删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/yiC1VUGNRECosCjIwIZfGQ/zh-cn_image_0000002793023154.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BB498D95AF6AB283A56966F7CF5AF93209E2D2CB5687DE1BD52E4ADFC98C183 "单击放大")

5. 选择自定义智能体后，开发者可以切换模型，包括内置模型/默认模型（deepseek-v4-flash、glm-5.2）和三方模型（如deepseek-v4-pro）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/QvDaK09RRHKDh2qiUj1XPQ/zh-cn_image_0000002792863184.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A7C3BF1E7C89B12CC8E2383F8CC2A6D759E9A04A583EFA4EF955D7B10CE1045)

6. 点击置灰的三方模型会跳转到Service Provider配置界面（如**deepseek-chat** ），填写**API Key**字段即可添加模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/RryHqKJLTnW3g2TEzE-VQw/zh-cn_image_0000002793023148.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9FEA9563EE5ED641AB94BCE3D76E3EBC960BA27D322DD78051BC9CCE5344B15 "单击放大")

## Agent调用

1. Agent配置完成后，可以通过如下两种方式开启调用：

   * 在对话区域输入"/"调出命令，选择自定义的Agent（如**figma2code**）。从DevEco Studio 6.1.0 Beta2开始不支持。
   * 在输入框左下角HarmonyOS Ask处下拉框中选择自定义的Agent（如**figma2code**）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/hkC6hdMSTeeXhacRbfv3Pg/zh-cn_image_0000002821823093.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=83FF8AEF768921A07B0A91BC83CB14D835B6312E027024D58C8D7F3F0666B0A7)

2. 选择自定义Agent后，在右侧可以切换模型，默认使用配置Agent时添加的模型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/MKSnyfxGQVG4Q7Nr_5YaqA/zh-cn_image_0000002821823097.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3AF28768A57D170EB2CF142E87A36E733C21C5175912128845805EB48325864)

3. 根据业务需要，进行智能问答、代码生成、代码智能解读等，CodeGenie将会调用自定义Agent和选择的模型生成内容。

