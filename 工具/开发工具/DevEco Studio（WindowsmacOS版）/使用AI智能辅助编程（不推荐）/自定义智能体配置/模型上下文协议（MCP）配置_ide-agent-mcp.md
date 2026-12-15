# 模型上下文协议（MCP）配置

## 功能介绍

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持配置模型上下文协议（Model Context Protocol，简称MCP）。MCP是一种开放协议，允许大型语言模型（LLMs）访问自定义的工具和服务，可以通过部署MCP Server并将其集成到自定义智能体中来使用。关于 MCP 的更多信息，请参考 [MCP 官方文档](https://modelcontextprotocol.io/introduction)。

从DevEco Studio 6.1.0 Beta2开始，支持在MCP配置界面添加Node (npx) Path和Python (uvx) Path，以及支持从MCP Market添加MCP工具。

### 使用约束

为保证MCP Server正常启动，需要安装npx和uvx，可在配置MCP工具时在Node (npx) Path和Python (uvx) Path中添加。

* npx：依赖于Node.js，建议使用Node.js的LTS版本。
* uvx：基于Python的快速执行工具，建议安装Python 3.9 以上的版本。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/exB9ynsyRrOTmkyw2pv-3A/zh-cn_image_0000002792862816.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FF3C99BC0FF4DC2B4AB9878869EE4965EB21178D573FBA4F4A1C1D3157A668F "单击放大")按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/BmP2WWPGRhezlqx9YmqBZg/zh-cn_image_0000002792862812.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=63673F6B429B98AA0DC9A8D739CA50B916C656620774F868D69DF6D4BD2EBB90)按钮，选择**MCP**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/8Yf5l0xGTLihc6FsEZheUA/zh-cn_image_0000002821822725.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=886E31C001EB0E5B354213423B63D35DF735298984D8065E38106474C02797AE "单击放大")

2. 添加MCP工具。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/GMPcsKhnRoSDypekh54lSg/zh-cn_image_0000002821742717.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=443F0ED874032BE5E0D48C537770F360C55F250C2E46280C97B4F60565CA44DF "单击放大")按钮或**Add Manually** 手动添加，点击**MCP Market** 或**Add from MCP Market**从MCP Market添加。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/GvzUp2KjQFi4cyCANMrGcw/zh-cn_image_0000002821742725.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=184532C4E7B6ED955557CC6CF155DBC95CE0E3FE6FD02724D27978D1FD6BF3C8 "单击放大")
   * **手动添加** ：在编辑框中填写MCP工具的配置信息，填写完成后点击**Add** 。 说明
     >
     > MCP Server支持三种通信方式：Stdio、Server-Sent Events (SSE) 和Streamable HTTP。
     >
     > Stdio方式支持配置cmd、args和env字段，SSE和Streamable HTTP方式支持配置url字段。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/57eiFLn-QkeLmDs9Fi5Hzg/zh-cn_image_0000002821742727.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=2520131534A2AD8FAC9CC2CCFD51DCCFA73EB31C7A762FDB5EA8A8669E92713D "单击放大")
   * **从MCP Market添加** ：在搜索框中搜索目标MCP工具，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/DwyGh01oQUma92lD0wjm7g/zh-cn_image_0000002792862820.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=72941AAA99CECC92CF821388B0CE56691ACBAC6937AE64FBF47618EE8AEA4537 "单击放大")按钮添加。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/UtYlrGCoRnWXJ-U0NiL5ag/zh-cn_image_0000002821742719.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C15504E706C4F0806B8D0B5A3BDB9B1048625BE95CB81D4AE969CD8FB32F57B "单击放大")

3. 在**MCP Tools**列表中，展示所有MCP工具信息，包括名称、连接状态、启用状态。同时，将鼠标悬浮在工具上会显示三个操作按钮：刷新、编辑和删除，方便开发者管理工具。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/quVKkmYrSXyJeLN1e3dLIw/zh-cn_image_0000002793022788.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D2F9FEA2A455DE5D149EAFA352A66F9689D67135F8A6F018E08339A624D78AF "单击放大")
   * 名称：MCP工具名称，如time。
   * 连接状态：工具连接状态，包括"成功"、"失败"和"连接中"三种状态。
   * 启用状态：工具是否已启用。

