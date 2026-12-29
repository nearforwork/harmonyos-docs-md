# 部署云数据库

完成数据条目创建后，您可以直接部署该数据条目。您也可以等所有对象类型和数据条目开发完成后，再统一批量部署到HarmonyOS 开发者中心。
> 说明
>
> * 部署到HarmonyOS 开发者中心的存储区数量不得超过4个，否则会导致部署失败，提示"clouddb deploy failed. Reason is the number of CloudDBZone exceeds the limit."错误。如HarmonyOS 开发者中心当前已存在4个存储区，请将数据部署到已有的存储区，或者删除已有存储区后再部署新的存储区。**需要注意的是，删除存储区，该存储区内的数据也将一并删除，且不可恢复。**
> * 对象类型中的fieldType等字段信息，部署到HarmonyOS 开发者中心后，请勿在本地再做修改。例如，fieldType设置为String，对象类型部署成功后，又在本地修改fieldType为Integer，再次部署将失败，提示"clouddb deploy failed. Reason is existing fields cannot be modified."错误。如需更改fieldType等字段信息，请先删除云端部署的对象类型。**需要注意的是，删除云端对象类型，对象类型内添加的数据也将一并删除，且不可恢复。**

部署云数据库的操作如下：

1. 右击"clouddb"目录，选择"Deploy Cloud DB"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/izYEl9uITMaDOYI8bISwTA/zh-cn_image_0000002179338588.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=78004E328C3363F24C7B3211F222C8F865ED15FD37D5880FF551892E24A558DF)

2. 您可在底部状态栏右侧查看云数据库打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示云数据库已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/yTYLQERHRaS8m_4Tpjrueg/zh-cn_image_0000002179338568.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=B13C4BDFF07C5A01731BD1DC065AA7825D6DA5EAB89B29085A5B278948DCEA71)
   > 注意
   >
   > 云数据库部署成功后，DevEco Studio将自动从云侧下载云数据库的schema文件至"AppScope/resources/rawfile/schema.json"路径，该文件是云数据库端侧API必须引入的配置文件。
   >
   > 如果后续又在本地工程修改了对象类型，请重新部署云数据库，DevEco Studio将自动更新schema.json文件；如果后续在HarmonyOS 开发者中心修改了对象类型，您需[手动从HarmonyOS 开发者中心导出schema.json文件](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-clouddb-agcconsole-objecttypes-0000001127675459#section1558018208151)，拷贝至本地工程的"AppScope/resources/rawfile"目录下。否则，可能导致schema.json文件中的对象类型和代码中的对象类型不一致，端侧访问云数据库时提示[1008230002](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-cloudfoundation#section1008230002-云数据库schema配置错误)错误。
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/7wHKBHGhRB-CZVyhnuOQCQ/zh-cn_image_0000002179338580.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CFEE543985F0F0AC22CEE85B5976B9CFA97552EEC42160285FE8DB877947E67)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud DB"下的"Go to console"，进入当前项目的云数据库服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/9uG8yEqUS0Kel2gIgJAqMw/zh-cn_image_0000002179338576.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6EC97A5B38E15887008B9E785F670FF5311B1231BDD8EE46949A72D93EBADFC)

5. 分别点击"对象类型"、"存储区"与"数据"页签，可查看到本地开发的云数据库资源均已成功部署至HarmonyOS 开发者中心。 部署成功后，您便可以从端侧访问云数据库了，具体请参见[在端侧访问云数据库](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokeclouddatabase)。

   您还可以在HarmonyOS 开发者中心继续编辑以上部署的云数据库资源，具体操作请参考[管理数据库](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-clouddb-managingclouddb-0000001080815650)。

   对象类型"Post"与"objecttype1"：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/3LOX4YDhTGWvgx8rJe8HhA/zh-cn_image_0000002214704533.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDAC7B1F5EFED470EBD955A26D1BC7091688259E574C0CAF34F28EC6A4484B29)

   对象类型"Post"所属存储区"Demo"、"objecttype1"所属存储区"cloudDBZoneName1"：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/VNb9-lnsRPqp0ta1sJXKkw/zh-cn_image_0000002179498272.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE8F1F6850AFC8E9EA90C63D81F25B754199CD0463AC01F538E763AC6A28C8FE)

   "d_Post.json"内的数据条目、"d_objecttype1.json"内的数据条目：
   > 说明
   >
   > 部署对象类型或数据条目JSON文件，实际是部署JSON文件内包含的对象类型或数据条目。因此，您在HarmonyOS 开发者中心查看到的将是一个个对象类型或者一条条数据，而非JSON文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/8M33fw_WTMSzkPVFvLcsIQ/zh-cn_image_0000002214704537.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2B49912877DDF417234F6F4E880C0A67319B4F19A4BD75159D219D94B5AD745)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/yAi3QW1WQ725ZYgXz8EEtA/zh-cn_image_0000002179338572.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9B01B2D08D817EF9E1CB032DF32152687491ADFCA962798FC85FF26A489D251)

