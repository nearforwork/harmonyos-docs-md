# 部署云对象

完成云对象代码开发后，您可将云对象部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的云对象，批量部署则会将整个"cloudfunctions"目录下的所有云对象同时部署到HarmonyOS 开发者中心。

下文以部署单个云对象"my-cloud-object"为例，介绍如何部署云对象。

1. 右击"my-cloud-object"云对象目录，选择"Deploy 'my-cloud-object'"。 说明
   >
   > 如需批量部署多个云对象，右击"cloudfunctions"目录，选择"Deploy Cloud Functions"即可部署该目录下所有云对象。如"cloudfunctions"目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/CHVi6V8YSxSyG8tmB3pStg/zh-cn_image_0000002179338528.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=D75BD345CF18DDE7DCAE7B04A4A9285034481FC8D28A8CE60BADA7B3E373D3D4)
2. 您可在底部状态栏右侧查看云对象打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示当前云对象已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/07xyfgesRXCmapYl7nHmbg/zh-cn_image_0000002214704473.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=44FCAE7AA9009F08D3E9021682E3C6E2096A9DB61796B04B8DDCD11642368754)
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/D8ZtIuWfQhyimX6XtmYmmA/zh-cn_image_0000002179498224.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3C18DB3FE155EC992A584E201D6CAB0FE7598ACB75A0F2C7F3F77BB1E1B1734)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud Functions"下的"Go to console"，进入当前项目的云函数服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/SOJeIE-rTke9L6XjSdEyFw/zh-cn_image_0000002214858857.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=467D991190BF764C29B19C107C26DADB0F2717B4493171E0088EC5823DEE03D8)

5. 查看到"my-cloud-object"云对象已成功部署至HarmonyOS 开发者中心，云对象名称与本地工程的云对象目录名相同。 部署成功后，您便可以从端侧调用云对象了，具体请参见[在端侧调用云对象](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokecloudobj)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/lV7t5tqaTOyzGTmvl8-P5A/zh-cn_image_0000002179338540.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=63A37A296E43763D0232986B6716E390F37E5FDFDFA463BAF6C4DF5E3BA7FBE5)

