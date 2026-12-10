# 部署云数据库

完成数据条目创建后，您可以直接部署该数据条目。您也可以等所有对象类型和数据条目开发完成后，再统一批量部署到HarmonyOS 开发者中心。
> 说明
>
> * 部署到HarmonyOS 开发者中心的存储区数量不得超过4个，否则会导致部署失败，提示"clouddb deploy failed. Reason is the number of CloudDBZone exceeds the limit."错误。如HarmonyOS 开发者中心当前已存在4个存储区，请将数据部署到已有的存储区，或者删除已有存储区后再部署新的存储区。**需要注意的是，删除存储区，该存储区内的数据也将一并删除，且不可恢复。**
> * 对象类型中的fieldType等字段信息，部署到HarmonyOS 开发者中心后，请勿在本地再做修改。例如，fieldType设置为String，对象类型部署成功后，又在本地修改fieldType为Integer，再次部署将失败，提示"clouddb deploy failed. Reason is existing fields cannot be modified."错误。如需更改fieldType等字段信息，请先删除云端部署的对象类型。**需要注意的是，删除云端对象类型，对象类型内添加的数据也将一并删除，且不可恢复。**

部署云数据库的操作如下：

1. 右击"clouddb"目录，选择"Deploy Cloud DB"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/H1NRL74UTQ-JzN6uLOY25A/zh-cn_image_0000002179338588.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAD37E8FB16D743EB8B423303DCF7B39689BACE4844874DE63968D36EB991F83)

2. 您可在底部状态栏右侧查看云数据库打包与部署进度。 请您耐心等待，直至出现"Deploy successfully"消息，表示云数据库已成功部署。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/gsP77KlgT4S-YzgeQ85vRQ/zh-cn_image_0000002179338568.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED74E19092ED4D43266834DFD6B3B7504386CA69541613F41ADB5BC7B0EC5BEF)
   > 注意
   >
   > 云数据库部署成功后，DevEco Studio将自动从云侧下载云数据库的schema文件至"AppScope/resources/rawfile/schema.json"路径，该文件是云数据库端侧API必须引入的配置文件。
   >
   > 如果后续又在本地工程修改了对象类型，请重新部署云数据库，DevEco Studio将自动更新schema.json文件；如果后续在HarmonyOS 开发者中心修改了对象类型，您需[手动从HarmonyOS 开发者中心导出schema.json文件](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-clouddb-agcconsole-objecttypes-0000001127675459#section1558018208151)，拷贝至本地工程的"AppScope/resources/rawfile"目录下。否则，可能导致schema.json文件中的对象类型和代码中的对象类型不一致，端侧访问云数据库时提示[1008230002](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-cloudfoundation#section1008230002-云数据库schema配置错误)错误。
3. 在菜单栏选择"Tools > CloudDev"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/SHZzhjMrQG6beZ4E53brKg/zh-cn_image_0000002179338580.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F2EC2BAC69D0B47CA46773A23720C1DBB6F80B75A1BD72535BECC3E806BBBC1)

4. 在打开的CloudDev面板中，点击"Serverless > Cloud DB"下的"Go to console"，进入当前项目的云数据库服务页面。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/0M6qzQ8zQ66IdeOI2qETHg/zh-cn_image_0000002179338576.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A7ADA481F5A82A3DA7B6365E82BA00CDFF4A034B225E740F1B440CFBD21C53B)

5. 分别点击"对象类型"、"存储区"与"数据"页签，可查看到本地开发的云数据库资源均已成功部署至HarmonyOS 开发者中心。 部署成功后，您便可以从端侧访问云数据库了，具体请参见[在端侧访问云数据库](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-invokeclouddatabase)。

   您还可以在HarmonyOS 开发者中心继续编辑以上部署的云数据库资源，具体操作请参考[管理数据库](https://developer.huawei.com/consumer/cn/doc/AppGallery-connect-Guides/agc-clouddb-managingclouddb-0000001080815650)。

   对象类型"Post"与"objecttype1"：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/YBqJX0aoT4isyVY5NILG1Q/zh-cn_image_0000002214704533.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=415D78A3BF1C42DF7674DFA1A1D54B16B4273D0DB1575FE3FE5C3CF64F3DA5FB)

   对象类型"Post"所属存储区"Demo"、"objecttype1"所属存储区"cloudDBZoneName1"：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/mcdLNa-SRJ-CmF859spsow/zh-cn_image_0000002179498272.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=1482F6561B4D49A8010546AF2AAC929972EC82EA7967AA0214D1666E9C06463E)

   "d_Post.json"内的数据条目、"d_objecttype1.json"内的数据条目：
   > 说明
   >
   > 部署对象类型或数据条目JSON文件，实际是部署JSON文件内包含的对象类型或数据条目。因此，您在HarmonyOS 开发者中心查看到的将是一个个对象类型或者一条条数据，而非JSON文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/zREfHMrlQDy33I5_oLaEfA/zh-cn_image_0000002214704537.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=792AF911F17D028156750727E59C3E2101211214811861249B06961371A48A3A)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/vDyaI0OMTNKXtLLVOnaxpQ/zh-cn_image_0000002179338572.png?HW-CC-KV=V1&HW-CC-Date=20261209T070905Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FB988E15A76A183667EDCF9E608DC2C3C263FD7E62E47F85BC47F0F1D6E0845)

