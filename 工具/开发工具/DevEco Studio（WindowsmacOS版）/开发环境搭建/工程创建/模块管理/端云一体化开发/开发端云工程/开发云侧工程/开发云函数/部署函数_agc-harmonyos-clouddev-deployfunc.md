# 部署函数

完成函数代码开发后，您可将函数部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的函数，批量部署则会将整个"cloudfunctions"目录下的所有函数同时部署到HarmonyOS 开发者中心。

下文以部署单个函数"my-cloud-function"为例，介绍如何部署函数。

1. 右击"my-cloud-function"函数目录，选择"Deploy 'my-cloud-function'"。 说明
   >
   > 如需批量部署多个函数，右击"cloudfunctions"目录，选择"Deploy Cloud Functions"即可部署该目录下所有函数。如"cloudfunctions"目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/SnBWFRfPTAa0NxYFeoa75g/zh-cn_image_0000002179498368.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=A02FA3A35B52B325D9ADB12F3293A1963621D66C50EEF056ADF5BF5341E397C3)
2. 您可在底部状态栏右侧查看函数打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示当前函数已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/kvxuO_5bTpKYOQnuSqzCug/zh-cn_image_0000002179498360.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=E74B19797E4452959660626658B5CDACE2AE9D2DF95BCF2EB5FCA676C2F481C3)
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/s7HfuZ-aRpSZIeLprA4LTg/zh-cn_image_0000002214858997.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=6182FC33B121205AD7C00E6273F29455F5C404B1B895AD21CFC27BD15DD504F5)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud Functions"下的"Go to console"，进入当前项目的云函数服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/mpPu6SkVSdq2LZETRlX7lg/zh-cn_image_0000002214704617.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=54BFE6B17694B6EFB21ED9E6969DEA8A84C8486C57AB58411A669E0A112861E9)

5. 查看到"my-cloud-function"函数已成功部署至HarmonyOS 开发者中心，函数名称与本地工程的函数目录名相同。 部署成功后，您便可以从端侧调用云函数了，具体请参见[在端侧调用云函数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokecloudfunc)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/PUyB4ukERXqdVUnDjmxw0A/zh-cn_image_0000002179338680.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D47527AC7A77307E3AFF87450E64C47A988D7E5E019F03A6FB7CAE8BBF32E48)

