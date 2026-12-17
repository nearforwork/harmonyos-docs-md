# 模型上下文协议（MCP）配置

## 功能介绍

从DevEco Studio 6.0.1 Beta1开始，CodeGenie支持配置模型上下文协议（Model Context Protocol，简称MCP）。MCP是一种开放协议，允许大型语言模型（LLMs）访问自定义的工具和服务，可以通过部署MCP Server并将其集成到自定义智能体中来使用。关于 MCP 的更多信息，请参考 [MCP 官方文档](https://modelcontextprotocol.io/introduction)。

从DevEco Studio 6.1.0 Beta2开始，支持在MCP配置界面添加Node (npx) Path和Python (uvx) Path，以及支持从MCP Market添加MCP工具。

### 使用约束

为保证MCP Server正常启动，需要安装npx和uvx，可在配置MCP工具时在Node (npx) Path和Python (uvx) Path中添加。

* npx：依赖于Node.js，建议使用Node.js的LTS版本。
* uvx：基于Python的快速执行工具，建议安装Python 3.9 以上的版本。

## 操作步骤

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/gbn8e-9-TUm8uoVBt1wnPg/zh-cn_image_0000002792862816.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9728C0E1A7F8E2935C78BE92667B90F3EF42A0791A73C5A59D070130F54A3F9 "单击放大")按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/20/v3/jdjwYn6fSB6D1feEF1JbRQ/zh-cn_image_0000002792862812.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=9ED2DD96173C0E0D6DA17710DAA5F9667230246E32632651709030FA4AF8618F)按钮，选择**MCP**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/Yi8Hpn8WRtejvbtLv8NJOg/zh-cn_image_0000002821822725.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD41109861240349332CEDB8AF1D15FF46E46B6E9BD232F3EC5ABA68F59563B5 "单击放大")

2. 添加MCP工具。点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/wOTbduYlTd-BYuwjJlI9gQ/zh-cn_image_0000002821742717.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CA76C91ABC76914A5507202CC70F9DC9B5F431EB1606FDFCE68D1EF9222671E "单击放大")按钮或**Add Manually** 手动添加，点击**MCP Market** 或**Add from MCP Market**从MCP Market添加。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/Mq0QUyJJQDSwTFBGlOQEzQ/zh-cn_image_0000002821742725.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=366867B559138D2E41AA0A66BF593E54231AB852F95ABEDFD61EF954E341A45B "单击放大")
   * **手动添加** ：在编辑框中填写MCP工具的配置信息，填写完成后点击**Add** 。 说明
     >
     > MCP Server支持三种通信方式：Stdio、Server-Sent Events (SSE) 和Streamable HTTP。
     >
     > Stdio方式支持配置cmd、args和env字段，SSE和Streamable HTTP方式支持配置url字段。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/y11j57CdQpm85Grx0taokQ/zh-cn_image_0000002821742727.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A5FE9F4E78F78DC7911D9C612378CA09FFFA3E80EFCD5B5A9577534D47EA5DD "单击放大")
   * **从MCP Market添加** ：在搜索框中搜索目标MCP工具，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/EEojKn4zS3yPCyKfOdQ8eQ/zh-cn_image_0000002792862820.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A83E30FDB26B3E61FE8F476ADD52C118D6250245E7CBC7B5CB9D396C4543C71 "单击放大")按钮添加。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/tyuiSw2kRje88BJi54ukDg/zh-cn_image_0000002821742719.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6F377108CC66F290A514A2E46E8B29AA6668B3368D56646DE71DDF3568D3556 "单击放大")

3. 在**MCP Tools**列表中，展示所有MCP工具信息，包括名称、连接状态、启用状态。同时，将鼠标悬浮在工具上会显示三个操作按钮：刷新、编辑和删除，方便开发者管理工具。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/Ov26pcmnTvSVY-Km_izBKw/zh-cn_image_0000002793022788.png?HW-CC-KV=V1&HW-CC-Date=20261217T034405Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE0CF4D06ED2DA44A8C4A121CB44239020555CA80C9C2777EC243AD9A95888AF "单击放大")
   * 名称：MCP工具名称，如time。
   * 连接状态：工具连接状态，包括"成功"、"失败"和"连接中"三种状态。
   * 启用状态：工具是否已启用。

