# 工程问答

从DevEco Studio 6.1.0 Beta2 版本开始，CodeGenie 新增工程问答能力。工程问答能够基于当前本地工程进行代码理解与分析，帮助开发者快速完成代码检索、定位和解读等工作。系统可自动分析工程结构，精准定位文件、类、函数、变量、常量、UI 元素等代码实体，并针对开发者提出的问题给出准确回答。

从26.0.0 Beta1版本开始，对于HarmonyOS应用开发相关问题，工具会自动检索HarmonyOS应用开发文档，提升问答的准确性，以及在同一会话中，支持多轮对话，实现深入问答。同时，支持在工程问答时调用MCP Market工具，问答时可自动调用相关MCP工具，实现更多功能；支持调用LSP（Language Server Protocol，语言服务器协议）工具，进行代码查找和引用查找；支持ArkTS和C++代码语义检索能力，用于跨文件、跨模块的代码搜索，有效提升查全率和准确率。调用MCP工具、LSP工具、开启语义检索的操作和示例如下。

## 调用MCP工具

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/tW1AWZTkSnmJJZuvVcwZmw/zh-cn_image_0000002821823493.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC4EF08B00D858A69D0150F16196D0C948A99337663305403D1E2C4B1013FE95 "单击放大")按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/L3Jqv9c2QKWNuA7TPOd74Q/zh-cn_image_0000002792863580.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECA8EA3CF7F4DE7FA4FAEBED41EFB63652CE75A001813D639EFAFB969C5D7101)按钮，选择**MCP > MCP Market**。
2. 添加和开启所需的MCP工具。
3. 返回到CodeGenie首页，在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/-jogaO3pSniAoquGIfPieQ/zh-cn_image_0000002793023552.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=C735528E0F88DD37964EF8DFDD89BC937DA989903E203C3C1B1973604BDA9C2E)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/Bli_B5hHQfm-e4PfruJewQ/zh-cn_image_0000002821823501.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=560B00651B661C4C1616DB81B3AC104F4B729464B3C35F66FEE364444D8441BA "单击放大")

## 调用LSP工具

在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/zgQ9ASN2RrSsmzQO7uFi4g/zh-cn_image_0000002792863588.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D19D29199150A88EA4190E674DE3474D23C311A34F8F76D14B61211DAAA59B4)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/ugg1NMYnQ7W37cCcYqEbRA/zh-cn_image_0000002821743489.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=24C9ED019D0BDB9FF9839DDEAB34D79FD567409CB41B36C86F2E01B6B92321D2 "单击放大")

## 语义检索

1. 在菜单栏点击**File > Settings...（macOS为DevEco Studio > Preferences/Settings） > CodeGenie > General** ，勾选Project Semantic Index下的**Enable**选项。
2. 点击**Apply** 或点击**OK**，开启语义检索功能。
3. 在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/nUEtf0j5QwWpIATDWMN-fw/zh-cn_image_0000002793023558.png?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C6C217EECB146A048F10E549062E56EFB49CECB8E6A56FB22C5D1DE3C359A1E)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/6OTcidP3RieIdTjl73lLbw/zh-cn_image_0000002821743497.gif?HW-CC-KV=V1&HW-CC-Date=20261209T070904Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C43D77DE1CAA24A16EEFD96136C2617A5BB6239E3FD24C02E10EEAF53F324D5 "单击放大")

