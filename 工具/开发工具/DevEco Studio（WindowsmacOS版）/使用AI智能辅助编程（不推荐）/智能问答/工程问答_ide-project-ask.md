# 工程问答

从DevEco Studio 6.1.0 Beta2 版本开始，CodeGenie 新增工程问答能力。工程问答能够基于当前本地工程进行代码理解与分析，帮助开发者快速完成代码检索、定位和解读等工作。系统可自动分析工程结构，精准定位文件、类、函数、变量、常量、UI 元素等代码实体，并针对开发者提出的问题给出准确回答。

从26.0.0 Beta1版本开始，对于HarmonyOS应用开发相关问题，工具会自动检索HarmonyOS应用开发文档，提升问答的准确性，以及在同一会话中，支持多轮对话，实现深入问答。同时，支持在工程问答时调用MCP Market工具，问答时可自动调用相关MCP工具，实现更多功能；支持调用LSP（Language Server Protocol，语言服务器协议）工具，进行代码查找和引用查找；支持ArkTS和C++代码语义检索能力，用于跨文件、跨模块的代码搜索，有效提升查全率和准确率。调用MCP工具、LSP工具、开启语义检索的操作和示例如下。

## 调用MCP工具

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/Y1JFetKCTfuz5pVy7cOAZA/zh-cn_image_0000002821823493.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ABF7F50F45D7FEC60027C5762AA59342643357725458F3356B2660C893DF14A "单击放大")按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/J_b5ktOVQB-EWCbydccPQw/zh-cn_image_0000002792863580.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=A77DC7A6AE391D03C09101A7B4302A0D4E4BD61435A5D40FF7EBB19DCBFECF2F)按钮，选择**MCP > MCP Market**。
2. 添加和开启所需的MCP工具。
3. 返回到CodeGenie首页，在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/gG7I5m1fT5qLFX-XuKGE9g/zh-cn_image_0000002793023552.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7EA015365B6057F0B004448DC6813DA8F60C0B798F0FB59785D250AE539AFE9)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/cHKtgs1KQRev2sDg-aca8g/zh-cn_image_0000002821823501.gif?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=1697BCA7ED5FCCD5FF8147685E9557EB085DD57ECEE7E640A91312279E69A1F4 "单击放大")

## 调用LSP工具

在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/CW9f-XpqSmmjRWUY9wuk-g/zh-cn_image_0000002792863588.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC245576875C7B352EDBF8EC30C1EA116065CE2E475BE259B52F77C94F1907EA)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/Y3E6fVJgRvKZIlT_s2behg/zh-cn_image_0000002821743489.gif?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=45CB5E664F96C36B1AB7157FCA55D6BEB7AC55BCCF6A6386E7A7D666BEE4F4EA "单击放大")

## 语义检索

1. 在菜单栏点击**File > Settings...（macOS为DevEco Studio > Preferences/Settings） > CodeGenie > General** ，勾选Project Semantic Index下的**Enable**选项。
2. 点击**Apply** 或点击**OK**，开启语义检索功能。
3. 在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/M1VxHNQtTKaec2hHg9B20Q/zh-cn_image_0000002793023558.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B0DAB290AF55B7464A74C6942271B02D1BE36C1D1274FA34B041BF4CF97B444)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/TAUAyMK8SYSc1QAQ088xSQ/zh-cn_image_0000002821743497.gif?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBC5EA226DD4E0E6EEC39E2D825E89DC1242A248EECD7465E7D32E3AF99D019C "单击放大")

