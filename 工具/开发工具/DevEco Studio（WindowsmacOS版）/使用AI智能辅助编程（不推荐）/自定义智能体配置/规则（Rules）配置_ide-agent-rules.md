# 规则（Rules）配置

从DevEco Studio 6.0.2 Beta1开始，CodeGenie支持用户配置规则（Rules）。在自定义智能体模型下，智能问答时可生成更加符合Rules规范的代码。规则包括全局级别规则（Global Rules）和工程级别规则（Project Rules）。

* **Global Rules**：支持开发者自行导入规则文件（Custom rule），或使用默认规则（Default rule），或不使用规则（No rules）；规则与用户绑定，对当前用户下所有工程生效；支持添加多个自定义规则，添加后可选择是否生效。
* **Project Rules**：需开发者自行导入或创建规则；规则仅对当前工程有效；仅支持添加一个自定义规则，添加后即生效。

> 说明
>
> * 规则文件：扩展名为.md的Markdown文件，.md文件中仅二级标题及以下的规则内容生效。
> * 默认规则（Default rule）需联网使用，无网络或网络故障时用户可选择Custom rule或No rules。

## Global Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/Wtr0KjUeTTKcj3XrW2j16Q/zh-cn_image_0000002838591755.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DDF6B1DDB01E40EAB8AC56F4D2F10395EFFAC3CFD81E8AFCBA77B3805046E21)按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/2_v0tBGtQiGVuUoF5P95Qg/zh-cn_image_0000002838711771.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8130FA36634D20B38DF757D4C6580970AD17598F834DFA44F0025F1F343E411)按钮，选择**Rules**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/hin6sDUOQQmSDjTHq0pTAw/zh-cn_image_0000002810431840.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C431DDFBA8C937E0875BE502516B10E7BDF0894A82A71425EF8977D033B0F43)

2. 选择规则长度限制，包括**Quality first** 、**Token efficiency first**，默认为Token efficiency first。DevEco Studio 6.1.0 Beta2版本新增。

   * Quality first：生成代码时遵循更多规则，帮助AI获取更准确答复。
   * Token efficiency first：生成代码时优先考虑Token长度，节省Token数量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/f3-Qs55UQKy90MrxesMkXg/zh-cn_image_0000002838591749.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=4669259293235EBEA31C3521676C75E058BDDF3865594C68955170FEB108C4AF)

3. 以有网络环境为例，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/Nulk8oowSe-tUFZMMjzCrA/zh-cn_image_0000002810591830.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5442D657CA723956B0BDAE5196CF2ADAE43BDA84D88A3AF087992F5B99A32090)图标导入规则文件。无网络时操作界面可能存在差异，以实际为准。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/VuAOCjv1RbCD5Wmhq8dmWQ/zh-cn_image_0000002838711763.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=86ABB6DF1777494F73B20C61D447CBA38349F66B22A6ED7A3F00F17D71189E4D)

4. 选择和管理规则文件。Global Rules列表全量展示了默认规则（Default rule）、自定义规则（Custom rule）和无规则（No rules），当前仅支持选择其中一个规则。若选择No rules，则全局规则不生效。

   * 将鼠标悬停在默认规则上，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/rJQp8iWsTQSaQdYW1rlqXQ/zh-cn_image_0000002810591828.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=979FBB4381506411323BB3558FF2C7220534315C05D39F4630B54A06F9662C44)编辑图标，开发者可查看具体规则内容。
   * 将鼠标悬停在自定义规则上，会出现编辑和删除按钮，方便开发者管理自定义规则。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/BD-w7etTTTiV42wSPQalLQ/zh-cn_image_0000002838711761.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=54CD7390BDA55F715768B5E0A2B0D4303BCF14A9C2D8C69E5CE6CD6B0D4907F2)

## Project Rules配置

1. 点击界面右上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/gsAvQ2X9SSaR19aELl9PwQ/zh-cn_image_0000002810591834.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=28EDF83F2A3EB8533C21CA488E35513103FF43C892B0698AF6C8C6465B46F8DE)按钮，或者点击界面右上方**Settings** ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/CYc_hmVATr-NzeNfGgZW9A/zh-cn_image_0000002838711765.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=20CC0A2B8315E35E175839BDA9382591E6710040817CE658710546829D72D9D4)按钮，选择**Rules**，进入配置页面。
2. 创建或导入Rule文件。

   * 创建Rule文件方法：点击**Create Rule**，工程目录中会新增/.codegenie/project_rule.md文件，在project_rule.md文件中输入规则内容。
   * 导入Rule文件方法：点击**Import Rule**，工程目录中会新增/.codegenie/project_rule.md文件，project_rule.md文件内容即为导入的规则文件内容。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/ozIFFeD9SvikRZbYm_q25g/zh-cn_image_0000002810591836.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A16D15064A41B1C894DFA9E508A17ACE97F441055FF86420EEB8DB131AB3F1E)

3. 管理规则文件。将鼠标悬停在工程文件上，会出现编辑和删除按钮，方便开发者管理工程规则文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/hJEeSUwtR6OjjBzuLi21tw/zh-cn_image_0000002838591753.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B32F89904764391D4BD3DE5A61B1F62B5CE8D1C664F909054AC55F5AF8E0D1C)

