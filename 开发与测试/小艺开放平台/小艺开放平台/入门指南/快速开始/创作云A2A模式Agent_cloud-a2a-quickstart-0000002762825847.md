# 创作云A2A模式Agent

云A2A（云端Agent-to-Agent），简单来说就是把已经部署在云端的Agent服务，通过标准协议"接"到小艺上来。

可以把它理解成一根"数据管道"------小艺在这头替用户开口说话，你的云服务负责理解和执行，再把结果通过管道送回来。你不需要关心小艺内部怎么运作，只需要按照协议规范提供一个API接口，小艺就能找到你、调用你、把你的能力呈现给用户。

## 何时创建

云A2A能够充分利用云端大规模算力与存储，支持大型模型和知识库，可与你的现有业务系统（数据库、ERP、第三方API）直接打通。

✅推荐场景：

* 你已经有成熟的云侧Agent------比如客服机器人、电商导购助手、金融顾问------希望获得小艺千万级用户的流量入口。
* 你的模型或业务逻辑更新频繁------云端更新即生效，不需要用户升级应用。
* 你已经有了云服务基础设施------能承担云端推理的成本和运维。

## 创建步骤

云A2A模式Agent的接入分为两大块：平台配置和服务端实现。

### 第一步：前置准备

在开始之前，你需要确保：

* 你已有一个可公网访问的Agent Server服务（必须支持HTTPS）。
* 你的服务已准备好接入认证方式（APIKey、AK/SK或OAuth2）。

### 第二步：在小艺开放平台创建Agent

进入小艺开放平台->新建项目->Agent，开发模式选择云A2A模式，下划鼠标滚轮配置Agent的名称、头像、描述语和设备类型，全部配置完成后点击**确认创建**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/JgEe3DoFQNGXJFZ51JXNJw/zh-cn_image_0000002776381293.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=142D1DA21DC3CF9884E6A62741D76A8D8C44DFF6D8BA2AF1486909CF289E84A9 "单击放大")

|**配置项**|**说明**|**参考示例**|**小艺效果展示**|
|:------|:-----------------------------------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|Agent名称|字数限制：20个字以内|天气查询助手|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/N5lwbZsqQq280MlM0nrVuQ/zh-cn_image_0000002746900804.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=906949229EC677629276E06A424EBA5F1E3FF5B765CE814DB6A971DD0C3F487D "单击放大")|
|Agent头像|直角1:1不透明背景的图片，大小不超过5M，支持png、jpeg、jpg格式；详细见[图标设计指南](https://developer.huawei.com/consumer/cn/doc/service/icon-guide-0000002724969358)|/|  |
|Agent描述|一句话概括Agent的主要功能，便于用户通过关键词搜索到该Agent|可以根据你的要求快速给出天气信息和穿衣建议|![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/-Jmj-MtKQoeBqb7LdlqYEA/zh-cn_image_0000002776342299.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=519577DB3B3AF1C07830B2AC18BDCA4A1A13D4478D1FEA55AE311388CDCE9CCD "单击放大")|
|设备类型选择|选择Agent支持的设备类型和系统版本，用户可在选定设备上使用该Agent|分别勾选手机的HarmonyOS5.0及以上系统版本、平板的HarmonyOS5.0及以上系统版本 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/qWk3PcKKTdWpPjUuiGGuRg/zh-cn_image_0000002765422447.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4DD45E89E0EE890C3314D8B3B43004FFFDF2CAED07936F50150B395AEBA379D "单击放大")![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/BchMz3DDQSWFYLVYEILMnA/zh-cn_image_0000002765262571.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=13B516A5A65685EEFEBF25578960858FF1FA99CCAE9CF6FAC4827A0CC01EDBF0 "单击放大")|Agent上线后，HarmonyOS5.0及以上的手机、平板用户，可在小艺APP搜索并使用该Agent|

### 第三步：A2A基础配置

Agent创建成功后，进入到"编排"页面工作台。其中"A2A基础配置"是你需要完成的必选配置项。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/yf_dPSdWRO2sVDkx0sPDgA/zh-cn_image_0000002733428534.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=9536A5F145414C475975ED13839614C3EC8E40DF291A36C56A5A58B2C2F5A8B8 "单击放大")

下面的页面配置云侧Agent的API URL和鉴权方式，完成小艺Agent与云侧Agent的A2A对接。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/idrtgJYFRnCshP4wn9dOXQ/zh-cn_image_0000002776722001.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB3FD43C4104A4A00B751EB4248367482323FA906B3CFBAD7215F9CF2D8B4EA7 "单击放大")

**API URL** ：云侧Agent与小艺Client Agent对话的接口，根据云侧Agent的信息配置，通信协议参考[协议规范](https://developer.huawei.com/consumer/cn/doc/service/cloud-a2a-protocol-0000002762998141)。

**客户端服务器间会话维持方式**：分为"由服务器侧分配Session"和"服务器间采用无状态通信，每次携带认证凭据"两种方式，按云侧Agent需求选择。

**认证信息**：根据云侧Agent API的鉴权方式选择，支持APIKey、AK/SK认证、OAuth认证三种方式。以API Key，Header为例，Key：默认填写Authorization即可，Value：填写云侧Agent的API Key的值。

|认证方式|说明|
|:------|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|API Key|Header：使用HTTP请求Header域传递参数方式认证。 Query：使用Query传递参数方式认证。该认证方式可能存在安全风险，建议使用其他认证方式。 认证方式可参考[创建云插件](https://developer.huawei.com/consumer/cn/doc/service/create-plugin-0000002733287128)认证方式部分。|
|AK/SK|使用预共享密钥认证方式。|
|OAuth认证|使用OAuth2.0流程认证，当前仅支持Client模式，OAuth2.0协议规范，可访问OAuth2.0官方网站。|

### 第四步： 设置Agent开场语

开场对话是用户首次进入Agent时自动展示的引导信息，旨在帮助用户快速了解Agent的用途和使用方法。

**预置开场对话（静态）**：每次启动对话时，均展示相同的开场语和预置问题。

* **Agent开场语**：支持Markdown格式输入，可进行丰富的文本编排。
* **开场语预置问题**：最多可设置3个，方便用户点击快速体验。

示例效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/LZAMKrwgTFW_uuIhm8491g/zh-cn_image_0000002746903414.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AE9B3D5C115B03044185C37AF17CFBBF207728EA841535985C8FC936D3A2B35 "单击放大")

**动态开场对话** ：如果希望用户每次进入Agent时，给用户呈现不同的开场语和预置问题，就可使用该功能。具体方式参考[动态开场对话](https://developer.huawei.com/consumer/cn/doc/service/base-ability-0000002735939520#ZH-CN_TOPIC_0000002735939520__section254816371533)。

### 第五步：真机测试

完成上面的配置后，Agent的基础功能已经调通，此时建议通过真机测试验证Agent在手机上的表现，然后再进行下面增加能力的配置和调试。

第一次使用真机测试功能，需要先配置真机测试白名单。点击"测试白名单"->"新建用户组"，创建云A2A真机测试用户组，点击加入测试组，当前开发者账号对应的华为账号便自动加入用户组，若用其它账号测试，点击管理用户可以通过邮件邀请账号加入。打开"是否开启"的开关，该用户组下的用户账号便可用于真机测试。配置好真机测试用户列表后，**点击左侧的"编排"回到Agent的编排界面**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/nGm6zz0fS_WMS9sZV8voBw/zh-cn_image_0000002776311895.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=216E3E29C8098B43BB5F5FC6F92C5B7E86728DD1BA803F3ED44479312B19883E "单击放大")

点击真机测试图标，点击发布真机测试，便可在白名单账号的小艺APP内进行真机测试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/hRThLuWESryNN-1DB9OLlw/zh-cn_image_0000002746743688.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=57F6F828C841846B5EB25347500DA5268EF68486650D3A14ACB1ACB0D4143EF8 "单击放大")

小艺App中点击左上角菜单按钮，在"智能体"中选择你的Agent，进入后直接进行真机测试。若在小艺APP的对话列表中没有找到你的Agent，可以清理小艺APP进程中重试。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/jN1gFTmyQJKv7Z2vz_lAAw/zh-cn_image_0000002776422845.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=53E7BB8CFBCB39E4B3A8E2D99ED0E8CC996F82368D3E77DCF19FC04A7D3E0ED0 "单击放大")

### 第六步：A2A输出配置（可选）

经过上述配置后，Agent答复内容将以txt文本或者markdown格式呈现给用户，如果开发者觉得markdown不足以满足输出和交互功能，希望增加"卡片"展示，可以查看本步骤。卡片展示效果如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/izLzJWIEQCioJ9iUpwUmwQ/zh-cn_image_0000002739590620.jpg?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3443410FCF1F639D7B95F7263863A361CCB2A1AAA4A97C987891CBC521516431 "单击放大")

**输出配置名称** ：此处填写的名称必须与云侧Agent返回的绑卡数据中的cardName保持一致。云侧绑卡数据结构参考[卡片数据定义](https://developer.huawei.com/consumer/cn/doc/service/response-data-0000002505931382#section1776154905619)。

**输出配置描述**：描述卡片内容即可。

**输出参数**：根据云侧Agent返回的卡片数据信息进行配置，可在默认的cardData下面添加参数。

参数名称：云侧Agent返回参数的名称。

参数描述：描述该参数的含义。

参数类型：云侧Agent返回参数的类型，数据类型包含String、Integer、Boolean、Double、Object、Array和Float。

输出配置示例：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/u4qG2pDmTNurVcl6CJi5hA/zh-cn_image_0000002772923149.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=63B63E98BFB62BA32ED697FD0FB5A6F97CD985F0471123CC65C317F32DD12946 "单击放大")

Agent Server向Agent Client基于SSE协议推送结果示意：

```screen
{
  "jsonrpc": "2.0",
  "id": "learn-rpc-location-20260923-140551",
  "result": {
    "taskId": "learn-location-20260923-140551",
    "kind": "artifact-update",
    "append": false,
    "lastChunk": true,
    "final": true,
    "artifact": {
      "artifactId": "97ec3bdf-ea79-41f4-8ee1-9073296bd726",
      "parts": [
        {
          "kind": "text",
          "text": "当前位置为南京市，2026-09-24：白天小雨、夜间阴，气温 22～27°C，降水概率 50%，东风3级。"
        },
        {
          "kind": "data",
          "data": {
            "cardsInfo": [
              {
                "cardName": "weatherSummary",
                "cardData": {
                  "locationLabel": "南京市",
                  "dateLabel": "明天 · 09/24",
                  "temperature": "22～27°C",
                  "condition": "小雨",
                  "summary": "全天气温 · 最低～最高",
                  "detail": "降水概率 50% · 东风3级",
                  "weatherIcon": "{{icon的url地址}}"
                },
                "displayType": "EmbedMarkdown"
              }
            ]
          }
        }
      ]
    }
  }
}
```

**绑定卡片**：完成输出参数配置后，点击"编辑卡片"进入卡片选择页面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/FGQ2llTiQnSsvakz17r82g/zh-cn_image_0000002733428536.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=E71B250D7E074C1307845C221A4D83B3F4EF92C3E18F6FA1D8D090FAC979BBA0 "单击放大")

进入绑卡页面后点击"我的卡片"，点击"+新增"创建卡片。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/o-x8zbJxQ_-1HZeqdXXy2A/zh-cn_image_0000002778328769.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=10660A7830DF9355A99104BA7F621A6AE37744B9B481CF63E656947B3F2D69A0 "单击放大")

**创建卡片** ：选择"标准创建"，输入卡片名称（自定义即可）和卡片描述后点击"新建"进入卡片编辑页面。卡片创建也可以采用AI生成的方式，具体参考[卡片](https://developer.huawei.com/consumer/cn/doc/service/development-card-0000002763006537)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/CFOkDRJ0TCG47IOgoA3KXw/zh-cn_image_0000002743418422.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=777801880B7E1CED670E3947451302A8DAE6218C2076F7F0D928A8D24BAAB154 "单击放大")

**编辑卡片**

**自定义变量**：进入卡片编辑页面后首先在变量页面进行添加变量，自定义变量名称，变量类型选择Object（必须与A2A输出配置保持一致），把卡片参数配置到默认值编辑框。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/LMpahvEGS9KF1l4FSyTWIw/zh-cn_image_0000002743418660.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=48BB2644DC5F65E131ACE85CE9D38E2BACAE6721C40FFA2911144743BA2CFC62 "单击放大")

**卡片设计**：绑定好变量后在组件页面进行卡片设计，可以添加布局组件和基础组件（也可以在模板页面选择合适模板直接使用或者改造使用），添加完组件后，点击内容区的（x）可以进行变量绑定。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/QWQJs1uDTtK9TOGzbfEhnw/zh-cn_image_0000002776424331.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=BADB019025BFDDD65735767DA9563A3776656A1252DBCB5D653FE9E3988A8B94 "单击放大")

此时，返回卡片绑定页面后，可以在"我的卡片"中看到自己已经发布的卡片。点击"添加"按钮，表示使用这张卡片承载Agent的答复结果。此处绑定变量的映射关系，就是绑定Agent的输出中，各个字段分别映射到卡片的哪些输入变量中。完成此处绑定后，运行态的数据关系就确定了。Agent返回的各个字段，按这个界面的绑定关系给卡片的输入变量，而卡片的输入变量与卡片上各个组件的绑定关系，是上面创作卡片时你设置的(x)决定的。有了这两层绑定关系，就可以做到Agent的输出呈现在卡片中。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/XPDXjZvJSPizOynLRB750A/zh-cn_image_0000002772936865.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F0773995AE7A6F345693A4647A7F6AF16012CFBA4A4A5D7D6CEA17A354E7462 "单击放大")

**提示：** 若修改卡片配置，需要在新版本卡片发布后，在绑卡页面点击"**立即升级** "后**保存**才可生效。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/FLH8moOvRPiN52KOxQ1UAQ/zh-cn_image_0000002772938449.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=235F04949300D9EBF715A9C1779E4F048B77AF56154C8C79E8C4151BF4D24E8D "单击放大")

绑定卡片建议使用真机测试功能进行验证，以手机上的展示效果为准。

### 第七步：输入文件设置（可选）

根据你的Agent需求配置是否支持用户向Agent发送图片或者文件，配置和使用效果如下。如果你的Agent只接收文字输入，那可以直接越过这一步。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/zuCMzA9iQO667LylBz4P8A/zh-cn_image_0000002769181471.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EA4503C74D8B844317D78DEEB030D57254705ABC38AF1BCF05A5E8FE4BB714F "单击放大")

用户侧效果：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/rSiiPRmARZWji6YhMQRsiQ/zh-cn_image_0000002769224983.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF0154B4F40CBE354A4E7C89E7E440424A03435F948DB9BE0E25AF18FB02D373 "单击放大")

### 第八步：快捷指令（可选）

配置底部的快捷指令，快速跳转或发送指令。详细情况可参考[快捷指令](https://developer.huawei.com/consumer/cn/doc/service/quick-command-0000002746271326)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/MLFgst_RS3iAU_-CKTN0GQ/zh-cn_image_0000002743266718.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4547DEC0A14539164F9A64204A810FC306CD744857BD1200B39DCD3027D0DE4 "单击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/srlzGi7GQROoHQ_bqeMh4A/zh-cn_image_0000002746904026.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=985940BADB2C0F71002F480BA88D370AE4274AE0B522A765B8578110E6EDA03F "单击放大")

### 第九步：插件（可选，企业开发者支持）

为使云A2A模式的Agent能够调用位置服务、账号绑定等手机端系统能力，平台支持绑定端插件（插件广场中的端插件目前仅对企业开发者开放），Agent可通过端插件与设备侧应用交互。

添加插件的操作步骤如下：

* 在插件配置区域单击右上角的加号。
* 进入插件市场。
* 搜索你想要的插件，例如**"** **位置服务"**。
* 选择需要使用的工具。
* 单击**添加**，将插件添加至当前Agent。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/sFOcsPe8QjibGyFiNp48pg/zh-cn_image_0000002769153837.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=4ED2037515EB3647658A8C3494708ADFBF24F95409D5F3C1FC611315613AF83E "单击放大")

以位置服务插件为例，可以具备获取当前位置的能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/gLUz5dxjRlqYV3o7D8DBKA/zh-cn_image_0000002769031537.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=659605C4E67010137C37B002E9B8E3446E9F288FB5D4EB2D92C3B3C9A1437BDB "单击放大")

处理流程和示例代码：

|--|-------------------------------------------|
|步骤|处理|
|1|用户询问当前位置天气，Agent返回GetCurrentLocation指令。|
|2|小艺获得用户授权后返回UploadExeResult事件。|
|3|Agent校验latitude和longitude，并优先读取定位结果中的城市和区县。|

**定位指令**示意：

Agent Server向小艺发送报文，调用GetCurrentLocation端插件请求位置服务：

```screen
{
    "jsonrpc": "2.0",
    "id": "ac65354f-ade2-45c9-b7be-2d10d52c9ea4&3&6d69&0",
    "result": {
        "taskId": "ac65354f-ade2-45c9-b7be-2d10d52c9ea4&3&6d69&0",
        "kind": "artifact-update",
        "append": true,
        "final": false,
        "lastChunk": false,
        "artifact": {
            "artifactId": "875aa96d-43a7-4d05-8469-07673fca35cf",
            "parts": [
                {
                    "kind": "data",
                    "data": {
                        "commands": [
                            {
                                "header": {
                                    "namespace": "Common",
                                    "name": "Action"
                                },
                                "payload": {
                                    "cardParam": {},
                                    "needUploadResult": true,
                                    "pageControlRelated": false,
                                    "responses": [
                                        {
                                            "displayText": "",
                                            "ttsText": "",
                                            "resultCode": ""
                                        }
                                    ],
                                    "executeParam": {
                                        "permissionId": [],
                                        "executeMode": "background",
                                        "achieveType": "INTENT",
                                        "actionResponse": true,
                                        "intentName": "GetCurrentLocation",
                                        "intentParam": {
                                            "cacheValidityPeriod": 300
                                        },
                                        "bundleName": "com.huawei.******",
                                        "needUnlock": true,
                                        "dimension": "",
                                        "timeOut": 5
                                    }
                                }
                            }
                        ]
                    }
                }
            ]
        }
    }
}
```

小艺调用端插件获取到位置信息后，返回给Agent Server的报文示例：

```screen
{
    "conversationId": "66ab2b954ca241c89efe48882adf16db",
    "deviceId": "0181ec2d-cea6-793b-ab22-e974ab724c03",
    "id": "ac65354f-ade2-45c9-b7be-2d10d52c9ea4&3&6d69&0",
    "jsonrpc": "2.0",
    "method": "message/stream",
    "params": {
        "id": "ac65354f-ade2-45c9-b7be-2d10d52c9ea4&3&6d69&0",
        "message": {
            "kind": "message",
            "messageId": "ac65354f-ade2-45c9-b7be-2d10d52c9ea4&3&6d69&0",
            "parts": [
                {
                    "data": {
                        "events": [
                            {
                                "header": {
                                    "name": "UploadExeResult",
                                    "namespace": "Common"
                                },
                                "payload": {
                                    "intentName": "GetCurrentLocation",
                                    "isNeedAgentInfo": false,
                                    "outputs": {
                                        "accuracy": 8.5,
                                        "additionSize": 2,
                                        "additions": [
                                            "requestId:f04780f9-a323-4f9e-8808-0fd5c189e978",
                                            "locateType:Wifi"
                                        ],
                                        "additionsMap": {},
                                        "altitude": 0,
                                        "altitudeAccuracy": 0,
                                        "direction": 0,
                                        "directionAccuracy": 0,
                                        "isFromMock": false,
                                        "latitude": 40.0572459,
                                        "longitude": 116.1792998,
                                        "sourceType": 2,
                                        "speed": 0,
                                        "speedAccuracy": 0,
                                        "timeSinceBoot": 3428629036054486,
                                        "timeStamp": 1790592612662,
                                        "uncertaintyOfTimeSinceBoot": 0
                                    }
                                 }
                            }
                        ]
                    },
                    "kind": "data"
                }
            ],
            "role": "user"
        },
        "sessionId": "66ab2b954ca241c89efe48882adf16db"
    },
    "sessionId": "ac65354f-ade2-45c9-b7be-2d10d52c9ea4"
}
```

**实现要点**

* 经纬度只能来自小艺授权回传或明确的接口输入。
* 优先显示定位结果自带的城市、区县或完整地址，避免返回笼统的"当前位置"。

### 第十步：账号绑定设置（可选）

获取用户的账号信息用于登录使用，云侧Agent有对应的HarmonyOS应用在同一个开发者账号下，可以直接绑定该HarmonyOS应用的Client ID，若无HarmonyOS应用，需要到HarmonyOS开发者中心完成HarmonyOS应用创建，获取Client ID用于绑定使用，参考[账号绑定](https://developer.huawei.com/consumer/cn/doc/service/account-0000002735779654)。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/NhNDJIk-TJWonsyQegOIRA/zh-cn_image_0000002740343664.png?HW-CC-KV=V1&HW-CC-Date=20261225T030830Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2B4D1BF577BED9DDCFA3691A78F982E4537660D3DF6339EC4A876CFC7939DC9 "单击放大")

