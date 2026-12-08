# 模型上下文协议（MCP）配置

## 功能介绍

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持配置模型上下文协议（Model Context Protocol，简称MCP）。MCP是一种开放协议，允许大型语言模型（LLMs）访问自定义的工具和服务，可以通过部署MCP Server并将其集成到自定义智能体中来使用。关于 MCP 的更多信息，请参考 [MCP 官方文档](https://modelcontextprotocol.io/introduction)。

从DevEco Studio 6.1.0 Beta2开始，支持在MCP配置界面添加Node (npx) Path和Python (uvx) Path，以及支持从MCP Market添加MCP工具。

### 使用约束

为保证MCP Server正常启动，需要安装npx和uvx，可在配置MCP工具时在Node (npx) Path和Python (uvx) Path中添加。

* npx：依赖于Node.js，建议使用Node.js的LTS版本。
* uvx：基于Python的快速执行工具，建议安装Python 3.9 以上的版本。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/s8bIT97RQ5G5ht3_TyARVg/zh-cn_image_0000002792862816.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=556C95D3CA92178E12D80735BB7EF1AC02A6AC022CD3336987218506F0E3586A "单击放大")按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/r5w5XLohRm217DJWzNiuHQ/zh-cn_image_0000002792862812.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=326D87A3AE030877D88EEAFC2A83CE5B10A8C6A9CB2CA1A4DABF9A6CD2DA282B)按钮，选择**MCP**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/9iTqRoMOTVG1cc-oHbuTGg/zh-cn_image_0000002821822725.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD5EACDB2C1719748CCD44DE1BECE23664425D160765DAB3D3B7C05A992EEB21 "单击放大")

2. 添加MCP工具。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/4v2LbbRDQVin5MYoXNwYVA/zh-cn_image_0000002821742717.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F086BFB31D169318541931427B2D68990F3A4A19AC907215E1286745975B926 "单击放大")按钮或**Add Manually** 手动添加，点击**MCP Market** 或**Add from MCP Market**从MCP Market添加。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/bvqH1NiPQ2qJiH5-7IhD4Q/zh-cn_image_0000002821742725.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=C71191090F3C0F86A24A8AC114207AD65759B903DBC751AFE8AEE22165943BA6 "单击放大")
   * **手动添加** ：在编辑框中填写MCP工具的配置信息，填写完成后点击**Add** 。 说明
     >
     > MCP Server支持三种通信方式：Stdio、Server-Sent Events (SSE) 和Streamable HTTP。
     >
     > Stdio方式支持配置cmd、args和env字段，SSE和Streamable HTTP方式支持配置url字段。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/P5C3-ZLLSmGHVbGWoLxUMw/zh-cn_image_0000002821742727.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F7308E85D3D3F556FD3630266B8F5592B6035298F828636CA8043B59B834645 "单击放大")
   * **从MCP Market添加** ：在搜索框中搜索目标MCP工具，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/dRGNgycTRAawzKX2IYS3mg/zh-cn_image_0000002792862820.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE9D5BA5BD50955CC0DD6B21A4322FCDB45FA3199BE379538AAA707723BDBFD5 "单击放大")按钮添加。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/N218WiHVRju4rVnOAlYdYA/zh-cn_image_0000002821742719.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF2118088FC0C5D2D75633115D5E3FF0D4752EF4B449160A6DDA126A3A828452 "单击放大")

3. 在**MCP Tools**列表中，展示所有MCP工具信息，包括名称、连接状态、启用状态。同时，将鼠标悬浮在工具上会显示三个操作按钮：刷新、编辑和删除，方便开发者管理工具。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/EzkCkWD1Q922zMVCXNOt3w/zh-cn_image_0000002793022788.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=96E317708AF73D41B1326028C63911FF0338265032AB0E6D4AD53CEEB6950945 "单击放大")
   * 名称：MCP工具名称，如time。
   * 连接状态：工具连接状态，包括"成功"、"失败"和"连接中"三种状态。
   * 启用状态：工具是否已启用。

