# 部署云对象

完成云对象代码开发后，您可将云对象部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的云对象，批量部署则会将整个"cloudfunctions"目录下的所有云对象同时部署到HarmonyOS 开发者中心。

下文以部署单个云对象"my-cloud-object"为例，介绍如何部署云对象。

1. 右击"my-cloud-object"云对象目录，选择"Deploy 'my-cloud-object'"。 说明
   >
   > 如需批量部署多个云对象，右击"cloudfunctions"目录，选择"Deploy Cloud Functions"即可部署该目录下所有云对象。如"cloudfunctions"目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/Dku6yg2zSq26Sp24aAaTKA/zh-cn_image_0000002179338528.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=31727C7211F526B1A562728300447410F45F026082E42BE64C15D6391ECC798B)
2. 您可在底部状态栏右侧查看云对象打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示当前云对象已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/vwlHtDU5S5K38xJk7_MIEA/zh-cn_image_0000002214704473.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD004594540A81B93B8A59C2154E189AA86B0352D63A75BFE690EE14D291D2C5)
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/4fc1gPVmRqeBpzHZDXWtVg/zh-cn_image_0000002179498224.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=52CD3F9259C9C97ADA1B7275C261EEBFA3153E638E66131A1A4E880A0DEE1B81)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud Functions"下的"Go to console"，进入当前项目的云函数服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/Zy3MscwjTeWZMhK1yzdH-g/zh-cn_image_0000002214858857.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C84DD66975A952461C1CE16A822E17F01EF5E6280BF6BA1972432C1C1181B09)

5. 查看到"my-cloud-object"云对象已成功部署至HarmonyOS 开发者中心，云对象名称与本地工程的云对象目录名相同。 部署成功后，您便可以从端侧调用云对象了，具体请参见[在端侧调用云对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokecloudobj)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/CdJjeg99T7yL9GcXWaN3-w/zh-cn_image_0000002179338540.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7166F1534EA3EC242D059E33E173660AE53383B3D562E08A4F5102ECC5D226A)

