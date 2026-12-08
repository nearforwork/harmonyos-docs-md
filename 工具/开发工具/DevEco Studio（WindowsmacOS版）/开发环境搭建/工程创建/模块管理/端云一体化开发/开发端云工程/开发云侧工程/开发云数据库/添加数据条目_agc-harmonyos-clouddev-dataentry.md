# 添加数据条目

创建完对象类型后，您可在对象类型内添加数据条目（DataEntry），并配置数据所在的存储区。

支持手动创建和自动生成数据条目文件。

## 手动创建数据条目文件

1. 右击"clouddb/dataentry"目录，选择"New > Cloud DB Data Entry"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/4VvZX1HvQgSjGXerLRgYaw/zh-cn_image_0000002416495669.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8A14C8B49BDA1E16696C7DA37F42718ECE65C1289AF35B2218D5C7866C985BF)


2. 在"Associated Cloud DB Object Type"栏选择需添加数据条目的对象类型，在"Enter Cloud DB Data Entry Name"栏定义数据条目文件名，完成后点击"OK"。 例如，选择刚刚创建的对象类型"objecttype1"，数据条目文件取默认名"d_objecttype1"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/nNfeq8z8SdSSh20-6PQzlg/zh-cn_image_0000002214858965.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED1050FB22B3F1192C5E76C77EBAFC062F4C0DFB672B8E08CC284228F7F8A780)

   如下图，"clouddb/dataentry"目录下生成并打开新建的数据条目JSON文件"d_objecttype1"，该文件中已为您预置好所属对象类型名称（"objecttype1"）与对象类型的字段名（"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/3Xej6JVXQAiLkUbMeAFV3Q/zh-cn_image_0000002214858961.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F2BC00FFEFF7DD78381AD39E9F4F3018E422F10A74048653F4DB21439A204CF)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/OIwSj-rPTES18SQIEG6fww/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=7821B338E8600599D5BEBB09D79A3703A63916C7CB3EE51CC81001FFABB25BDD)

## 自动生成数据条目文件

1. 右击对象类型JSON文件，选择"Generate Data Entry"。 依旧以对象类型"objecttype1"为例，其包含了"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"六个字段。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/UrhFm25aSe6QBWZNEybtIA/zh-cn_image_0000002485251140.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1709FD2B4D5FA2C25BD57C36FA03877BA03D59F1CDE94CAD29C539622690DD0)


2. 在弹出的"New Cloud DB Data Entry"框内，为即将生成的数据条目文件定义名称。此处取默认值"d_objecttype1"为例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/xHuoGRvdSYa6xMRGArKL5A/zh-cn_image_0000002179498336.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4807D4918F459C1891931AB3E5B9D7D9B44D6EA04D1847AFD1BCD2F3C5075DF)

   如下图，"clouddb/dataentry"目录下自动为对象类型"objecttype1"生成数据条目文件"d_objecttype1"，该文件中已为您预置好所属对象类型名称（"objecttype1"）与对象类型的字段名（"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/1qgnQuuMQQ-ttzlNMZ96zg/zh-cn_image_0000002179338636.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=A94E5918C651FEA709EB6CA59D02E63FA88F4B6A662F7CA20DE08158DA6DB707)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/Em4iY8WlRbKhRWjn7WjzLw/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261208T063340Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA1B28DD2A6179E420CAF596F92D490591B32A4478AA841CD35AE1FA53A8854B)

