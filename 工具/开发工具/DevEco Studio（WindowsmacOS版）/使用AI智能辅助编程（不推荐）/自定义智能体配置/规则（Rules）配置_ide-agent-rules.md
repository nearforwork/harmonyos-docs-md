# 规则（Rules）配置

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持用户配置规则（Rules）。在自定义智能体模型下，智能问答时可生成更加符合Rules规范的代码。规则包括全局级别规则（Global Rules）和工程级别规则（Project Rules）。

* **Global Rules**：支持开发者自行导入规则文件（Custom rule），或使用默认规则（Default rule），或不使用规则（No rules）；规则与用户绑定，对当前用户下所有工程生效；支持添加多个自定义规则，添加后可选择是否生效。
* **Project Rules**：需开发者自行导入或创建规则；规则仅对当前工程有效；仅支持添加一个自定义规则，添加后即生效。

> 说明
>
> * 规则文件：扩展名为.md的Markdown文件，.md文件中仅二级标题及以下的规则内容生效。
> * 默认规则（Default rule）需联网使用，无网络或网络故障时用户可选择Custom rule或No rules。

## Global Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/K8TUGuOPTTyFzhpvn87BYg/zh-cn_image_0000002821742517.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6F16DAE80FA633D79CFC5E2B42D7BB2F4AC9B7285F0C20BBB7A017ECD9427EF)按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/U3pA6AunSzy-C-v1b1P-LA/zh-cn_image_0000002821822513.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FDCEF78A88F11048479E517D9E4EA87949F12A54C70EFE46012CAAC28500E7D)按钮，选择**Rules**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/9r1dGKGeQEanVOwY4627IA/zh-cn_image_0000002821742503.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6EE5341A9AB302DFE064A7858E20B39EB35DAB81058A963FAE9F1A8EF3E2EB5)

2. 选择规则长度限制，包括**Quality first** 、**Token efficiency first**，默认为Token efficiency first。DevEco Studio 6.1.0 Beta2版本新增。

   * Quality first：生成代码时遵循更多规则，帮助AI获取更准确答复。
   * Token efficiency first：生成代码时优先考虑Token长度，节省Token数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/Y9deG8jZSv6NHg_4R4wKRg/zh-cn_image_0000002792862608.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=27B92FDB91A6FAAEAC5D8066EC3E0DB6DFBB816CE8607C933FD8547F5276D443)

3. 以有网络环境为例，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/mdVF8fbLTOu74x4cKZqnMg/zh-cn_image_0000002821822505.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=7527A38F47D469A8CE77567E87D54BD653DAE2CBC728E94C2620680B207EBBF2)图标导入规则文件。无网络时操作界面可能存在差异，以实际为准。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/5KWzvkgSTgy8nOUWFMcNAw/zh-cn_image_0000002792862592.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E849FFB21B5BC24F8E72B8CB7D348276DEE5BBF581B6B27BE3C1D1539BA87CD)

4. 选择和管理规则文件。Global Rules列表全量展示了默认规则（Default rule）、自定义规则（Custom rule）和无规则（No rules），当前仅支持选择其中一个规则。若选择No rules，则全局规则不生效。

   * 将鼠标悬停在默认规则上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/Za7wS_I9QxmrhQ_vfMJt8g/zh-cn_image_0000002793022566.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=3F3451D66B3BABFDC4C915DD3F2B98534D5340D012269933447094A3D0B1089C)编辑图标，开发者可查看具体规则内容。
   * 将鼠标悬停在自定义规则上，会出现编辑和删除按钮，方便开发者管理自定义规则。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/OJH9PexmTJS7LS4P2ifadg/zh-cn_image_0000002821822507.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=070CC9C33C3CF673F493A308714C545E9018F5EE3F450122830A8EBC18046DB0)

## Project Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/TdJhJK3SQ1iN_1FJEnVs2Q/zh-cn_image_0000002793022572.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=66DBF17F2E7CBC427204355075D0E66F9A7AEB002CD2359801282FC3F8A22A11)按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/f-BgZuW3TgC_yFej6e1Xfw/zh-cn_image_0000002792862594.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4C47BFE17547264D6D192819255B3016B191B58D49592A14EEFCC359E127E0A)按钮，选择**Rules**，进入配置页面。
2. 创建或导入Rule文件。

   * 创建Rule文件方法：点击**Create Rule**，工程目录中会新增/.codegenie/project_rule.md文件，在project_rule.md文件中输入规则内容。
   * 导入Rule文件方法：点击**Import Rule**，工程目录中会新增/.codegenie/project_rule.md文件，project_rule.md文件内容即为导入的规则文件内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/Vnqqmyq4TZimOmm9aSS0VA/zh-cn_image_0000002821742505.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=C08A147118E23A18745C60D437568F0DC76F79C4F985FDF69F30167D4ADE9513)

3. 管理规则文件。将鼠标悬停在工程文件上，会出现编辑和删除按钮，方便开发者管理工程规则文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/Fs95mCNhRoyDCnDPnvRZ2g/zh-cn_image_0000002793022570.png?HW-CC-KV=V1&HW-CC-Date=20261229T071833Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5B64612137CFA3554B8E5B9F99893B88B379E9F1B8D5F3ADF11F6B9B7CA7509)

