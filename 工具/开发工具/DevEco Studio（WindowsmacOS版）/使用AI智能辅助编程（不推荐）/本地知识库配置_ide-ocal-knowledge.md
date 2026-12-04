# 本地知识库配置

从DevEco Studio 6.0.0 Beta5开始，CodeGenie允许用户导入设计文档和代码等文件形成文档集，多个文档集组合成本地知识库。智能问答时，根据用户输入内容检索本地知识库以提升AI生成的能力。

## 操作步骤

1. 点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> CodeGenie** **> Knowledge >** **Docs** ，或在DevEco Studio右侧边栏点击**CodeGenie** （或输入快捷键**Alt/Option+U** ）**>** **@** **Add Context** **> Docs > Set Local Knowledge Base**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/wvkI4CJxRUSkaP-XyGWxNA/zh-cn_image_0000002793023706.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=4647C9D49B8EB5188CD6B36FA4A8D9F6352783B497673AA20FCA622563C9D6D4)

2. 首次打开时，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/kBzyZdPeSZm8twMA4IOVTA/zh-cn_image_0000002792863738.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=F87E35E6E0EBCFFBB4F3938A3088423D9D8935D2FD729E9C24868FDB9D4AFE4A "点击放大")按钮，填写相关信息，创建文档集。

   * **Knowledge Base Path**：知识库保存路径。在同一个路径下保存的文档集，会形成一个知识库。
   * **Document set name**：文档集名称。
   * **Description**：可选，文档集描述。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/KiuvX27GTJOTEe3o-JMTQw/zh-cn_image_0000002821823657.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=599F5FED1082056AB68539B64CE237CA2B081F842E24841D6E91DF064EE12FD2)

3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/uiGsWTqHRA2uO_Lx9JFbKQ/zh-cn_image_0000002793023702.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7D4D3FDD10BE9D53A1B5D86BFACC6F303C53096B0D0926DBDEFA9FD09EC94A1 "点击放大")按钮，添加文档集中的文件，添加成功的文件在下方展示。

   > 说明
   > 1. 支持的文件格式：txt、md、json、html、cpp、ets、ts、js。
   > 2. 单个文档集中文件个数：不超过1000个。
   > 3. 单个文件大小：不超过10M。
   > 4. 单个知识库中文档集个数：不超过20个。
   > 5. 单个知识库大小：不超过50M。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/EGSfO9AyThqVf9oVyDCxkg/zh-cn_image_0000002821743647.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=48F841DCE08251C7BC00F888C92285B5AE816D7076904143D792F3EB7443B240)

4. 点击"**OK** "，完成本地知识库配置和同步，在DevEco Studio页面下方**Storing document set**可查看同步进度。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/lVuCw2WUTo2_PoHhHNqFMA/zh-cn_image_0000002821743651.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE169C28824C87792A1563804901FBCF084C693EB9E60C9646CB0D6A9216960B "点击放大")

5. 同步完成后，在对话框中输入**@** 符号选择**Docs** ，或点击上方**@** **Add Context** **> Docs**，选择需要的文档集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/8sKZ1Cj-RTWUNqMms0cxxw/zh-cn_image_0000002821823653.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=6453353A5DA43CD71C1EC11F18268F6E78FE4A77F851A6B2AA6CE5B040F3B218)

6. 选择代码文件进行问答，具体请参考[智能问答](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-harmonyos-ask)。

