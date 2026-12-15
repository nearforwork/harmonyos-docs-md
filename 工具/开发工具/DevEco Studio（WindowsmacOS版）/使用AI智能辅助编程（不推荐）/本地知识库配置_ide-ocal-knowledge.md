# 本地知识库配置

从DevEco Studio 6.0.0 Beta5开始，CodeGenie允许用户导入设计文档和代码等文件形成文档集，多个文档集组合成本地知识库。智能问答时，根据用户输入内容检索本地知识库以提升AI生成的能力。

## 操作步骤

1. 点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> CodeGenie** **> Knowledge >** **Docs** ，或在DevEco Studio右侧边栏点击**CodeGenie** （或输入快捷键**Alt/Option+U** ）**>** **@** **Add Context** **> Docs > Set Local Knowledge Base**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/x3rv2afQTVK8LCKNvimTDA/zh-cn_image_0000002793023706.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CB5CAD39150961A44C6108EF295B4B4E0FBA171B6583B3F7E4F09F96C167F6B)

2. 首次打开时，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/b6wBlDDXTgan-LHZ4qS8eA/zh-cn_image_0000002792863738.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAB5236F3810FDAD177D507C566296D4728A243D97B3BEAC35A195281CF6DB2A "单击放大")按钮，填写相关信息，创建文档集。

   * **Knowledge Base Path**：知识库保存路径。在同一个路径下保存的文档集，会形成一个知识库。
   * **Document set name**：文档集名称。
   * **Description**：可选，文档集描述。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/zy6FeOf-TTmvWr6_v2C_QA/zh-cn_image_0000002821823657.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=2503011E647AA3060DEDA572621A6D85ED509B4ABF8EC0869DEFF052BCAA17D1)

3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/TQ0JWq4SRUSWDhwywwHf9g/zh-cn_image_0000002793023702.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=532CAF6D385B16218A9C1070213FCDCEF3F3D83A014D7E27D649F6DE81F691D2 "单击放大")按钮，添加文档集中的文件，添加成功的文件在下方展示。

   > 说明
   > 1. 支持的文件格式：txt、md、json、html、cpp、ets、ts、js。
   > 2. 单个文档集中文件个数：不超过1000个。
   > 3. 单个文件大小：不超过10M。
   > 4. 单个知识库中文档集个数：不超过20个。
   > 5. 单个知识库大小：不超过50M。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/9XVomweWS8WC-ctKgbQzsg/zh-cn_image_0000002821743647.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=25C36FB16BC929712B04F216867E45324FC4BD19A3FDD0B7461F2B661890E2D0)

4. 点击"**OK** "，完成本地知识库配置和同步，在DevEco Studio页面下方**Storing document set**可查看同步进度。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/cSksxln4TriRTjWPLDadxA/zh-cn_image_0000002821743651.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D588132F6C8970DFA77294700461C6C9FC1CC1F610AB0B571B998C64F355A56 "单击放大")

5. 同步完成后，在对话框中输入**@** 符号选择**Docs** ，或点击上方**@** **Add Context** **> Docs**，选择需要的文档集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/WQTzzJcfSdehQzZLPIUBAA/zh-cn_image_0000002821823653.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=5661660F3A152EAEADB99546D3C9F7B10C9AAF547D8C527204EE50A447E46B43)

6. 选择代码文件进行问答，具体请参考[智能问答](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-harmonyos-ask)。

