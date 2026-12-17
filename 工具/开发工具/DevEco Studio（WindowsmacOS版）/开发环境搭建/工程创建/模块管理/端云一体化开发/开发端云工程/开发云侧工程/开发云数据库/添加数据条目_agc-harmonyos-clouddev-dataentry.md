# 添加数据条目

创建完对象类型后，您可在对象类型内添加数据条目（DataEntry），并配置数据所在的存储区。

支持手动创建和自动生成数据条目文件。

## 手动创建数据条目文件

1. 右击"clouddb/dataentry"目录，选择"New > Cloud DB Data Entry"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/F3gZ7fN9S-mY9VlTF6r4uw/zh-cn_image_0000002416495669.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=90DCBEFE4CB051548581E5C6F9963C02B144CBB935F82C1F86D3A5918FC11B30)


2. 在"Associated Cloud DB Object Type"栏选择需添加数据条目的对象类型，在"Enter Cloud DB Data Entry Name"栏定义数据条目文件名，完成后点击"OK"。 例如，选择刚刚创建的对象类型"objecttype1"，数据条目文件取默认名"d_objecttype1"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/jc7lzymUS6OMT65rUwmdVw/zh-cn_image_0000002214858965.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=0956E0FB8B0DABE3BE0F19E95A83AC4354D14E9FCE5105527AD1DA1B8DE35F38)

   如下图，"clouddb/dataentry"目录下生成并打开新建的数据条目JSON文件"d_objecttype1"，该文件中已为您预置好所属对象类型名称（"objecttype1"）与对象类型的字段名（"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/jcYNkXUpRPu1YyuLAHjKEw/zh-cn_image_0000002214858961.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F11BAB0DFC39027EFE0C3986A20C4C6BBC59D2E9BA56310A30DCEFC188E2BF0)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/OtEltOvMTTKJv3E8RvibjQ/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF7C9F8FB9F3BF5A381F9DF146B29FDEC958A5DD47E0B6A6D317CE5DF8C9FAA1)

## 自动生成数据条目文件

1. 右击对象类型JSON文件，选择"Generate Data Entry"。 依旧以对象类型"objecttype1"为例，其包含了"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"六个字段。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/7X_rgl2bQz6PhhCbHXmsUg/zh-cn_image_0000002485251140.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FC56D0CD8DFBD56190AF0E4908C7892DCF60F68DABC7D3C9C173D9C6F406695)


2. 在弹出的"New Cloud DB Data Entry"框内，为即将生成的数据条目文件定义名称。此处取默认值"d_objecttype1"为例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/7VfoYCxYTdimO3wfUFt29w/zh-cn_image_0000002179498336.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=26D3558EE6A8F91553A1FE5F743E1378DFD4D21A200A3F411D8355CE8D60E8E8)

   如下图，"clouddb/dataentry"目录下自动为对象类型"objecttype1"生成数据条目文件"d_objecttype1"，该文件中已为您预置好所属对象类型名称（"objecttype1"）与对象类型的字段名（"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/AEZMO768Qe6V7SnZ2ifJSA/zh-cn_image_0000002179338636.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5090B9AD63DD4222A7B58024916FEC20F0049F41376CB324A6CEA1CCE71A0DF)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/zfqSzNMjScap7q9Rg49ZeA/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=09BDAF0DD6D5B96926B3773BB68F566DBB2284EB2D8B3D007B6058302EAD8D88)

