# 规则（Rules）配置

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持用户配置规则（Rules）。在自定义智能体模型下，智能问答时可生成更加符合Rules规范的代码。规则包括全局级别规则（Global Rules）和工程级别规则（Project Rules）。

* **Global Rules**：支持开发者自行导入规则文件（Custom rule），或使用默认规则（Default rule），或不使用规则（No rules）；规则与用户绑定，对当前用户下所有工程生效；支持添加多个自定义规则，添加后可选择是否生效。
* **Project Rules**：需开发者自行导入或创建规则；规则仅对当前工程有效；仅支持添加一个自定义规则，添加后即生效。

> 说明
>
> * 规则文件：扩展名为.md的Markdown文件，.md文件中仅二级标题及以下的规则内容生效。
> * 默认规则（Default rule）需联网使用，无网络或网络故障时用户可选择Custom rule或No rules。

## Global Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/WLlAxkNXQ9SH4nXvz9WXjg/zh-cn_image_0000002821742517.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=50603392873065787D16AB99187BB6174D997D9195BC3814563393E2C01271AC)按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/d7F_V_UcTMuykfXgaYgsZQ/zh-cn_image_0000002821822513.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=43F1A65F6A4213226B3ADB32D8DB1D70DA7657F0D809D3CE387DA9CAFC2DB70A)按钮，选择**Rules**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/w-Hf_sZKSF-UkSLNmF0tmg/zh-cn_image_0000002821742503.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=844D7BE6922D4F03847A6BF95896FF2233031E914045FAA245881DC3347A4BCC)

2. 选择规则长度限制，包括**Quality first** 、**Token efficiency first**，默认为Token efficiency first。DevEco Studio 6.1.0 Beta2版本新增。

   * Quality first：生成代码时遵循更多规则，帮助AI获取更准确答复。
   * Token efficiency first：生成代码时优先考虑Token长度，节省Token数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/oZxmA01kTl6DzNMZbwip2Q/zh-cn_image_0000002792862608.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3C60D428DEC9413596C95354D49CD3AA4574F81487FBD40E0D761A71929A691)

3. 以有网络环境为例，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/kTHbDEXdQXOYyzV3nPxBvA/zh-cn_image_0000002821822505.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=E330FA5EC0E7B1D9B228BCC3423FEE5C5921C07B89C1F374F2AB82C9508DA7D6)图标导入规则文件。无网络时操作界面可能存在差异，以实际为准。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/A0BI4BXDQM-0tLE9udixWQ/zh-cn_image_0000002792862592.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=989DAF60C7B31A044A018AC7978920CCA5D25E848A43442117538CEDD531D4DB)

4. 选择和管理规则文件。Global Rules列表全量展示了默认规则（Default rule）、自定义规则（Custom rule）和无规则（No rules），当前仅支持选择其中一个规则。若选择No rules，则全局规则不生效。

   * 将鼠标悬停在默认规则上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/WP8AVDGaRe6Z0oFo3f5Fvg/zh-cn_image_0000002793022566.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2D0162D12CFFAA240B2A62E345C5BE72F7F2B22D0844439F860E6902133CC57)编辑图标，开发者可查看具体规则内容。
   * 将鼠标悬停在自定义规则上，会出现编辑和删除按钮，方便开发者管理自定义规则。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/DahQsHMPTYCCqzlv7v7CQQ/zh-cn_image_0000002821822507.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=D642040C19DF04A293A9663C21829A8DE8A12C421BE17FFAA2AD661620BDEC40)

## Project Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/mhGUpCLoT0u_lTpn4Ee27Q/zh-cn_image_0000002793022572.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=6984BF4EA1892D5454E294DCE4CAD1C0E459725933A97DE2CF88AF8DA85C2054)按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/ijcNfSkwSpGxWxSqDcpCLw/zh-cn_image_0000002792862594.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BA9085CF3C2C8AC68286F6F43D745A5E6E3D3666885027294B6B94247FF7644)按钮，选择**Rules**，进入配置页面。
2. 创建或导入Rule文件。

   * 创建Rule文件方法：点击**Create Rule**，工程目录中会新增/.codegenie/project_rule.md文件，在project_rule.md文件中输入规则内容。
   * 导入Rule文件方法：点击**Import Rule**，工程目录中会新增/.codegenie/project_rule.md文件，project_rule.md文件内容即为导入的规则文件内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/3GHv0lP0Tiy0CRlx07VPJQ/zh-cn_image_0000002821742505.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D08A4AC17F5C1C8E83F11298E2E54C978D326FC501CE98674C35E72F450D935)

3. 管理规则文件。将鼠标悬停在工程文件上，会出现编辑和删除按钮，方便开发者管理工程规则文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/8opkQxkkRk21_5o0DgtWPQ/zh-cn_image_0000002793022570.png?HW-CC-KV=V1&HW-CC-Date=20261128T013705Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DFF2A3EDA7AB0613A08B043807D422EBFFC2D47325AEE98C327B411976F7415)

