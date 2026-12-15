# 添加数据条目

创建完对象类型后，您可在对象类型内添加数据条目（DataEntry），并配置数据所在的存储区。

支持手动创建和自动生成数据条目文件。

## 手动创建数据条目文件

1. 右击"clouddb/dataentry"目录，选择"New > Cloud DB Data Entry"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/vt7xW81AR4uRwqEVb0e3Cg/zh-cn_image_0000002416495669.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=14600EB35D893E3E2A85B763D3DF987110671A6D503E81BD21E2E6A23F3101BE)


2. 在"Associated Cloud DB Object Type"栏选择需添加数据条目的对象类型，在"Enter Cloud DB Data Entry Name"栏定义数据条目文件名，完成后点击"OK"。 例如，选择刚刚创建的对象类型"objecttype1"，数据条目文件取默认名"d_objecttype1"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/3664RP8YSmCA2cAaTollkg/zh-cn_image_0000002214858965.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF3D84ED8436AC856363087AF0D757F9EAC07FAC51444FDF4A6B3898F42AF9F3)

   如下图，"clouddb/dataentry"目录下生成并打开新建的数据条目JSON文件"d_objecttype1"，该文件中已为您预置好所属对象类型名称（"objecttype1"）与对象类型的字段名（"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/5W6EvMYoQ3W0B9CpvWNYog/zh-cn_image_0000002214858961.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=E52E8112ECA89C10C68B9867FB429B5706AB44F13ED5944B3C08832576916A21)
3. 配置存储区和字段的值（即数据）。
   * "cloudDBZoneName"：配置存储区名称。上图示例中的"default"表示添加数据条目至default存储区。支持修改，如下图"cloudDBZoneName1"。另外，在使用API访问云数据库编码时需要引用该字段。
   * "objects"：配置当前对象类型中所有字段的值，即写入数据。一个对象（object）即为一条数据，您可以通过新建一个对象（object）来为字段赋新值，也可以修改某个对象（object）下字段的值（主键或加密字段的值不支持修改）。如下图，写入了两条数据。 说明
     > * 如果字段的数据类型为"String"，字段值最大长度为200个字符。
     > * 如果字段的数据类型为"Text"，字段值最大长度为100000000个字符。

     |字段|数据条目1|数据条目2|
     |:----------|:---------------|:----------------------|
     |author|Nancy|Peter|
     |shadowFlag|true|false|
     |bookName|My Favorite Book|Your First English Book|
     |id|10|20|
     |price|10.5|20.5|
     |publishTime|19961007|19961007|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/8Us_dkWjS3ikE4O-LyCLDQ/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E14191183F41B699912EF8B3163EC9A6286A539E11955471F0E6F6FB4105304)

## 自动生成数据条目文件

1. 右击对象类型JSON文件，选择"Generate Data Entry"。 依旧以对象类型"objecttype1"为例，其包含了"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"六个字段。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/VF_cyY7PSOOD-6PyCG5t0A/zh-cn_image_0000002485251140.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDF73A4BDD246810DCE4D1D98EEA6FAD72482A725D0259C9DE1C67987D1F875A)


2. 在弹出的"New Cloud DB Data Entry"框内，为即将生成的数据条目文件定义名称。此处取默认值"d_objecttype1"为例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/a3rk6K7qRpG0jeyCawmVhw/zh-cn_image_0000002179498336.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=26E1E249DE1307E31BDEE914ACEC904DCD0EC59FA017757DCD457CA8B55B4174)

   如下图，"clouddb/dataentry"目录下自动为对象类型"objecttype1"生成数据条目文件"d_objecttype1"，该文件中已为您预置好所属对象类型名称（"objecttype1"）与对象类型的字段名（"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/OcS-68o6Tiy5D7KqZ24oOA/zh-cn_image_0000002179338636.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9ECAB4AC0028B578EB76E01AC78017C63BCA3DFBAC2F4CE95AC3F5D05C49BFC)
3. 配置存储区和字段的值（即数据）。
   * "cloudDBZoneName"：配置存储区名称。上图示例中的"default"表示添加数据条目至default存储区。支持修改，如下图"cloudDBZoneName1"。另外，在使用API访问云数据库编码时需要引用该字段。
   * "objects"：配置当前对象类型中所有字段的值，即写入数据。一个对象（object）即为一条数据，您可以通过新建一个对象（object）来为字段赋新值，也可以修改某个对象（object）下字段的值（主键或加密字段的值不支持修改）。如下图，写入了两条数据。 说明
     > * 如果字段的数据类型为"String"，字段值最大长度为200个字符。
     > * 如果字段的数据类型为"Text"，字段值最大长度为100000000个字符。

     |字段|数据条目1|数据条目2|
     |:----------|:---------------|:----------------------|
     |author|Nancy|Peter|
     |shadowFlag|true|false|
     |bookName|My Favorite Book|Your First English Book|
     |id|10|20|
     |price|10.5|20.5|
     |publishTime|19961007|19961007|

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/d6s1caTxTpyoOAkbp9vC5w/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA80A53EEADBB21918B877086A02F1CDBD3897B04C00C6F9567E52C3C19790CE)

