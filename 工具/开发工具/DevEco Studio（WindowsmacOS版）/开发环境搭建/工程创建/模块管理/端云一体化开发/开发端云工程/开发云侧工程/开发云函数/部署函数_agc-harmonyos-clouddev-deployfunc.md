# 部署函数

完成函数代码开发后，您可将函数部署到HarmonyOS 开发者中心，支持单个部署和批量部署。

单个部署仅部署选中的函数，批量部署则会将整个"cloudfunctions"目录下的所有函数同时部署到HarmonyOS 开发者中心。

下文以部署单个函数"my-cloud-function"为例，介绍如何部署函数。

1. 右击"my-cloud-function"函数目录，选择"Deploy 'my-cloud-function'"。 说明
   >
   > 如需批量部署多个函数，右击"cloudfunctions"目录，选择"Deploy Cloud Functions"即可部署该目录下所有函数。如"cloudfunctions"目录下同时存在云函数和云对象，云函数和云对象将会被一起部署到HarmonyOS 开发者中心。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/U6TjNYTPTfe13ESJQ7SP4A/zh-cn_image_0000002179498368.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=9483C7A902F6E29944D06590714B4CE78654907C59C2218EDE5B749C812EA771)
2. 您可在底部状态栏右侧查看函数打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示当前函数已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/TcNxlWDATpqoBx54sJ_yZA/zh-cn_image_0000002179498360.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=408DAB643EDC1D1CCC604AEB5DBB0B9CE998551D782CE5D770BA221D9F2AE2FB)
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/gOyv4pL3TvSJXGUQotgwLw/zh-cn_image_0000002214858997.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=D60A8B4408AB9F9536A852ACC41861BBE8DA717534BDC25AE8D646A0A9DF119A)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud Functions"下的"Go to console"，进入当前项目的云函数服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/-EgS5w7XTcCS4Cpk1K7y4g/zh-cn_image_0000002214704617.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCF766F938DCDA9773A0EA6DFBBB340250417603A709C594D529907FB0AB040F)

5. 查看到"my-cloud-function"函数已成功部署至HarmonyOS 开发者中心，函数名称与本地工程的函数目录名相同。 部署成功后，您便可以从端侧调用云函数了，具体请参见[在端侧调用云函数](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokecloudfunc)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/2yvscLQaRd2TKk7ZLq1TVQ/zh-cn_image_0000002179338680.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=73BBA9AC9A41C73CDFFF92DAD7C13104E09D7B34BB969AE81B0CB03C54FE9300)

