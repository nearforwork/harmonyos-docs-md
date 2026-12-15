# 工程问答

从DevEco Studio 6.1.0 Beta2 版本开始，CodeGenie 新增工程问答能力。工程问答能够基于当前本地工程进行代码理解与分析，帮助开发者快速完成代码检索、定位和解读等工作。系统可自动分析工程结构，精准定位文件、类、函数、变量、常量、UI 元素等代码实体，并针对开发者提出的问题给出准确回答。

从26.0.0 Beta1版本开始，对于HarmonyOS应用开发相关问题，工具会自动检索HarmonyOS应用开发文档，提升问答的准确性，以及在同一会话中，支持多轮对话，实现深入问答。同时，支持在工程问答时调用MCP Market工具，问答时可自动调用相关MCP工具，实现更多功能；支持调用LSP（Language Server Protocol，语言服务器协议）工具，进行代码查找和引用查找；支持ArkTS和C++代码语义检索能力，用于跨文件、跨模块的代码搜索，有效提升查全率和准确率。调用MCP工具、LSP工具、开启语义检索的操作和示例如下。

## 调用MCP工具

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/Gh8nQmDeT7-fVkCbMfzacw/zh-cn_image_0000002821823493.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=A170F7598C42FA83354AEAEB420C2A46260E99409C640BF26675F782755202C2 "单击放大")按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/MDmgsoUpRtChucY3jeCBRA/zh-cn_image_0000002792863580.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=6872B4B987C1866F58BAEEF6616AE63F64CB5727E8FE89075E514CBC600DD055)按钮，选择**MCP > MCP Market**。
2. 添加和开启所需的MCP工具。
3. 返回到CodeGenie首页，在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/driru1T5R-m32f6Q4womyQ/zh-cn_image_0000002793023552.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBC318DCDA2E3514229511D7A078D35B1CBB0B2FBF3B13240AF96C2AD848EE4F)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/2JsfUupCRNWNN0cUr7LYOA/zh-cn_image_0000002821823501.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=46DC3A8C2A9058C64C8FA9E37B22749BAEDEB84DC21D2B3B0FF1B34A72DDC77A "单击放大")

## 调用LSP工具

在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/CqtUQRfwQr2x5oMZsUQsqg/zh-cn_image_0000002792863588.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB439AABF27560B664DC4B3836E0DAC83CA5D80112E2E990D22816426BFAD48C)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/njjEjNEtQ-qe67YnkXqGqg/zh-cn_image_0000002821743489.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E0E597219A7EBDE9F31A974274ADE9CAB7B46EC0353D51BD2E265EE01FEE083 "单击放大")

## 语义检索

1. 在菜单栏点击**File > Settings...（macOS为DevEco Studio > Preferences/Settings） > CodeGenie > General** ，勾选Project Semantic Index下的**Enable**选项。
2. 点击**Apply** 或点击**OK**，开启语义检索功能。
3. 在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/RNS97ezNTfm3IItedQx8Jg/zh-cn_image_0000002793023558.png?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=12025E58A80CD6A1103DBA8601F5202CAC03671ECF15635C12A0262D33BE7D62)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/2nCjV62FSyGhjjgGYbvmpQ/zh-cn_image_0000002821743497.gif?HW-CC-KV=V1&HW-CC-Date=20261215T023603Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EC282902667CE0ADFE0558E3C3D7FBC2D45DEE03EF3F42DA804F5EF6CC4AE27 "单击放大")

