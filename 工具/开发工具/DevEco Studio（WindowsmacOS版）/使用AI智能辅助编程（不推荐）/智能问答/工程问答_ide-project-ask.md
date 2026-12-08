# 工程问答

从DevEco Studio 6.1.0 Beta2 版本开始，CodeGenie 新增工程问答能力。工程问答能够基于当前本地工程进行代码理解与分析，帮助开发者快速完成代码检索、定位和解读等工作。系统可自动分析工程结构，精准定位文件、类、函数、变量、常量、UI 元素等代码实体，并针对开发者提出的问题给出准确回答。

从26.0.0 Beta1版本开始，对于HarmonyOS应用开发相关问题，工具会自动检索HarmonyOS应用开发文档，提升问答的准确性，以及在同一会话中，支持多轮对话，实现深入问答。同时，支持在工程问答时调用MCP Market工具，问答时可自动调用相关MCP工具，实现更多功能；支持调用LSP（Language Server Protocol，语言服务器协议）工具，进行代码查找和引用查找；支持ArkTS和C++代码语义检索能力，用于跨文件、跨模块的代码搜索，有效提升查全率和准确率。调用MCP工具、LSP工具、开启语义检索的操作和示例如下。

## 调用MCP工具

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/FhXqTnxYSO69G3LEbiCNOQ/zh-cn_image_0000002821823493.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C27E850CBB7DCB1CA8CDCF73CC69A814F8B8E01DC5B7E34F1CE9B7D776DC4FE "单击放大")按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/1SRokuVbTMCcCNVFhm7xsA/zh-cn_image_0000002792863580.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1BDE9D2F9A2E47FC82AB1E0B99956AE6D6CD739BFED80E9A8DEA426E13E07F6)按钮，选择**MCP > MCP Market**。
2. 添加和开启所需的MCP工具。
3. 返回到CodeGenie首页，在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/acAyiL9NRba-mXZIhuY4HA/zh-cn_image_0000002793023552.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE5F0D117AAF7BA3BC75AC6198960FB31DA0228E7B609D64F6D7F20EC3265BC4)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/l_IAXDjJT1-NdEaihEicKQ/zh-cn_image_0000002821823501.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA813108463BD8FCCD8B768032D8EC7139B112D6A5ED504839ED7E5CD610CFEB "单击放大")

## 调用LSP工具

在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/l5Oa5xq4SGC3NVFj3rMKig/zh-cn_image_0000002792863588.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9C1F1A366ED971402AB64928D63EBE76A3EF8F1C86AA4227547874DD6A19EFD)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/Nv7h8eueRUCHG_q2iVLVHQ/zh-cn_image_0000002821743489.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=09CAE691A1D9C5854E444E3D4A10E79BA48F407339F3EE2EED6A95EE6D3C6C53 "单击放大")

## 语义检索

1. 在菜单栏点击**File > Settings...（macOS为DevEco Studio > Preferences/Settings） > CodeGenie > General** ，勾选Project Semantic Index下的**Enable**选项。
2. 点击**Apply** 或点击**OK**，开启语义检索功能。
3. 在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/X8W4K2OTSyOprXRiDXcjPQ/zh-cn_image_0000002793023558.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CC7453404338BAB2BC426BC3031EA0ACBF2CB97EB810873DFCD001C5403424C)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/9VDMoeraR4-5T5dBVY9heg/zh-cn_image_0000002821743497.gif?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=DDC09CC7998A2B5C4FB9806F7A82CEDE66FB6DC8963D1332EC64FE7C6ACED270 "单击放大")

