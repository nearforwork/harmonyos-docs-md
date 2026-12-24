# MCP协议上架指导

## MCP注册配置操作步骤

1. 进入MCP配置操作入口。

   1. 登录[华为开发者联盟](https://developer.huawei.com/consumer/cn/) ，选择"管理中心 > 生态服务 > 智慧服务 > 小艺开放平台"，在管理中心找到小艺开放平台。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/rD2yRP0hQhaCJhonYaLS5g/zh-cn_image_0000002840746339.png?HW-CC-KV=V1&HW-CC-Date=20261221T083045Z&HW-CC-Expire=31536000000&HW-CC-Sign=8830A8325CDC5EEA8A2C9F3A12291484C2BE7FC3542DE85B97E927A8E834B475)
   2. 点击"立即体验"按钮，进入项目管理页面。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/ZVlYkki4Qt20HiVRlIRPcQ/zh-cn_image_0000002840626349.png?HW-CC-KV=V1&HW-CC-Date=20261221T083045Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A560E5495B39FCFDC51CE4EC2B5F679875E85AF32E5F85D4986B438B049739D)
   3. 在资源库中点击"MCP"页签，即可到达MCP配置操作入口。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/3wkeHe5fSOa1ZNGFu2nkqQ/zh-cn_image_0000002812586494.png?HW-CC-KV=V1&HW-CC-Date=20261221T083045Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C8F53D76F1706A471C617281D2631C5E3041E44C7A72A80EABB2A62A7F589A0)
2. 新建MCP。

   1. 在资源库的"MCP"页签下，点击"新建MCP"按钮，创建一条MCP记录。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/8flFanssRMKVbCWBK11oxg/zh-cn_image_0000002812746500.png?HW-CC-KV=V1&HW-CC-Date=20261221T083045Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F54C78954557548C3A68BF43AF6DE240CDA5CA1E31BA4F7A72BDD03FBAF3844)
   2. 选择"标准注册方式"并填写基本信息，创建MCP。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/UCmI8xRnRRGW0F5usyGGog/zh-cn_image_0000002840746341.png?HW-CC-KV=V1&HW-CC-Date=20261221T083045Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBB34855C930FC29F5B75A3D2E2203064D10E1FD7B7CE9B1A9DAFF43AB988A64)
      * MCP名称：需唯一标识。
      * MCP描述：开发者自定义插件描述信息。
      * 分类：按业务场景选择。
      * MCP服务配置：填写MCP URL（服务器地址信息，不含鉴权信息）。
      * 认证信息配置：MCP的鉴权信息（选择Header/Query其中一种认证方式进行填写）。
      * 协议类型：开发者根据自身MCP的实现方式进行选择。
   3. 选择"外部平台导入"方式创建MCP的步骤，可参考[外部平台导入](https://developer.huawei.com/consumer/cn/doc/doccenter-celia/mcp-plugin-import-0000002733287124)章节。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/BSfxbDjxSo6B6B1MkbpIFw/zh-cn_image_0000002840626351.png?HW-CC-KV=V1&HW-CC-Date=20261221T083045Z&HW-CC-Expire=31536000000&HW-CC-Sign=E2DE9C2E1006A86A6C9752302217FE9B0EDEB09D5C3FEA611E902D8DFF06C9E9)
3. 创建MCP后，切换至"插件信息"页签，编辑并保存MCP插件的基本信息。

   1. 编辑基本信息：

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/Hdg6MjCHQcSbwjjwycVM-Q/zh-cn_image_0000002812586496.png?HW-CC-KV=V1&HW-CC-Date=20261221T083045Z&HW-CC-Expire=31536000000&HW-CC-Sign=E35EFCC7CC1012D9D4ACCFFCBB8F63C49FE382DF36E77CBF83F16CCA2B496738)
      * 开发者品牌：该信息是对外露出的品牌传播名（注意和企业账号，公司名称区别开）。
      * 图标：尺寸要求为192px*192px；格式要求文件类型为png、jpg、jpeg任意一种；样式要求图标为方角图标且背景色不透明。
4. 工具检查：保存基本信息后，切换至"工具"页签。若基本信息配置无误，工具列表中会自动拉取出开发者该MCP下的所有工具信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/ll_C6OuZS6-2T9oWrwiJYA/zh-cn_image_0000002812746502.png?HW-CC-KV=V1&HW-CC-Date=20261221T083045Z&HW-CC-Expire=31536000000&HW-CC-Sign=4EC16FA3CF4F6616CE405B2B78A29722A02631F223CE57D870D204767A734103)

   出现工具列表：请点击"配置"，检查工具入参，参数是否重复或者缺失，参数类型是否正确。若一切无误，则配置成功。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/mlyICNlRT6G5I8xWGN-hMA/zh-cn_image_0000002840746343.png?HW-CC-KV=V1&HW-CC-Date=20261221T083045Z&HW-CC-Expire=31536000000&HW-CC-Sign=117013E72E4344791507122318D0CEB296C7784D5E8E6E0636BA5CE039D246CE)

   未出现工具列表：请等候几分钟重新进入，后台加载存在延时；如若重新进入后，仍未加载出工具信息，可能是插件的链接和鉴权信息配置错误。如果以上方法仍未解决您的问题，可以通过[在线工单系统](https://developer.huawei.com/consumer/cn/support/feedback/#/add/13?level2=111)与我们进行联系，提交后的工单可在开发者联盟"管理中心"的"开发者中心 > 我的客服"页面查看工单处理进展。
5. 审核：切换至"发布"页签，点击"提交审核"。

   1. 选择发布渠道，点击确定，提交审核。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/ZLSGorMYRnyysNj5cIErTQ/zh-cn_image_0000002840626353.png?HW-CC-KV=V1&HW-CC-Date=20261221T083045Z&HW-CC-Expire=31536000000&HW-CC-Sign=86BD90C261034A17C1D756CC70A832F6A3D6D0DC13F8DF58F4E76B7ADC904E2F)
      * 智能体：开发者上架MCP Server，仅供开发者自己开发的智能体来调用。发布后即可上架成功，无需人工审核。
      * 小艺对话：开发者上架MCP Server，可供开发者自己开发的智能体调用，也可供小艺App主对话调用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
      * 插件市场：开发者上架MCP server，可供开发者自己开发的智能体调用，也可供插件市场上其他的开发者发现和使用，发布后必须经过意图框架人工审核。请根据[Intents Kit接入流程](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/intents-access-flow)，提交意图框架的技能调用方案能力申请，明确此次MCP发布的相关需求背景和审核诉求。
   2. 提交审核后，请耐心等待平台相关审核流程完成；审核完成后可在小艺开放平台内的[插件市场](https://developer.huawei.com/consumer/cn/hag/hagindex.html?isInFrame=true&lang=zh_CN#/agentHome/pluginShop)里找到您的工具。

      ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/MzJlcBLESmGGGNdVb-8F1g/zh-cn_image_0000002812586498.png?HW-CC-KV=V1&HW-CC-Date=20261221T083045Z&HW-CC-Expire=31536000000&HW-CC-Sign=A563C2C4625F0225B703442E284F26C089254AC65CB470698611C27ACF8BF21E)

