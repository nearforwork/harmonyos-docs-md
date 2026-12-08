# 规则（Rules）配置

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持用户配置规则（Rules）。在自定义智能体模型下，智能问答时可生成更加符合Rules规范的代码。规则包括全局级别规则（Global Rules）和工程级别规则（Project Rules）。

* **Global Rules**：支持开发者自行导入规则文件（Custom rule），或使用默认规则（Default rule），或不使用规则（No rules）；规则与用户绑定，对当前用户下所有工程生效；支持添加多个自定义规则，添加后可选择是否生效。
* **Project Rules**：需开发者自行导入或创建规则；规则仅对当前工程有效；仅支持添加一个自定义规则，添加后即生效。

> 说明
>
> * 规则文件：扩展名为.md的Markdown文件，.md文件中仅二级标题及以下的规则内容生效。
> * 默认规则（Default rule）需联网使用，无网络或网络故障时用户可选择Custom rule或No rules。

## Global Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/T-UwmWSiTOe6cyxd0VF2gQ/zh-cn_image_0000002821742517.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=1022C67F95AC286734F40931D8801B4D078452A23C03959D482FF7F913295248)按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/qvcpjZYiTIC3P3Gn3N8EDA/zh-cn_image_0000002821822513.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=943D292F2110EF75D103CF54409472ABF7CAC20799EB83AB9ACA84BF4987DA2E)按钮，选择**Rules**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/CTIJ7pSzQ6mNY3d4E8sQFw/zh-cn_image_0000002821742503.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=207C37CF2F6333931DAB43D7BD71B074953DF9E0D0F99F299A8F33E3C7D11B79)

2. 选择规则长度限制，包括**Quality first** 、**Token efficiency first**，默认为Token efficiency first。DevEco Studio 6.1.0 Beta2版本新增。

   * Quality first：生成代码时遵循更多规则，帮助AI获取更准确答复。
   * Token efficiency first：生成代码时优先考虑Token长度，节省Token数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/jGO9n_lVQ4K1gkV1o_xpmw/zh-cn_image_0000002792862608.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=400513387099FADF9D53D01BC2D9DBDB2D7BECD04E014E4ECA681E0D5A6809FE)

3. 以有网络环境为例，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/gktj8OLNSr2SdxiP32SXDQ/zh-cn_image_0000002821822505.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=61FD22C3080CE660DD43C03ECA4EBD55E32EFE5E7E1341AF23DFFF74E871200C)图标导入规则文件。无网络时操作界面可能存在差异，以实际为准。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/1jMTzU35RXKGgNLeCHimTQ/zh-cn_image_0000002792862592.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8F9E939B98B8B475ED1B6D082BB035F6A2719E6934999D233E7453ADE81321A)

4. 选择和管理规则文件。Global Rules列表全量展示了默认规则（Default rule）、自定义规则（Custom rule）和无规则（No rules），当前仅支持选择其中一个规则。若选择No rules，则全局规则不生效。

   * 将鼠标悬停在默认规则上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/maR7XglFQZy3cP7kXBhRbg/zh-cn_image_0000002793022566.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=AAF450E90AEAE8F4CD99DA8B70ADAD959333C5CC15CDD3121897FEFEC3A21EF8)编辑图标，开发者可查看具体规则内容。
   * 将鼠标悬停在自定义规则上，会出现编辑和删除按钮，方便开发者管理自定义规则。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/QBVReqkZSjCx71XHdINNhA/zh-cn_image_0000002821822507.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF2604464F3267354264C3529BE25732F9D8EC8E0EA4E8615A0D322C37123F17)

## Project Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/sLIdFYLRTXueMIlfRBwA8Q/zh-cn_image_0000002793022572.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=5E0BCC805926EA9094AAF59A6E8CDC266405CE8F316BD03E03428A964F2F114D)按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/O3PQoOfjQ0ehp30dUopf0w/zh-cn_image_0000002792862594.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=0CABA9241B70DD18158157ADD1BE42C68A5027D9BC97742C3DFCECEC6A54AE41)按钮，选择**Rules**，进入配置页面。
2. 创建或导入Rule文件。

   * 创建Rule文件方法：点击**Create Rule**，工程目录中会新增/.codegenie/project_rule.md文件，在project_rule.md文件中输入规则内容。
   * 导入Rule文件方法：点击**Import Rule**，工程目录中会新增/.codegenie/project_rule.md文件，project_rule.md文件内容即为导入的规则文件内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/BCrVfsmiREuTjLnL7LPShQ/zh-cn_image_0000002821742505.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8BA9BDDE7913433137DD3AB8AE6602D7E923B71EF95447EFB05D3603A11F9BA)

3. 管理规则文件。将鼠标悬停在工程文件上，会出现编辑和删除按钮，方便开发者管理工程规则文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/WritNUNcStiHvFN32HOXcQ/zh-cn_image_0000002793022570.png?HW-CC-KV=V1&HW-CC-Date=20261208T063338Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EB619F489F5F808DCAC0EEC9EC11C57351CD17042E056F522C3F0F280C61DC2)

