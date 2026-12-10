# 导入和引用模块

DevEco Studio支持通过以下两种方式导入其他工程下的模块：

1. 通过[Import Module](#section14353041183813)功能，将其他HarmonyOS模块的功能代码复制到当前工程中；当前仅支持FA模型的模块导入到FA模型，Stage模型的模块导入到Stage模型。不支持FA模型的模块导入到Stage模型，或Stage模型的模块导入到FA模型。
2. 通过在[srcPath字段下配置相对路径](#section12737181153918)的方式引用其他工程下的模块，该方式仅引用模块相关信息，不会将模块代码完全复制至本地。当前支持引用其他工程下的HAR和HSP模块。

## 导入模块

1. 在菜单栏单击**File > New > Import... > Import Module。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/s4ZDRmN4ROSb5ZqmTkFq-w/zh-cn_image_0000002821822977.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F381BC5FB41F5B8343191C2A9A44D7803B404055506F2784D8B93CF2C25CE59)

2. 选择导入的模块。

   在指定路径下，选择导入的模块，单击**OK**。导入的模块可以为文件夹，也可以为zip格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/OwNQOuZbRragXhTff8CA_w/zh-cn_image_0000002793023030.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=73A21FF0E0C7C49A3034C891E8312AE07B59BC903D067BF74823C967830B085A)

## 引用模块

在工程级build-profile.json5文件中，如下图所示在modules > srcPath字段下配置工程外模块的相对路径，即可引用模块相关信息，不会将模块代码完全复制至本工程中。当前支持引用其他工程下的HAR和HSP模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/BBq90OWfTPWzuKrzP_418w/zh-cn_image_0000002793023026.png?HW-CC-KV=V1&HW-CC-Date=20261209T070902Z&HW-CC-Expire=31536000000&HW-CC-Sign=57926B4F91A16971852551AC17F0AEDFE0E9BA620C61C37740BBFFECB4CC65FB)

