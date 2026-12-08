# 部署函数

完成函数代码开发后，您可将函数部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的函数，批量部署则会将整个"cloudfunctions"目录下的所有函数同时部署到HarmonyOS 开发者中心。

下文以部署单个函数"my-cloud-function"为例，介绍如何部署函数。

1. 右击"my-cloud-function"函数目录，选择"Deploy 'my-cloud-function'"。 说明
   >
   > 如需批量部署多个函数，右击"cloudfunctions"目录，选择"Deploy Cloud Functions"即可部署该目录下所有函数。如"cloudfunctions"目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/YB5a-sOhT2OvPbgv3tZMrQ/zh-cn_image_0000002179498368.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=A21BC2F406B46C8666C7A08DBDC48A1A2696A716BEDD5C2386964684F6AFC38B)
2. 您可在底部状态栏右侧查看函数打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示当前函数已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/Kb16ko1kRceYfvfkGFCufA/zh-cn_image_0000002179498360.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=18CE9FC22E845AB14955FE74477877C5863B56012CFA63782848774F471756D9)
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/buzgKKdcRAC4TmFHqiDZZw/zh-cn_image_0000002214858997.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BEDF708CD14265D350B8108A7846520CC66568C259D4222EFE1C23BB298B1C1)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud Functions"下的"Go to console"，进入当前项目的云函数服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/3tDiqmAuRzGz28w9YBSaEQ/zh-cn_image_0000002214704617.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=87CE38630C33FFEC5CE61AB887F163C2F3167DC6C084C5A5D10A90A07A693F0D)

5. 查看到"my-cloud-function"函数已成功部署至HarmonyOS 开发者中心，函数名称与本地工程的函数目录名相同。 部署成功后，您便可以从端侧调用云函数了，具体请参见[在端侧调用云函数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokecloudfunc)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/YL6NrW2zTnewxao6gcCiQw/zh-cn_image_0000002179338680.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=42E816F531C3CBD9D06FEE480F043EF8E9BF63A8CF68B48AF233F812C2DD10D7)

