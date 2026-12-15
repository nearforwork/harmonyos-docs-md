# MCP协议上架指导

## MCP注册配置操作步骤

1. 进入MCP配置操作入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择"管理中心 > 生态服务 > 智慧服务 > 小艺开放平台"，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/IMjKPtNMQvq-eRQ17tQx9w/zh-cn_image_0000002806146810.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=632CDB6F933EBC0E94CAD37ED8D17948D1359C084698E3322A54730C1865DE72)
   2. 点击"立即体验"按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/YFQ3-AitQYic9aiVeYtTeA/zh-cn_image_0000002834386571.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=83B9408FF7F09C9A0A593040EB8528EBDA97AC2ABC8E1F4A9751F8382F34D7D1)
   3. 在资源库中点击"MCP"页签，即可到达MCP配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/AZcgwhPuSUqNQmzO9aRZMw/zh-cn_image_0000002805986882.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F94A8D49339AF389F0884814D800C04A5749EE2CFA20CCF69F54F813921FC52)
2. 新建MCP。

   1. 在资源库的"MCP"页签下，点击"新建MCP"按钮，创建一条MCP记录。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/L9DAwN3QSyGxmHG0l9AcyQ/zh-cn_image_0000002834466565.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6AD4E746C128FE9EAB466B3C727684CEE88647552BC6152FC60EACC6D3ED256)
   2. 选择"标准注册方式"并填写基本信息，创建MCP。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/tp42oOLqT2muiJZuieekeQ/zh-cn_image_0000002806146812.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D8AF1AAD1D9A44921725837731826D0F9981987B55F8E02FE33F9BDC4C09A0B)
      * MCP名称：需唯一标识。
      * MCP描述：开发者自定义插件描述信息。
      * 分类：按业务场景选择。
      * MCP服务配置：填写MCP URL（服务器地址信息，不含鉴权信息）。
      * 认证信息配置：MCP的鉴权信息（选择Header/Query其中一种认证方式进行填写）。
      * 协议类型：开发者根据自身MCP的实现方式进行选择。
   3. 选择"外部平台导入"方式创建MCP的步骤，可参考[外部平台导入](https://developer.huawei.com/consumer/cn/doc/service/mcp-plugin-import-0000002493437678)章节。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/AEJr3nSJQPWIzTKm56Yp1g/zh-cn_image_0000002834386573.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FF7258B5123C9DDEAD416DD7E5C9DA811897DA354A8261D4C5F24C29098BFF5)
3. 创建MCP后，切换至"插件信息"页签，编辑并保存MCP插件的基本信息。

   1. 编辑基本信息：

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/wet5om29QK-ouYNy3HHaGg/zh-cn_image_0000002805986884.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8D4B166DB9AFD98B1233BBB68C10A75795CDA9FD3BB6101A27DB7A861E331E8)
      * 开发者品牌：该信息是对外露出的品牌传播名（注意和企业账号，公司名称区别开）。
      * 图标：尺寸要求为192px*192px；格式要求文件类型为png、jpg、jpeg任意一种；样式要求图标为方角图标且背景色不透明。
4. 工具检查：保存基本信息后，切换至"工具"页签。若基本信息配置无误，工具列表中会自动拉取出开发者该MCP下的所有工具信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/AF2PGxXiTmqmN2w-NGzjxA/zh-cn_image_0000002834466567.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=046243A61E3FA8257EDCD55AA1035350F6E5701072393674302837452B479BC6)

   出现工具列表：请点击"配置"，检查工具入参，参数是否重复或者缺失，参数类型是否正确。若一切无误，则配置成功。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/VqH-eOIARgOvYuJyHOAIAA/zh-cn_image_0000002806146814.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=28C59E7229CE354C68306069144B38476B76FB8A878660CDB9E27632EED8D04D)

   未出现工具列表：请等候几分钟重新进入，后台加载存在延时；如若重新进入后，仍未加载出工具信息，可能是插件的链接和鉴权信息配置错误。如果以上方法仍未解决您的问题，可以通过[在线工单系统](https://developer.huawei.com/consumer/cn/support/feedback/#/add/13?level2=111)与我们进行联系，提交后的工单可在开发者联盟"管理中心"的"开发者中心 > 我的客服"页面查看工单处理进展。
5. 审核：切换至"发布"页签，点击"提交审核"。

   1. 选择发布渠道，点击确定，提交审核。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/dgyld9tnTraB2GE2vLNSOQ/zh-cn_image_0000002834386575.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E249205FAAF83F5BA3133AE41AAAF0FA283259D7A24996C23FA0317FFF7072B)
      * 智能体：开发者上架MCP Server，仅供开发者自己开发的智能体来调用。发布后即可上架成功，无需人工审核。
      * 小艺对话：开发者上架MCP Server，可供开发者自己开发的智能体调用，也可供小艺App主对话调用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
      * 插件市场：开发者上架MCP server，可供开发者自己开发的智能体调用，也可供插件市场上其他的开发者发现和使用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
   2. 提交审核后，请耐心等待平台相关审核流程完成；审核完成后可在小艺开放平台内的[插件市场](https://developer.huawei.com/consumer/cn/hag/hagindex.html?isInFrame=true&lang=zh_CN#/agentHome/pluginShop)里找到您的工具。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/CJZJk9qZSVinzDe82V60DQ/zh-cn_image_0000002805986886.png?HW-CC-KV=V1&HW-CC-Date=20261215T061715Z&HW-CC-Expire=31536000000&HW-CC-Sign=62BF34A4A2EC968E813E3F1BA13D1D3443B8BA7E20CEDAB934C8BCEF98C578B3)

