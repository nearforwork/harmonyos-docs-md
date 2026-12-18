# MCP协议上架指导

## MCP注册配置操作步骤

1. 进入MCP配置操作入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择"管理中心 > 生态服务 > 智慧服务 > 小艺开放平台"，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/fH0weaBPQzecQ-fHGxNKFQ/zh-cn_image_0000002838485275.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF0163C7DCB0F3C631204D779CC50099B06800D8C64B804D7AFBD365CA7AB666)
   2. 点击"立即体验"按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/EeGIsTn7R3OjC8K16bpS9g/zh-cn_image_0000002810365348.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=87078E28EE57B9F6705E8D4ABC489FD4BCA104754577D5E0EC50EADF65EF98F3)
   3. 在资源库中点击"MCP"页签，即可到达MCP配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/ZWeSy99oRgiXVRlt9JLh4A/zh-cn_image_0000002838525247.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=15B40B8739621B2947BEC9C82EA2523F42ABFCDB6F153AC29ACFF6680A265308)
2. 新建MCP。

   1. 在资源库的"MCP"页签下，点击"新建MCP"按钮，创建一条MCP记录。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/X1LG418vRba_nmtKSrtOZQ/zh-cn_image_0000002810525344.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=377CC17F2EE86D730312DC69E7B74EC9864448BD4C6DB76F89DE7737E02A02E5)
   2. 选择"标准注册方式"并填写基本信息，创建MCP。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/H3l9dPRMTSKCeP83MYgiTQ/zh-cn_image_0000002838485277.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=253C8FBC07F918F4166BB98FD53E17ADA0AA08B5C7B3F039F1196600139BD081)
      * MCP名称：需唯一标识。
      * MCP描述：开发者自定义插件描述信息。
      * 分类：按业务场景选择。
      * MCP服务配置：填写MCP URL（服务器地址信息，不含鉴权信息）。
      * 认证信息配置：MCP的鉴权信息（选择Header/Query其中一种认证方式进行填写）。
      * 协议类型：开发者根据自身MCP的实现方式进行选择。
   3. 选择"外部平台导入"方式创建MCP的步骤，可参考[外部平台导入](https://developer.huawei.com/consumer/cn/doc/doccenter-celia/mcp-plugin-import-0000002733287124)章节。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/LGL_1xC6QgOKhZLEo7eFAg/zh-cn_image_0000002810365350.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=0024E9C3D4EF42F74BC79B1E6E03C630450EFF0F78917937B11BBD9246F1D96B)
3. 创建MCP后，切换至"插件信息"页签，编辑并保存MCP插件的基本信息。

   1. 编辑基本信息：

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/ZAeH1BbTQ9m3V9c8VacdBw/zh-cn_image_0000002838525249.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=B38C36697FAF34E9CBBE3087EEDC2F0C5CA453E52BBD85C4F5EBB8F0DF503CA7)
      * 开发者品牌：该信息是对外露出的品牌传播名（注意和企业账号，公司名称区别开）。
      * 图标：尺寸要求为192px*192px；格式要求文件类型为png、jpg、jpeg任意一种；样式要求图标为方角图标且背景色不透明。
4. 工具检查：保存基本信息后，切换至"工具"页签。若基本信息配置无误，工具列表中会自动拉取出开发者该MCP下的所有工具信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/ENyH8CGyT6qM2jCeOqLMPg/zh-cn_image_0000002810525346.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4C7E24408CD1E18A6AC1B8751A22E4DF74A40B4606D00ABF421AB9398381036)

   出现工具列表：请点击"配置"，检查工具入参，参数是否重复或者缺失，参数类型是否正确。若一切无误，则配置成功。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/wZ37EZBTRc2IG8sQymgyIA/zh-cn_image_0000002838485279.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1ED2A6C3FF528138D964DC8A417E9287837077A1E8FFFD04684896D82F8E0F2)

   未出现工具列表：请等候几分钟重新进入，后台加载存在延时；如若重新进入后，仍未加载出工具信息，可能是插件的链接和鉴权信息配置错误。如果以上方法仍未解决您的问题，可以通过[在线工单系统](https://developer.huawei.com/consumer/cn/support/feedback/#/add/13?level2=111)与我们进行联系，提交后的工单可在开发者联盟"管理中心"的"开发者中心 > 我的客服"页面查看工单处理进展。
5. 审核：切换至"发布"页签，点击"提交审核"。

   1. 选择发布渠道，点击确定，提交审核。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/nVw7x9XpQmaQNPaZLdPPrg/zh-cn_image_0000002810365352.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD89682B051CB86C8EC9DAE6F56DAA59A08F8750C90ECD4D5060126802359621)
      * 智能体：开发者上架MCP Server，仅供开发者自己开发的智能体来调用。发布后即可上架成功，无需人工审核。
      * 小艺对话：开发者上架MCP Server，可供开发者自己开发的智能体调用，也可供小艺App主对话调用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
      * 插件市场：开发者上架MCP server，可供开发者自己开发的智能体调用，也可供插件市场上其他的开发者发现和使用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
   2. 提交审核后，请耐心等待平台相关审核流程完成；审核完成后可在小艺开放平台内的[插件市场](https://developer.huawei.com/consumer/cn/hag/hagindex.html?isInFrame=true&lang=zh_CN#/agentHome/pluginShop)里找到您的工具。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/zg2N-ouUStSUieSFJ2euRQ/zh-cn_image_0000002838525251.png?HW-CC-KV=V1&HW-CC-Date=20261217T121124Z&HW-CC-Expire=31536000000&HW-CC-Sign=C36C316EBA595B375219812C41FBE2FEA45C9E675C6EB0CC96BD09D9CC54E274)

