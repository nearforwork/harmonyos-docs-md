# 导入和引用模块

DevEco Studio支持通过以下两种方式导入其他工程下的模块：

1. 通过[Import Module](#section14353041183813)功能，将其他HarmonyOS模块的功能代码复制到当前工程中；当前仅支持FA模型的模块导入到FA模型，Stage模型的模块导入到Stage模型。不支持FA模型的模块导入到Stage模型，或Stage模型的模块导入到FA模型。
2. 通过在[srcPath字段下配置相对路径](#section12737181153918)的方式引用其他工程下的模块，该方式仅引用模块相关信息，不会将模块代码完全复制至本地。当前支持引用其他工程下的HAR和HSP模块。

## 导入模块

1. 在菜单栏单击**File > New > Import... > Import Module。**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/YNKwpgwySAO8jKv-0UqaUA/zh-cn_image_0000002821822977.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9B008B5FE8AFA2B8A75640B5851B9F31B9F1E1F29DC3DE50D7636F530E39284)

2. 选择导入的模块。

   在指定路径下，选择导入的模块，单击**OK**。导入的模块可以为文件夹，也可以为zip格式。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/FKrbrDDcRzCyorDBtFpX7w/zh-cn_image_0000002793023030.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=73F1C5F07BE04730DF32EE0601514CD024900ABE78472FC6A7EBEC9467A3A871)

## 引用模块

在工程级build-profile.json5文件中，如下图所示在modules > srcPath字段下配置工程外模块的相对路径，即可引用模块相关信息，不会将模块代码完全复制至本工程中。当前支持引用其他工程下的HAR和HSP模块。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/N5ZLK4SoRbqY_S4uehr8bQ/zh-cn_image_0000002793023026.png?HW-CC-KV=V1&HW-CC-Date=20261217T034402Z&HW-CC-Expire=31536000000&HW-CC-Sign=AFC3B3B366C11E48A0FB9354656440F3350CBFB4579A554D44EE9010E9E1BEB3)

