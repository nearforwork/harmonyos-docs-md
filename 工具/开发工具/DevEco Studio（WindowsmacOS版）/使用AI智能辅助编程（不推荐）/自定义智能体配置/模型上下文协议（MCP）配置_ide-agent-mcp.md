# 模型上下文协议（MCP）配置

## 功能介绍

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持配置模型上下文协议（Model Context Protocol，简称MCP）。MCP是一种开放协议，允许大型语言模型（LLMs）访问自定义的工具和服务，可以通过部署MCP Server并将其集成到自定义智能体中来使用。关于 MCP 的更多信息，请参考 [MCP 官方文档](https://modelcontextprotocol.io/introduction)。

从DevEco Studio 6.1.0 Beta2开始，支持在MCP配置界面添加Node (npx) Path和Python (uvx) Path，以及支持从MCP Market添加MCP工具。

### 使用约束

为保证MCP Server正常启动，需要安装npx和uvx，可在配置MCP工具时在Node (npx) Path和Python (uvx) Path中添加。

* npx：依赖于Node.js，建议使用Node.js的LTS版本。
* uvx：基于Python的快速执行工具，建议安装Python 3.9 以上的版本。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/-Mk8TIDnSquyyQlVnruEIw/zh-cn_image_0000002792862816.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB4E5FB9DDD9E94873B995BCAC282987E4F85CAFC57DD575C6D871F7C36C75EF "点击放大")按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/Qyx3ckZxT9eDuOJySx7eEw/zh-cn_image_0000002792862812.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=B41FEC336974209E974578274A1C42F8EBB3B4E81BD15D93385EE519FC246EEE)按钮，选择**MCP**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/uucms3-ZRyGBvccJ-JXfmw/zh-cn_image_0000002821822725.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC967E8102D27F5C56EDB62715D859FA2DC74E138676D239E2C6CD5EADCE71BA "点击放大")

2. 添加MCP工具。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/Hcdxkvx2R8iu8pF9uCXjWQ/zh-cn_image_0000002821742717.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=21596D14F3AB58CDEFF9296B982DB208082DB9C372CCF809A4BB1C95D94F148D "点击放大")按钮或**Add Manually** 手动添加，点击**MCP Market** 或**Add from MCP Market**从MCP Market添加。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/duNVFaCtTviyi-oqWEdEeA/zh-cn_image_0000002821742725.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=029759FD6EAD98C574971E7C40500FE218E62C7A650959154FDEC0FE24E871EC "点击放大")
   * **手动添加** ：在编辑框中填写MCP工具的配置信息，填写完成后点击**Add** 。 说明
     >
     > MCP Server支持三种通信方式：Stdio、Server-Sent Events (SSE) 和Streamable HTTP。
     >
     > Stdio方式支持配置cmd、args和env字段，SSE和Streamable HTTP方式支持配置url字段。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/ZuUEFfVYQPWq-wOWpjbOjg/zh-cn_image_0000002821742727.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2E5E7263F99CC6B9E6EA43D891E54B5B314D7102221D810C945BFB8A397C02B "点击放大")
   * **从MCP Market添加** ：在搜索框中搜索目标MCP工具，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/hbfxVQM4SN2JUfuW8tKeRw/zh-cn_image_0000002792862820.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=620A5D813C51E16F708B4F92D8F1168CAB101A7486E3D5C4024C07BAC14EA387 "点击放大")按钮添加。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/o8x6TJf_SWi6yyL00T5avg/zh-cn_image_0000002821742719.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E400414D4674047AA94006832066490139272AC10F8DA12EE5EE22B985B1E04 "点击放大")

3. 在**MCP Tools**列表中，展示所有MCP工具信息，包括名称、连接状态、启用状态。同时，将鼠标悬浮在工具上会显示三个操作按钮：刷新、编辑和删除，方便开发者管理工具。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/70/v3/xf7W-ld7QeK776_3NKtTww/zh-cn_image_0000002793022788.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=D74C8CDEB20B83FA116EE4C12F18FBE2430B9327DC27FAA8D22574A1D0127C09 "点击放大")
   * 名称：MCP工具名称，如time。
   * 连接状态：工具连接状态，包括"成功"、"失败"和"连接中"三种状态。
   * 启用状态：工具是否已启用。

