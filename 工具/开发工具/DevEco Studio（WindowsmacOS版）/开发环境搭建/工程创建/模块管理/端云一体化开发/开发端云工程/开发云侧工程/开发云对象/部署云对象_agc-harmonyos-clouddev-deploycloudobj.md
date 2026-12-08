# 部署云对象

完成云对象代码开发后，您可将云对象部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的云对象，批量部署则会将整个"cloudfunctions"目录下的所有云对象同时部署到HarmonyOS 开发者中心。

下文以部署单个云对象"my-cloud-object"为例，介绍如何部署云对象。

1. 右击"my-cloud-object"云对象目录，选择"Deploy 'my-cloud-object'"。 说明
   >
   > 如需批量部署多个云对象，右击"cloudfunctions"目录，选择"Deploy Cloud Functions"即可部署该目录下所有云对象。如"cloudfunctions"目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/_gHKEahoRrKZB-dd_g2SRw/zh-cn_image_0000002179338528.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AC1A5EE783D363419617027DE6B73C975C04DDDCF0B196F29E5759F753BA1C3)
2. 您可在底部状态栏右侧查看云对象打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示当前云对象已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/VuKncRpoTkC3zA6WNFiIdg/zh-cn_image_0000002214704473.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=07BC2C057B2D33FC2B5E36900CA2D2643F1B4CD672B9366A7311427987E690A9)
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/7FPGuLpwR9SBgFOkbBx48w/zh-cn_image_0000002179498224.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=63769397A8388916AF5395F83A5B25F9E3C2737C927321019D740087B41CA812)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud Functions"下的"Go to console"，进入当前项目的云函数服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/Of04ObzXQCWmMspTw1lPeg/zh-cn_image_0000002214858857.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DD3ACD609FA18DABB1449C2E26F7173D0DE8A6F82DE18BEF4271DE828321BF0)

5. 查看到"my-cloud-object"云对象已成功部署至HarmonyOS 开发者中心，云对象名称与本地工程的云对象目录名相同。 部署成功后，您便可以从端侧调用云对象了，具体请参见[在端侧调用云对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokecloudobj)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/uliyAxMsSFSzgViMuqE8HQ/zh-cn_image_0000002179338540.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=2955A0AAC19D95FA84CB472F8B7487B97CA7A383BC5422197CEF521F55AEEC15)

