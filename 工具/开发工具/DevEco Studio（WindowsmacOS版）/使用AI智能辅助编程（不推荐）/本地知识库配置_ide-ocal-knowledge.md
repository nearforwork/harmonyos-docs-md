# 本地知识库配置

从DevEco Studio 6.0.0 Beta5开始，CodeGenie允许用户导入设计文档和代码等文件形成文档集，多个文档集组合成本地知识库。智能问答时，根据用户输入内容检索本地知识库以提升AI生成的能力。

## 操作步骤

1. 点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> CodeGenie** **> Knowledge >** **Docs** ，或在DevEco Studio右侧边栏点击**CodeGenie** （或输入快捷键**Alt/Option+U** ）**>** **@** **Add Context** **> Docs > Set Local Knowledge Base**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/4nc2YIMLTvqtSxL81xQQlg/zh-cn_image_0000002793023706.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9F86B8308C5C140EDEDD69BBC909AC18031399E6F999119A2E67D29E448A3D3)

2. 首次打开时，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/zKZQ8ZUST_e7dUnYGuANLg/zh-cn_image_0000002792863738.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BD63B0DF64916759A482C6B2E375BB89897E3AD8B73763EFD3FD95F1FA04D68 "单击放大")按钮，填写相关信息，创建文档集。

   * **Knowledge Base Path**：知识库保存路径。在同一个路径下保存的文档集，会形成一个知识库。
   * **Document set name**：文档集名称。
   * **Description**：可选，文档集描述。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/LpVlcifZSBSwFYdWNvuw5Q/zh-cn_image_0000002821823657.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=C57D588D4FA7027E71164BAE4A1A4DA57EC9E051C07CDE588184538CC57BDE6C)

3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/FjkMdxB5QmCJeLyoLBdLOA/zh-cn_image_0000002793023702.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F7404FECA8DEB081DD5B6B206E3D2DADF27745E6B40671FA5BBF7CAB38DAC0A "单击放大")按钮，添加文档集中的文件，添加成功的文件在下方展示。

   > 说明
   > 1. 支持的文件格式：txt、md、json、html、cpp、ets、ts、js。
   > 2. 单个文档集中文件个数：不超过1000个。
   > 3. 单个文件大小：不超过10M。
   > 4. 单个知识库中文档集个数：不超过20个。
   > 5. 单个知识库大小：不超过50M。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/cfhf94zGTJC-aE-QJ9xgiQ/zh-cn_image_0000002821743647.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=696F30B977D75E31110E3FB0E04C41D382BDD4F98206E179F139D71C0AC326A6)

4. 点击"**OK** "，完成本地知识库配置和同步，在DevEco Studio页面下方**Storing document set**可查看同步进度。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/DXrVfyCLTF-1xELKJRCiig/zh-cn_image_0000002821743651.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=728DAFB46FDBB5ED096B8E60E4207CC133C9D3453CAFF5B7E922D9AC458290CF "单击放大")

5. 同步完成后，在对话框中输入**@** 符号选择**Docs** ，或点击上方**@** **Add Context** **> Docs**，选择需要的文档集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/42TWcd4OQ_Wayvyj2Awd7g/zh-cn_image_0000002821823653.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3B7D5066A72D7ADACA10FFFAD8A6794F3B63825A90CFF915841FFED2BFA7950)

6. 选择代码文件进行问答，具体请参考[智能问答](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-harmonyos-ask)。

