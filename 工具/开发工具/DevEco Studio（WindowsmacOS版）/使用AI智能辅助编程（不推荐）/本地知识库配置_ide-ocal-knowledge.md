# 本地知识库配置

从DevEco Studio 6.0.0 Beta5开始，CodeGenie允许用户导入设计文档和代码等文件形成文档集，多个文档集组合成本地知识库。智能问答时，根据用户输入内容检索本地知识库以提升AI生成的能力。

## 操作步骤

1. 点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> CodeGenie** **> Knowledge >** **Docs** ，或在DevEco Studio右侧边栏点击**CodeGenie** （或输入快捷键**Alt/Option+U** ）**>** **@** **Add Context** **> Docs > Set Local Knowledge Base**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/MbgvhTErRYSeaJFVX_XpUg/zh-cn_image_0000002793023706.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=3424F55E5217DB2AEC0E177CA671E311AAE62A105075C735575329DAF267054E)

2. 首次打开时，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/kWv-QrY6S_as_ePA53lJ8Q/zh-cn_image_0000002792863738.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=BACC77A24EE017BE50B8520385FADFA22790FC9CB3AEE0055B70CBCB3C59101B "单击放大")按钮，填写相关信息，创建文档集。

   * **Knowledge Base Path**：知识库保存路径。在同一个路径下保存的文档集，会形成一个知识库。
   * **Document set name**：文档集名称。
   * **Description**：可选，文档集描述。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/6CA296m7RTiTkBrUHbreMA/zh-cn_image_0000002821823657.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=2250D83FCDD217020AACD98086553B54A4D2104805FE2CDE1CEEF42D7C280B17)

3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/hvsY4-7HThCssS-F65w29Q/zh-cn_image_0000002793023702.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A67219803803C1C40734194FFD12A161EE554AB4B1FD277BDA13086E25698607 "单击放大")按钮，添加文档集中的文件，添加成功的文件在下方展示。

   > 说明
   > 1. 支持的文件格式：txt、md、json、html、cpp、ets、ts、js。
   > 2. 单个文档集中文件个数：不超过1000个。
   > 3. 单个文件大小：不超过10M。
   > 4. 单个知识库中文档集个数：不超过20个。
   > 5. 单个知识库大小：不超过50M。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/IdtyzjcfT5ey6NYnx-1PoA/zh-cn_image_0000002821743647.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=A83906733BF8DEEBE39BB3BCF238162E2564619C7275DB960C482D24F7EEE0F5)

4. 点击"**OK** "，完成本地知识库配置和同步，在DevEco Studio页面下方**Storing document set**可查看同步进度。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/y_IewtQ0S5OGy9jmlZNSEA/zh-cn_image_0000002821743651.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CAE559D8C74D64AD01CDE21DC8A5965152D2C5595CA71946C1BBE31A3B39E3B "单击放大")

5. 同步完成后，在对话框中输入**@** 符号选择**Docs** ，或点击上方**@** **Add Context** **> Docs**，选择需要的文档集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/5h_b_NWkQ7SLqOVzO9j15g/zh-cn_image_0000002821823653.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A7855BE987DBAC8CD723C8F8FACC71177DBFD9B455FCB3A8D0F21DBF0D599AE)

6. 选择代码文件进行问答，具体请参考[智能问答](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-harmonyos-ask)。

