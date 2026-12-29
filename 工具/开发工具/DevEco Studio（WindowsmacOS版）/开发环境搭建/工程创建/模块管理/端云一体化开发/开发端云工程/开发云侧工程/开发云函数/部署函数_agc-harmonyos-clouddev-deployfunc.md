# 部署函数

完成函数代码开发后，您可将函数部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的函数，批量部署则会将整个"cloudfunctions"目录下的所有函数同时部署到HarmonyOS 开发者中心。

下文以部署单个函数"my-cloud-function"为例，介绍如何部署函数。

1. 右击"my-cloud-function"函数目录，选择"Deploy 'my-cloud-function'"。 说明
   >
   > 如需批量部署多个函数，右击"cloudfunctions"目录，选择"Deploy Cloud Functions"即可部署该目录下所有函数。如"cloudfunctions"目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/O9I3LSC_S4WEisUvg5TTZQ/zh-cn_image_0000002179498368.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFAED0E9ACB8355256E973EE94A8D6AF1778BD0D5E34BFAA092610AAF3DDF0F9)
2. 您可在底部状态栏右侧查看函数打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示当前函数已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/gFozflbwSsuSvhhjakMz5Q/zh-cn_image_0000002179498360.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=3962E48EDDC18FACE12E5F1099DD56BBE53051313629C8920D7C3EE11C96EE77)
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Y9d7EYr8Sz60EnTLL346wA/zh-cn_image_0000002214858997.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D3128D7BBFF4AACB9D5169421A5416CA8CD520598E758B63E49F355BC7E4C73)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud Functions"下的"Go to console"，进入当前项目的云函数服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/Wfor8_SgRpuYQDlvv6-HjA/zh-cn_image_0000002214704617.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF2CC41942E6CBB9C70DE680A4D1BCD88559982B06C44218B541509C8A80715C)

5. 查看到"my-cloud-function"函数已成功部署至HarmonyOS 开发者中心，函数名称与本地工程的函数目录名相同。 部署成功后，您便可以从端侧调用云函数了，具体请参见[在端侧调用云函数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokecloudfunc)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/dejAqXMeQ1mKfEpUTeCoaQ/zh-cn_image_0000002179338680.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=614958FDE9159471FF71D96D0B365656DEDCCF2BD39B384015B4BEE7964FE70D)

