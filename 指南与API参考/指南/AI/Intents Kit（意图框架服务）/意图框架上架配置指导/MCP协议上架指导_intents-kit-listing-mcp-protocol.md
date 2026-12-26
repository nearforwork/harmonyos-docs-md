# MCP协议上架指导

## MCP注册配置操作步骤

1. 进入MCP配置操作入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择"管理中心 > 生态服务 > 智慧服务 > 小艺开放平台"，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/179OGd81Td-i8D0uUuhECg/zh-cn_image_0000002843779237.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=23BD811A230C1E43DAE418A766AFDEEE66FF737643091A32FDBF0C31AB7DC3DD)
   2. 点击"立即体验"按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/aAHR2WBTSg6b0tEx5glflw/zh-cn_image_0000002815739446.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=629CA9B1D71BD7212FB658FFE29EAFD1B7A12253908F14D2CE19A9974071D41E)
   3. 在资源库中点击"MCP"页签，即可到达MCP配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/F7JcJWnFScaN8FsQXpKThA/zh-cn_image_0000002815579476.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=47329C63F28AAC51F9768E40EF76D5BAED824310B1A91DEC1E527C5DA5028729)
2. 新建MCP。

   1. 在资源库的"MCP"页签下，点击"新建MCP"按钮，创建一条MCP记录。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/_OLW6r7UQVuww7oiKqd7pA/zh-cn_image_0000002843859219.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B615250964D7F1BE5451622F008A6E88FA6F38021C3A8CDA7751810E15507F9)
   2. 选择"标准注册方式"并填写基本信息，创建MCP。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/Mn6BYczfTImeVx5Yky0Xvw/zh-cn_image_0000002843779239.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3D6C4DC93EB3DA8BF54AB8459545D6DDE703049C8501385A4DC308E7A35B886)
      * MCP名称：需唯一标识。
      * MCP描述：开发者自定义插件描述信息。
      * 分类：按业务场景选择。
      * MCP服务配置：填写MCP URL（服务器地址信息，不含鉴权信息）。
      * 认证信息配置：MCP的鉴权信息（选择Header/Query其中一种认证方式进行填写）。
      * 协议类型：开发者根据自身MCP的实现方式进行选择。
   3. 选择"外部平台导入"方式创建MCP的步骤，可参考[外部平台导入](https://developer.huawei.com/consumer/cn/doc/doccenter-celia/mcp-plugin-import-0000002733287124)章节。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/_deZ4TwNRYqREPirPqUegg/zh-cn_image_0000002815739448.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B6C9282BDD1AB6A161F58A07261654661CBC8F0A9FE92D88EA607F349756FF0)
3. 创建MCP后，切换至"插件信息"页签，编辑并保存MCP插件的基本信息。

   1. 编辑基本信息：

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/itPxI-D0SHOmHgYfcRxCyg/zh-cn_image_0000002815579478.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA3EBBB18C50C322891CB64252234A328A3C7F1E1A892FF6E3A0250613F8DE1C)
      * 开发者品牌：该信息是对外露出的品牌传播名（注意和企业账号，公司名称区别开）。
      * 图标：尺寸要求为192px*192px；格式要求文件类型为png、jpg、jpeg任意一种；样式要求图标为方角图标且背景色不透明。
4. 工具检查：保存基本信息后，切换至"工具"页签。若基本信息配置无误，工具列表中会自动拉取出开发者该MCP下的所有工具信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/6fYUlXjjQE2jPsMTruI0Hg/zh-cn_image_0000002843859221.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6DD008B5F730432B150CE4FA980B2D847259F0A53F3CC43A728DE84AD781DDF)

   出现工具列表：请点击"配置"，检查工具入参，参数是否重复或者缺失，参数类型是否正确。若一切无误，则配置成功。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/agp0H-aNSTmV9gWM7A2lOQ/zh-cn_image_0000002843779241.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE10DF8D39A0ABF0FAA701D9CA7AA7E71D01568D55CC6410DAEF2B86E51511C3)

   未出现工具列表：请等候几分钟重新进入，后台加载存在延时；如若重新进入后，仍未加载出工具信息，可能是插件的链接和鉴权信息配置错误。如果以上方法仍未解决您的问题，可以通过[在线工单系统](https://developer.huawei.com/consumer/cn/support/feedback/#/add/13?level2=111)与我们进行联系，提交后的工单可在开发者联盟"管理中心"的"开发者中心 > 我的客服"页面查看工单处理进展。
5. 审核：切换至"发布"页签，点击"提交审核"。

   1. 选择发布渠道，点击确定，提交审核。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/cvKQFEMxQ7eIR2mkdmJdIg/zh-cn_image_0000002815739450.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA35A978CE0FFB5A690A99E481FED4556EACC09F68907CFD3AE080F26BFF07FF)
      * 智能体：开发者上架MCP Server，仅供开发者自己开发的智能体来调用。发布后即可上架成功，无需人工审核。
      * 小艺对话：开发者上架MCP Server，可供开发者自己开发的智能体调用，也可供小艺App主对话调用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
      * 插件市场：开发者上架MCP server，可供开发者自己开发的智能体调用，也可供插件市场上其他的开发者发现和使用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
   2. 提交审核后，请耐心等待平台相关审核流程完成；审核完成后可在小艺开放平台内的[插件市场](https://developer.huawei.com/consumer/cn/hag/hagindex.html?isInFrame=true&lang=zh_CN#/agentHome/pluginShop)里找到您的工具。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/nIWp1JjCQqOINpmRA8cR0Q/zh-cn_image_0000002815579480.png?HW-CC-KV=V1&HW-CC-Date=20261225T101700Z&HW-CC-Expire=31536000000&HW-CC-Sign=D50B48B5772B42C849833063A2D3E73FC06D2E49171FB7EE62C16D5E10DF70ED)

