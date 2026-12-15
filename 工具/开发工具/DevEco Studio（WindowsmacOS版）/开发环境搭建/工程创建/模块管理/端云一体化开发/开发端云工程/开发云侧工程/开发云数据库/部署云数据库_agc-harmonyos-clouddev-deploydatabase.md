# 部署云数据库

完成数据条目创建后，您可以直接部署该数据条目。您也可以等所有对象类型和数据条目开发完成后，再统一批量部署到HarmonyOS 开发者中心。
> 说明
>
> * 部署到HarmonyOS 开发者中心的存储区数量不得超过4个，否则会导致部署失败，提示"clouddb deploy failed. Reason is the number of CloudDBZone exceeds the limit."错误。如HarmonyOS 开发者中心当前已存在4个存储区，请将数据部署到已有的存储区，或者删除已有存储区后再部署新的存储区。**需要注意的是，删除存储区，该存储区内的数据也将一并删除，且不可恢复。**
> * 对象类型中的fieldType等字段信息，部署到HarmonyOS 开发者中心后，请勿在本地再做修改。例如，fieldType设置为String，对象类型部署成功后，又在本地修改fieldType为Integer，再次部署将失败，提示"clouddb deploy failed. Reason is existing fields cannot be modified."错误。如需更改fieldType等字段信息，请先删除云端部署的对象类型。**需要注意的是，删除云端对象类型，对象类型内添加的数据也将一并删除，且不可恢复。**

部署云数据库的操作如下：

1. 右击"clouddb"目录，选择"Deploy Cloud DB"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/PIul3jEST26WHrFmFm2hmQ/zh-cn_image_0000002179338588.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3EE5396FCB3D46C1A3CBA10C77A715CD740AF3BFCE9081817F13CFDB2F9A86B)

2. 您可在底部状态栏右侧查看云数据库打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示云数据库已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/JpCJWoDaQimAssHpyENrlw/zh-cn_image_0000002179338568.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA5E618845779FCD34E60EEF559515A5DC5987280661A2240B7430DB6AAF51D7)
   > 注意
   >
   > 云数据库部署成功后，DevEco Studio将自动从云侧下载云数据库的schema文件至"AppScope/resources/rawfile/schema.json"路径，该文件是云数据库端侧API必须引入的配置文件。
   >
   > 如果后续又在本地工程修改了对象类型，请重新部署云数据库，DevEco Studio将自动更新schema.json文件；如果后续在HarmonyOS 开发者中心修改了对象类型，您需[手动从HarmonyOS 开发者中心导出schema.json文件](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-clouddb-agcconsole-objecttypes-0000001127675459#section1558018208151)，拷贝至本地工程的"AppScope/resources/rawfile"目录下。否则，可能导致schema.json文件中的对象类型和代码中的对象类型不一致，端侧访问云数据库时提示[1008230002](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-cloudfoundation#section1008230002-云数据库schema配置错误)错误。
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/iIVI0qIxThuDsXJCBBEaJw/zh-cn_image_0000002179338580.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=E96E35B536F28264BBA823F2C61989242020D5D9C5A0622876D607592D1836DF)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud DB"下的"Go to console"，进入当前项目的云数据库服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/bh5ynalASKC6JOIaRHAUSg/zh-cn_image_0000002179338576.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=14277993266224E6DBAF8EC26EC40E698A780BADBF9F869E155F92F3F494D1F0)

5. 分别点击"对象类型"、"存储区"与"数据"页签，可查看到本地开发的云数据库资源均已成功部署至HarmonyOS 开发者中心。 部署成功后，您便可以从端侧访问云数据库了，具体请参见[在端侧访问云数据库](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokeclouddatabase)。

   您还可以在HarmonyOS 开发者中心继续编辑以上部署的云数据库资源，具体操作请参考[管理数据库](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-clouddb-managingclouddb-0000001080815650)。

   对象类型"Post"与"objecttype1"：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/1sSSOcj_QtuvoKpqYRVcIA/zh-cn_image_0000002214704533.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D95E4A5B60770697BDA7A60D4D4DEEEEA9F3789FBF44C937824281C6EB5887B)

   对象类型"Post"所属存储区"Demo"、"objecttype1"所属存储区"cloudDBZoneName1"：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/gYNQEdaNSbyzxxz4eNGhUA/zh-cn_image_0000002179498272.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C08E46E84000F7A77165388BA8D26D815F6DA1CB953E6503DBA10224F71CC89)

   "d_Post.json"内的数据条目、"d_objecttype1.json"内的数据条目：
   > 说明
   >
   > 部署对象类型或数据条目JSON文件，实际是部署JSON文件内包含的对象类型或数据条目。因此，您在HarmonyOS 开发者中心查看到的将是一个个对象类型或者一条条数据，而非JSON文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/chLEnspRSWO32Q_OE_mr9Q/zh-cn_image_0000002214704537.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7648071149626DE933B8921192FE6F353678C0C5AC49BF67148739F9F95BF2D)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/8md6Dj-4T3OKtFF-7PERuA/zh-cn_image_0000002179338572.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE81CF319341D559AB83AEE81322AB4AFFE0B1CDAB694C32218A913ED6CDCCDE)

