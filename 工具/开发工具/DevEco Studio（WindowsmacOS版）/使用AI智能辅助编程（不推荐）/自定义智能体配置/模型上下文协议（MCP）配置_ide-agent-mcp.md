# 模型上下文协议（MCP）配置

## 功能介绍

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持配置模型上下文协议（Model Context Protocol，简称MCP）。MCP是一种开放协议，允许大型语言模型（LLMs）访问自定义的工具和服务，可以通过部署MCP Server并将其集成到自定义智能体中来使用。关于 MCP 的更多信息，请参考 [MCP 官方文档](https://modelcontextprotocol.io/introduction)。

从DevEco Studio 6.1.0 Beta2开始，支持在MCP配置界面添加Node (npx) Path和Python (uvx) Path，以及支持从MCP Market添加MCP工具。

### 使用约束

为保证MCP Server正常启动，需要安装npx和uvx，可在配置MCP工具时在Node (npx) Path和Python (uvx) Path中添加。

* npx：依赖于Node.js，建议使用Node.js的LTS版本。
* uvx：基于Python的快速执行工具，建议安装Python 3.9 以上的版本。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/_1jLgxzBTJKkRzaheN_Nhw/zh-cn_image_0000002792862816.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=4964767D1C29E9EF5F49C395C3E9A0EBF774F9D58BB699EFDC7253BCB53F8818 "单击放大")按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/jNp8HfLjTTihyZC8CvF73w/zh-cn_image_0000002792862812.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0644E25694DC644F2DBAE1634D8EF254741865491B2DC805B1442AC6F03659F)按钮，选择**MCP**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/6q2W8V48R32fxhSCf4wxdg/zh-cn_image_0000002821822725.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=C218E681E5673D2382A5291E48EDF22381320F6D7E4B89AFBA9D38FDA5C3BB7A "单击放大")

2. 添加MCP工具。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/g3FPNq1BQQuz5Rv2IvmNdw/zh-cn_image_0000002821742717.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5535F86CDB8148371E98A562B31F288DA8823BE5BF70B4F10FA3DA94D5AB6F2 "单击放大")按钮或**Add Manually** 手动添加，点击**MCP Market** 或**Add from MCP Market**从MCP Market添加。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/_vSQ5V9mQzOk8pj61W3zyg/zh-cn_image_0000002821742725.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=C32C46FE60BF92F70A6F23664F624BFB2342B98DB2CF29CF2FE11BC29DE52BEF "单击放大")
   * **手动添加** ：在编辑框中填写MCP工具的配置信息，填写完成后点击**Add** 。 说明
     >
     > MCP Server支持三种通信方式：Stdio、Server-Sent Events (SSE) 和Streamable HTTP。
     >
     > Stdio方式支持配置cmd、args和env字段，SSE和Streamable HTTP方式支持配置url字段。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/LX-uZNJoQlGKKEhmvoaGQg/zh-cn_image_0000002821742727.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=C09D449DBD4FA79CFCCAB390E3068CE88156A98E825453564EFA3D51616B3901 "单击放大")
   * **从MCP Market添加** ：在搜索框中搜索目标MCP工具，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/WtQyZOjGQ2KRRzPH5RxYaQ/zh-cn_image_0000002792862820.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=E20313B50D88B19A258F61297A5F3BF629F0CE3C1330E33D3DFD53485DC25888 "单击放大")按钮添加。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/sta5TvWiRGScF7B7OMvLAA/zh-cn_image_0000002821742719.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=38AE09DB52C9E33F7358655C4512A32F7339915B7EE6446B11451548EAB93E89 "单击放大")

3. 在**MCP Tools**列表中，展示所有MCP工具信息，包括名称、连接状态、启用状态。同时，将鼠标悬浮在工具上会显示三个操作按钮：刷新、编辑和删除，方便开发者管理工具。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/L3sVGJ2mT9ucUS4jQ647IQ/zh-cn_image_0000002793022788.png?HW-CC-KV=V1&HW-CC-Date=20261229T071832Z&HW-CC-Expire=31536000000&HW-CC-Sign=59ACCB514D3F03D4F183923F8C9FD229EBA507DD7255BF2F0D35FDEC885821C8 "单击放大")
   * 名称：MCP工具名称，如time。
   * 连接状态：工具连接状态，包括"成功"、"失败"和"连接中"三种状态。
   * 启用状态：工具是否已启用。

