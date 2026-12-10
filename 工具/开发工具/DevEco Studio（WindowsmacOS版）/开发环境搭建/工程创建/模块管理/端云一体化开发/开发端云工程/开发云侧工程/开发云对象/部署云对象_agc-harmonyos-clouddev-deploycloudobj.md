# 部署云对象

完成云对象代码开发后，您可将云对象部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的云对象，批量部署则会将整个"cloudfunctions"目录下的所有云对象同时部署到HarmonyOS 开发者中心。

下文以部署单个云对象"my-cloud-object"为例，介绍如何部署云对象。

1. 右击"my-cloud-object"云对象目录，选择"Deploy 'my-cloud-object'"。 说明
   >
   > 如需批量部署多个云对象，右击"cloudfunctions"目录，选择"Deploy Cloud Functions"即可部署该目录下所有云对象。如"cloudfunctions"目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/mtKwK6FhQvuR6F7-abHAxA/zh-cn_image_0000002179338528.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=85D5A28501F3ED98BFACBCD9CE1C10FE8EE4DA8002596D9702892A44D56C45FD)
2. 您可在底部状态栏右侧查看云对象打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示当前云对象已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/Q-3llkTgTKqAZcMfWWmWuQ/zh-cn_image_0000002214704473.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=34905C50A684F1DA09331B749B46D5FE589C225921BFC86E3D661513793CA277)
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/1IUZaLlURKaPQBFhj3zkEw/zh-cn_image_0000002179498224.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A44A5F062DB8799025ED8248838C52A9FD42534FAB10910F6BD8F7B7B152EC9D)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud Functions"下的"Go to console"，进入当前项目的云函数服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/941sPKA_TjygEGfs32hHrQ/zh-cn_image_0000002214858857.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0C8D110E15007C4A6300FC289FDCFD5DADA440C2964708F2274D7B41AF6A578)

5. 查看到"my-cloud-object"云对象已成功部署至HarmonyOS 开发者中心，云对象名称与本地工程的云对象目录名相同。 部署成功后，您便可以从端侧调用云对象了，具体请参见[在端侧调用云对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokecloudobj)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/RSCyuTorT1OtRFZsrHq32Q/zh-cn_image_0000002179338540.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=009CC1C96E3671933E2B68893E9446E05AB6258B47B099EF0F8BA1DF9C5C6FE3)

