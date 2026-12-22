# 部署云对象

完成云对象代码开发后，您可将云对象部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的云对象，批量部署则会将整个"cloudfunctions"目录下的所有云对象同时部署到HarmonyOS 开发者中心。

下文以部署单个云对象"my-cloud-object"为例，介绍如何部署云对象。

1. 右击"my-cloud-object"云对象目录，选择"Deploy 'my-cloud-object'"。 说明
   >
   > 如需批量部署多个云对象，右击"cloudfunctions"目录，选择"Deploy Cloud Functions"即可部署该目录下所有云对象。如"cloudfunctions"目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/knKH6thsRZ6pd9ZcPYMlzQ/zh-cn_image_0000002179338528.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB593E63F310D40EA1E80FB59AB20FB8AFE6099918FE6CF8C732739ECC29EDF2)
2. 您可在底部状态栏右侧查看云对象打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示当前云对象已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/FNDPHK2KRoW3N0gkfH8D6Q/zh-cn_image_0000002214704473.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=429850492D3F04BAD8015FBA02151B892F477DB5CAF7B0729256176621233A4F)
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/gkng-3moSY-MmstgROgG_w/zh-cn_image_0000002179498224.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF387013FB482E6891B8F27D4E106DAE723981C35212B6F9A213A3AD65E715C2)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud Functions"下的"Go to console"，进入当前项目的云函数服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/RgRXBA5ETGuO-9Zzh8Bjog/zh-cn_image_0000002214858857.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5CAFACA9BADF51D8F82B868D1E56E315CDB3084D00A2704ACBE4B564651F05C)

5. 查看到"my-cloud-object"云对象已成功部署至HarmonyOS 开发者中心，云对象名称与本地工程的云对象目录名相同。 部署成功后，您便可以从端侧调用云对象了，具体请参见[在端侧调用云对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokecloudobj)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/6f99LiXYQH64uWIW_-JaJg/zh-cn_image_0000002179338540.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A1FB2DECD0ABAE1A1EB5A715F89D2423A28DAAF34DFEC1761D3327EC9015C8B3)

