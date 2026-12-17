# 工程问答

从DevEco Studio 6.1.0 Beta2 版本开始，CodeGenie 新增工程问答能力。工程问答能够基于当前本地工程进行代码理解与分析，帮助开发者快速完成代码检索、定位和解读等工作。系统可自动分析工程结构，精准定位文件、类、函数、变量、常量、UI 元素等代码实体，并针对开发者提出的问题给出准确回答。

从26.0.0 Beta1版本开始，对于HarmonyOS应用开发相关问题，工具会自动检索HarmonyOS应用开发文档，提升问答的准确性，以及在同一会话中，支持多轮对话，实现深入问答。同时，支持在工程问答时调用MCP Market工具，问答时可自动调用相关MCP工具，实现更多功能；支持调用LSP（Language Server Protocol，语言服务器协议）工具，进行代码查找和引用查找；支持ArkTS和C++代码语义检索能力，用于跨文件、跨模块的代码搜索，有效提升查全率和准确率。调用MCP工具、LSP工具、开启语义检索的操作和示例如下。

## 调用MCP工具

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/Y_-JrkLqQVKRfmz-Nn4Msw/zh-cn_image_0000002821823493.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=83786CA7E3CF2F167395AB1C2565C1C8BCE371F8AA83CD8CC38BE58D01D56972 "单击放大")按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/4cUbhTo5RImRnYLn9ZmKyg/zh-cn_image_0000002792863580.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=668E6B100770AC35DA6BC7FF31BE969C9B9D1A27C5C5C57C300339C3A6D962B1)按钮，选择**MCP > MCP Market**。
2. 添加和开启所需的MCP工具。
3. 返回到CodeGenie首页，在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/Wxhi5ay9QnOWaMwGG0oMSA/zh-cn_image_0000002793023552.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=5764AD7793407364E57817D13B9CD5D12E640293FCB87F9A6FE115447DDC354B)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/yLtM6-vbQjS3D6xXNKoPqg/zh-cn_image_0000002821823501.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD66BF45B796434919DE14140435E6BBB385CB3ED933BA83B440E459DC99031F "单击放大")

## 调用LSP工具

在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/Cl2qktH9RXuFebzI1Gg21A/zh-cn_image_0000002792863588.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=C46C475ECEB07564E817AF930843E3448A63FFA3FEAE40F3AB4511F9C34F796F)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/hzhZ0ji2S9S0CCAIqONtzw/zh-cn_image_0000002821743489.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD583700A20F62EC863279C7842FC95039A276CAD7A0C803BACE504674BAF852 "单击放大")

## 语义检索

1. 在菜单栏点击**File > Settings...（macOS为DevEco Studio > Preferences/Settings） > CodeGenie > General** ，勾选Project Semantic Index下的**Enable**选项。
2. 点击**Apply** 或点击**OK**，开启语义检索功能。
3. 在对话区域输入"**/** "，在弹出的菜单中选择"**Project** "，输入所需的描述，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/ckXyRDLDSviOi-bKakkSnw/zh-cn_image_0000002793023558.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF3E5DE46A4873C8233A052A4656FD65396831894FADCD676246E2E542244BD2)发送后等待回复。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/DwzWf5RYT02RnfodRX900g/zh-cn_image_0000002821743497.gif?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=B54B8ADD11CAF020FE6B69D278ADA096777E506CA1C55E4A98C9819E939087D2 "单击放大")

