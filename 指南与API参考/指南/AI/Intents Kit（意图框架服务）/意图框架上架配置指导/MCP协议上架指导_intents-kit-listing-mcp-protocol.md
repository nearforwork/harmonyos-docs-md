# MCP协议上架指导

## MCP注册配置操作步骤

1. 进入MCP配置操作入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择"管理中心 > 生态服务 > 智慧服务 > 小艺开放平台"，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/Mxxhj6_VRma-OUTRvGD4zw/zh-cn_image_0000002801148608.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=B77449DB7735D74DB4666B236A0C0C743810D6CA54BD643FA4D9E675722F5DDE)
   2. 点击"立即体验"按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/qWhQXlYRQyKxpi1MbwEVmg/zh-cn_image_0000002829708463.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=03B7651ECB738C3A74B80CF4A684F8089C14F326FC35714DF5612B1C78F3DEF9)
   3. 在资源库中点击"MCP"页签，即可到达MCP配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/IJ2TRNIkSN6ghxsf-HePqw/zh-cn_image_0000002829748407.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=F68E0EE25BBF0310818E273E47E0C68F0BC8F09B64D20AA35B36CFAFAAE51E2A)
2. 新建MCP。

   1. 在资源库的"MCP"页签下，点击"新建MCP"按钮，创建一条MCP记录。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/Wp6qI6I-SBWOhu-pDkYlHQ/zh-cn_image_0000002801308552.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=762C9BAECD61CB728D3BF7282B7E8F37B0D4342299D872C5EA7CB552D2C797CA)
   2. 选择"标准注册方式"并填写基本信息，创建MCP。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/dM0fcRZ0R_W-xtXlEvNHXQ/zh-cn_image_0000002801148610.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B66F6612B0D5812B5BB45B3A4626BE64A64E39901C5467E03354DE6F5FD0C7A)
      * MCP名称：需唯一标识。
      * MCP描述：开发者自定义插件描述信息。
      * 分类：按业务场景选择。
      * MCP服务配置：填写MCP URL（服务器地址信息，不含鉴权信息）。
      * 认证信息配置：MCP的鉴权信息（选择Header/Query其中一种认证方式进行填写）。
      * 协议类型：开发者根据自身MCP的实现方式进行选择。
   3. 选择"外部平台导入"方式创建MCP的步骤，可参考[外部平台导入](https://developer.huawei.com/consumer/cn/doc/service/mcp-plugin-import-0000002493437678)章节。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/w6MgwRinTtSg6uo02mmLiQ/zh-cn_image_0000002829708465.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=926889F19507FEFE962E23B6D5C0240484E74CBD049E83D12756955AB2D70E26)
3. 创建MCP后，切换至"插件信息"页签，编辑并保存MCP插件的基本信息。

   1. 编辑基本信息：

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/_ssrQpwURzWltZ-Clva9zg/zh-cn_image_0000002829748409.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D6DC5A20D4D2771188EA71939805DEC217996542DFD4A993B4F7F968982003E)
      * 开发者品牌：该信息是对外露出的品牌传播名（注意和企业账号，公司名称区别开）。
      * 图标：尺寸要求为192px*192px；格式要求文件类型为png、jpg、jpeg任意一种；样式要求图标为方角图标且背景色不透明。
4. 工具检查：保存基本信息后，切换至"工具"页签。若基本信息配置无误，工具列表中会自动拉取出开发者该MCP下的所有工具信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/QD77h3zkRbOcOzLsIWM5oA/zh-cn_image_0000002801308554.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=45D4F4E549DA76CA8AF8A6D6D4287833EF84B2B001B9384A0AF616574F11A7BC)

   出现工具列表：请点击"配置"，检查工具入参，参数是否重复或者缺失，参数类型是否正确。若一切无误，则配置成功。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/eA1syERySN-ocHsVTIF7zA/zh-cn_image_0000002801148612.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EE787475C0536E2E013EAD5D567BA075577D55658CEB99B4E81D450C8E3F48A)

   未出现工具列表：请等候几分钟重新进入，后台加载存在延时；如若重新进入后，仍未加载出工具信息，可能是插件的链接和鉴权信息配置错误。如果以上方法仍未解决您的问题，可以通过[在线工单系统](https://developer.huawei.com/consumer/cn/support/feedback/#/add/13?level2=111)与我们进行联系，提交后的工单可在开发者联盟"管理中心"的"开发者中心 > 我的客服"页面查看工单处理进展。
5. 审核：切换至"发布"页签，点击"提交审核"。

   1. 选择发布渠道，点击确定，提交审核。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/AWc6NClYQVK9DYOOnAQz5Q/zh-cn_image_0000002829708467.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AC2B27B67819A07934E62FFB1335A949ADC3F92728B9F5AC59C0127E090FE95)
      * 智能体：开发者上架MCP Server，仅供开发者自己开发的智能体来调用。发布后即可上架成功，无需人工审核。
      * 小艺对话：开发者上架MCP Server，可供开发者自己开发的智能体调用，也可供小艺App主对话调用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
      * 插件市场：开发者上架MCP server，可供开发者自己开发的智能体调用，也可供插件市场上其他的开发者发现和使用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
   2. 提交审核后，请耐心等待平台相关审核流程完成；审核完成后可在小艺开放平台内的[插件市场](https://developer.huawei.com/consumer/cn/hag/hagindex.html?isInFrame=true&lang=zh_CN#/agentHome/pluginShop)里找到您的工具。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/dlM24uM6TCyS6JZ8tx_pWQ/zh-cn_image_0000002829748411.png?HW-CC-KV=V1&HW-CC-Date=20261208T060747Z&HW-CC-Expire=31536000000&HW-CC-Sign=791698F206DB570C93FBFFA869C51AAD8CEEBD1AB8CB8CF529B04AC8F26FB89F)

