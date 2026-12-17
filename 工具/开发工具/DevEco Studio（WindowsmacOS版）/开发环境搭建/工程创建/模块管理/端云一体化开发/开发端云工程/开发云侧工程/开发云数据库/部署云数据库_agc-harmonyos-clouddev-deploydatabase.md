# 部署云数据库

完成数据条目创建后，您可以直接部署该数据条目。您也可以等所有对象类型和数据条目开发完成后，再统一批量部署到HarmonyOS 开发者中心。
> 说明
>
> * 部署到HarmonyOS 开发者中心的存储区数量不得超过4个，否则会导致部署失败，提示"clouddb deploy failed. Reason is the number of CloudDBZone exceeds the limit."错误。如HarmonyOS 开发者中心当前已存在4个存储区，请将数据部署到已有的存储区，或者删除已有存储区后再部署新的存储区。**需要注意的是，删除存储区，该存储区内的数据也将一并删除，且不可恢复。**
> * 对象类型中的fieldType等字段信息，部署到HarmonyOS 开发者中心后，请勿在本地再做修改。例如，fieldType设置为String，对象类型部署成功后，又在本地修改fieldType为Integer，再次部署将失败，提示"clouddb deploy failed. Reason is existing fields cannot be modified."错误。如需更改fieldType等字段信息，请先删除云端部署的对象类型。**需要注意的是，删除云端对象类型，对象类型内添加的数据也将一并删除，且不可恢复。**

部署云数据库的操作如下：

1. 右击"clouddb"目录，选择"Deploy Cloud DB"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/YKw6xUa6RgmS-z1S0eXiYQ/zh-cn_image_0000002179338588.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B2EE80AE9BD90B0C1F5FD43BA9170F6BA97DB8B65F0621331F8C484E88E8A5A)

2. 您可在底部状态栏右侧查看云数据库打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示云数据库已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/VV5kMQYaQOW94pPhVtbB8w/zh-cn_image_0000002179338568.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4D71E9B595B814BE6FDA404442430880EDD2CAEE60E5BB19982B4FB888F03EC)
   > 注意
   >
   > 云数据库部署成功后，DevEco Studio将自动从云侧下载云数据库的schema文件至"AppScope/resources/rawfile/schema.json"路径，该文件是云数据库端侧API必须引入的配置文件。
   >
   > 如果后续又在本地工程修改了对象类型，请重新部署云数据库，DevEco Studio将自动更新schema.json文件；如果后续在HarmonyOS 开发者中心修改了对象类型，您需[手动从HarmonyOS 开发者中心导出schema.json文件](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-clouddb-agcconsole-objecttypes-0000001127675459#section1558018208151)，拷贝至本地工程的"AppScope/resources/rawfile"目录下。否则，可能导致schema.json文件中的对象类型和代码中的对象类型不一致，端侧访问云数据库时提示[1008230002](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-cloudfoundation#section1008230002-云数据库schema配置错误)错误。
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/A7zIFynCS9a-DimQz_wdEg/zh-cn_image_0000002179338580.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=E23EB373FD8D9CB569D82214CA21E7F2E38BC5E0A886320E98EC2858519575DD)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud DB"下的"Go to console"，进入当前项目的云数据库服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/U_G0PHxWSMyn-U20Rf3xvw/zh-cn_image_0000002179338576.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=4252AA3F2DDC0CA80754045990B03CC5C31D4BF32CA8D8A873C5D1603892D3F9)

5. 分别点击"对象类型"、"存储区"与"数据"页签，可查看到本地开发的云数据库资源均已成功部署至HarmonyOS 开发者中心。 部署成功后，您便可以从端侧访问云数据库了，具体请参见[在端侧访问云数据库](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokeclouddatabase)。

   您还可以在HarmonyOS 开发者中心继续编辑以上部署的云数据库资源，具体操作请参考[管理数据库](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-clouddb-managingclouddb-0000001080815650)。

   对象类型"Post"与"objecttype1"：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/9EpDebKSQ3OvChl0VJldhg/zh-cn_image_0000002214704533.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBEBB1F096D9A2E6009A9CC8A9E2C6912A2F598C380CF92C352F17C64A6AA25D)

   对象类型"Post"所属存储区"Demo"、"objecttype1"所属存储区"cloudDBZoneName1"：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/8lke6rIlQta21z2e1B3FNQ/zh-cn_image_0000002179498272.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A1B657C7F8206A3B24AD414FDA45C9C4A618B77C396533B2C2192C710845373)

   "d_Post.json"内的数据条目、"d_objecttype1.json"内的数据条目：
   > 说明
   >
   > 部署对象类型或数据条目JSON文件，实际是部署JSON文件内包含的对象类型或数据条目。因此，您在HarmonyOS 开发者中心查看到的将是一个个对象类型或者一条条数据，而非JSON文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/WbPbTEmySiq0GewTKvTw4g/zh-cn_image_0000002214704537.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=F892724AF07957DD2F28D110C9C2BF5A8E882FABECCC52ED68E4807F5DB6A353)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/m6fZwFE9TWyWqpeUIGlRWA/zh-cn_image_0000002179338572.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=C55FB77104BD0468088B799618C235B344B9B7D4792608DDE79A5EFC7529AD41)

