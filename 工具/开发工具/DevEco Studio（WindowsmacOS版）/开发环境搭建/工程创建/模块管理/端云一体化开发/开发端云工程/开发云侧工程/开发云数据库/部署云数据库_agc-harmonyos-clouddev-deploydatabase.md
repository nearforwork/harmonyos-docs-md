# 部署云数据库

完成数据条目创建后，您可以直接部署该数据条目。您也可以等所有对象类型和数据条目开发完成后，再统一批量部署到HarmonyOS 开发者中心。
> 说明
>
> * 部署到HarmonyOS 开发者中心的存储区数量不得超过4个，否则会导致部署失败，提示"clouddb deploy failed. Reason is the number of CloudDBZone exceeds the limit."错误。如HarmonyOS 开发者中心当前已存在4个存储区，请将数据部署到已有的存储区，或者删除已有存储区后再部署新的存储区。**需要注意的是，删除存储区，该存储区内的数据也将一并删除，且不可恢复。**
> * 对象类型中的fieldType等字段信息，部署到HarmonyOS 开发者中心后，请勿在本地再做修改。例如，fieldType设置为String，对象类型部署成功后，又在本地修改fieldType为Integer，再次部署将失败，提示"clouddb deploy failed. Reason is existing fields cannot be modified."错误。如需更改fieldType等字段信息，请先删除云端部署的对象类型。**需要注意的是，删除云端对象类型，对象类型内添加的数据也将一并删除，且不可恢复。**

部署云数据库的操作如下：

1. 右击"clouddb"目录，选择"Deploy Cloud DB"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/D8JTNSJ0S2WFG5aDbXAkzQ/zh-cn_image_0000002179338588.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=0AED49C312E63E1D0F26F707B2FFECD925129D90BC0D5FB90F616557A79AB93E)

2. 您可在底部状态栏右侧查看云数据库打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示云数据库已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/LaVj78ZZQg-E6SG_W-vlmg/zh-cn_image_0000002179338568.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF0AB9AF07546B86F908A5D8A2FD5449C7ED5A8434BB64771317FC67BE48FC1B)
   > 注意
   >
   > 云数据库部署成功后，DevEco Studio将自动从云侧下载云数据库的schema文件至"AppScope/resources/rawfile/schema.json"路径，该文件是云数据库端侧API必须引入的配置文件。
   >
   > 如果后续又在本地工程修改了对象类型，请重新部署云数据库，DevEco Studio将自动更新schema.json文件；如果后续在HarmonyOS 开发者中心修改了对象类型，您需[手动从HarmonyOS 开发者中心导出schema.json文件](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-clouddb-agcconsole-objecttypes-0000001127675459#section1558018208151)，拷贝至本地工程的"AppScope/resources/rawfile"目录下。否则，可能导致schema.json文件中的对象类型和代码中的对象类型不一致，端侧访问云数据库时提示[1008230002](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-cloudfoundation#section1008230002-云数据库schema配置错误)错误。
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/hShQA_h5Sx61H9FT-ko9Bg/zh-cn_image_0000002179338580.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=E408ACF54A6EAF38D08AEFBE44497C0DE6F72723C4023136F2F27011C6D9C4BB)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud DB"下的"Go to console"，进入当前项目的云数据库服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/IKSE2wFXQji7_n0e_ZMzPA/zh-cn_image_0000002179338576.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=82BC6BD709117F2D53C2CBDE07B7AF0B21913C536C94D9ACD1F49E8E63B0F7C2)

5. 分别点击"对象类型"、"存储区"与"数据"页签，可查看到本地开发的云数据库资源均已成功部署至HarmonyOS 开发者中心。 部署成功后，您便可以从端侧访问云数据库了，具体请参见[在端侧访问云数据库](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokeclouddatabase)。

   您还可以在HarmonyOS 开发者中心继续编辑以上部署的云数据库资源，具体操作请参考[管理数据库](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-clouddb-managingclouddb-0000001080815650)。

   对象类型"Post"与"objecttype1"：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/DzviZyTtQlGQKxB-7hOpzw/zh-cn_image_0000002214704533.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=D98E66AE9D774AD0F74741B724803A96870217A668B7E74BD4120C7111D7C73A)

   对象类型"Post"所属存储区"Demo"、"objecttype1"所属存储区"cloudDBZoneName1"：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/cR7GID57TTGkl3YusKkaeQ/zh-cn_image_0000002179498272.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8F4AE1517400EBD7D6229909073EA38F8DFC529D311BAEFA0B40BC279037913)

   "d_Post.json"内的数据条目、"d_objecttype1.json"内的数据条目：
   > 说明
   >
   > 部署对象类型或数据条目JSON文件，实际是部署JSON文件内包含的对象类型或数据条目。因此，您在HarmonyOS 开发者中心查看到的将是一个个对象类型或者一条条数据，而非JSON文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/HlvF3Yf3TN2ZcbjDQJpcKA/zh-cn_image_0000002214704537.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=30B0952B47151564730471BE6F23BADF152239BB9B4BEF19405509580F5F9669)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/umfYrojqTue071Fl8P-WkA/zh-cn_image_0000002179338572.png?HW-CC-KV=V1&HW-CC-Date=20261128T013710Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD1C626D2E38F724B69E03D8F494FC3393E093685C58E6A2E7E3D01AEFE01F73)

