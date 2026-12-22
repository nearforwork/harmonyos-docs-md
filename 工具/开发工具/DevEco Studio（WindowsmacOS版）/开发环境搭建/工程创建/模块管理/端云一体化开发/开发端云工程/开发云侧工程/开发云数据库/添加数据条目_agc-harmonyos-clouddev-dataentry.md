# 添加数据条目

创建完对象类型后，您可在对象类型内添加数据条目（DataEntry），并配置数据所在的存储区。

支持手动创建和自动生成数据条目文件。

## 手动创建数据条目文件

1. 右击"clouddb/dataentry"目录，选择"New > Cloud DB Data Entry"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/59XlYwKPQK-a0t-0Pw4H1Q/zh-cn_image_0000002416495669.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=428C43BD1D18E8D8CF7498AAF451A837C115977C5B83A5A2A0FD0AEB1DAFDD96)


2. 在"Associated Cloud DB Object Type"栏选择需添加数据条目的对象类型，在"Enter Cloud DB Data Entry Name"栏定义数据条目文件名，完成后点击"OK"。 例如，选择刚刚创建的对象类型"objecttype1"，数据条目文件取默认名"d_objecttype1"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/lL8LEIQeSySGMx445xMoaA/zh-cn_image_0000002214858965.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4F946AEB61486F8569E7709B8E4001219BCEAD35CF68CB1EBBC338A987A20E9)

   如下图，"clouddb/dataentry"目录下生成并打开新建的数据条目JSON文件"d_objecttype1"，该文件中已为您预置好所属对象类型名称（"objecttype1"）与对象类型的字段名（"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/07dIJ4VQTienadaTZWmYxg/zh-cn_image_0000002214858961.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=427C2E0153A78FC33943F98432D6DDFA61FD9ECAD110B3DCBFA069AF0BDCF593)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/7WOAmU1xQEihrLhX2ibbgg/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FAB8DC06510262942B09BB30ED953D7551B785E3E84F778ABA9AFD60814B2F9)

## 自动生成数据条目文件

1. 右击对象类型JSON文件，选择"Generate Data Entry"。 依旧以对象类型"objecttype1"为例，其包含了"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"六个字段。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/VUojX4HvS5i6YF_8dVTenQ/zh-cn_image_0000002485251140.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=56CB0AAF4A653663130E8FF85C81F4D0FD32B9F97ADC1BE9CFB5D1060D226D12)


2. 在弹出的"New Cloud DB Data Entry"框内，为即将生成的数据条目文件定义名称。此处取默认值"d_objecttype1"为例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/22HiMkcsSruAq1CcQYhTzg/zh-cn_image_0000002179498336.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5FBCCB48DF038FC9908113846DD51DD93720237F7316903E8DFCE2C452EFD930)

   如下图，"clouddb/dataentry"目录下自动为对象类型"objecttype1"生成数据条目文件"d_objecttype1"，该文件中已为您预置好所属对象类型名称（"objecttype1"）与对象类型的字段名（"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/mrxXUMZlQqKrutTrt1sxaw/zh-cn_image_0000002179338636.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=1328A2D9FE2EAB7129C419DE94F43F5974BECC7C6819D0C4A579C33CBA44D445)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/wstfZyhJQSKo8HNMLcV3xA/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5154055D7C55057E5FD5DE363BD45FB635C14E68C1F66F8AE64B98D69E1142AA)

