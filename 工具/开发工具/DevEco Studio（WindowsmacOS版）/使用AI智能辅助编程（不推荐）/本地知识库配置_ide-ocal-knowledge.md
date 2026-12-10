# 本地知识库配置

从DevEco Studio 6.0.0 Beta5开始，CodeGenie允许用户导入设计文档和代码等文件形成文档集，多个文档集组合成本地知识库。智能问答时，根据用户输入内容检索本地知识库以提升AI生成的能力。

## 操作步骤

1. 点击**File > Settings** （macOS为**DevEco Studio > Preferences/Settings** ）**> CodeGenie** **> Knowledge >** **Docs** ，或在DevEco Studio右侧边栏点击**CodeGenie** （或输入快捷键**Alt/Option+U** ）**>** **@** **Add Context** **> Docs > Set Local Knowledge Base**，进入配置页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c/v3/UiMKon8XRB2uij81tEKaPw/zh-cn_image_0000002793023706.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A0241CD9FFD2B7943431E5DFF21B5E557E82386783529D55F15C79B9B0AF3DD)

2. 首次打开时，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/yoTFF2GYQFy3hy2MlbQUjw/zh-cn_image_0000002792863738.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E13860EF007C0DA1B2C9B5B7A7628DD683600E4C723BE89011A1D1D99BA66D4 "单击放大")按钮，填写相关信息，创建文档集。

   * **Knowledge Base Path**：知识库保存路径。在同一个路径下保存的文档集，会形成一个知识库。
   * **Document set name**：文档集名称。
   * **Description**：可选，文档集描述。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/k1xf4b0XSYSo8pmDARf0_A/zh-cn_image_0000002821823657.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CF8852D5B86C9A922DE4C5D51F207D72C4BA1F9016952EC7F97B18BAD0B9097)

3. 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/P7I6rS1PTBedURWtXsiArA/zh-cn_image_0000002793023702.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=70C1AE1B4C953B57FB3438269B3D6C8AE918D53A35B525136B5FF0E3FD4F25CF "单击放大")按钮，添加文档集中的文件，添加成功的文件在下方展示。

   > 说明
   > 1. 支持的文件格式：txt、md、json、html、cpp、ets、ts、js。
   > 2. 单个文档集中文件个数：不超过1000个。
   > 3. 单个文件大小：不超过10M。
   > 4. 单个知识库中文档集个数：不超过20个。
   > 5. 单个知识库大小：不超过50M。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/NV2mEj4oSr6skMY-zIZL1Q/zh-cn_image_0000002821743647.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=83DF26A3EB57F331A62852C169CAA0321E61BF85D818722F9C990DFDF389CEB6)

4. 点击"**OK** "，完成本地知识库配置和同步，在DevEco Studio页面下方**Storing document set**可查看同步进度。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/DJyjsPbxTwy5_WmyXl_j0Q/zh-cn_image_0000002821743651.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FB954813D6E04422C8D95CA0A3EEFCB142AE881F5A0E5E89BC3CD854C2849EC "单击放大")

5. 同步完成后，在对话框中输入**@** 符号选择**Docs** ，或点击上方**@** **Add Context** **> Docs**，选择需要的文档集。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/ybO08Ub4RJaGAWGUS6a8Gg/zh-cn_image_0000002821823653.png?HW-CC-KV=V1&HW-CC-Date=20261209T070903Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9510DEB18A9E7ABF5CBBAB4C5575D0EBD6DE91437CC6300B6D44D6F54F425C9)

6. 选择代码文件进行问答，具体请参考[智能问答](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-harmonyos-ask)。

