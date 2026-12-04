# 部署函数

完成函数代码开发后，您可将函数部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的函数，批量部署则会将整个"cloudfunctions"目录下的所有函数同时部署到HarmonyOS 开发者中心。

下文以部署单个函数"my-cloud-function"为例，介绍如何部署函数。

1. 右击"my-cloud-function"函数目录，选择"Deploy 'my-cloud-function'"。 说明
   >
   > 如需批量部署多个函数，右击"cloudfunctions"目录，选择"Deploy Cloud Functions"即可部署该目录下所有函数。如"cloudfunctions"目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/B0bwn2ZSQi2wZeskPDcd5A/zh-cn_image_0000002179498368.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=79FCE61FC004520B992FCDC59F61D97F4FEBADE110E3ACC98EA2A0BD4751412E)
2. 您可在底部状态栏右侧查看函数打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示当前函数已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/ygqAVWvSQ5C-BzrUCvuuFg/zh-cn_image_0000002179498360.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=56E0542965A8E3D2366CACF4937AD1AEC7B1A9C67AD494A623A01AB5106F8642)
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/zQofPwLYQVyDMAa43aw7Uw/zh-cn_image_0000002214858997.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=6ED12B7B3D8EE2253637019EC17A9F03132502F8D7CA7C49D68A8AFFFDF6A590)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud Functions"下的"Go to console"，进入当前项目的云函数服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/CDQL-TIWSGylikiJ35Nztg/zh-cn_image_0000002214704617.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=05CF2DFB54FF63A2B183C310200391A39D3891501FCBFA2C99E3BF7DABAFFC3F)

5. 查看到"my-cloud-function"函数已成功部署至HarmonyOS 开发者中心，函数名称与本地工程的函数目录名相同。 部署成功后，您便可以从端侧调用云函数了，具体请参见[在端侧调用云函数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokecloudfunc)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/UkLYFcbrTeeVnZ0e3E_iFQ/zh-cn_image_0000002179338680.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC0833F7A555AE62C7E617E0A5B68DB4AFC65FB1586EE93BAF2360BDC97192A0)

