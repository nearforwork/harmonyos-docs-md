# 添加数据条目

创建完对象类型后，您可在对象类型内添加数据条目（DataEntry），并配置数据所在的存储区。

支持手动创建和自动生成数据条目文件。

## 手动创建数据条目文件

1. 右击"clouddb/dataentry"目录，选择"New > Cloud DB Data Entry"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/3CkVHtFkT4WFh4Vu7E-daQ/zh-cn_image_0000002416495669.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9B5C870AF3E8E937CA7ABE7E7DFC2F20299C382699144E8845F7061839B27DA)


2. 在"Associated Cloud DB Object Type"栏选择需添加数据条目的对象类型，在"Enter Cloud DB Data Entry Name"栏定义数据条目文件名，完成后点击"OK"。 例如，选择刚刚创建的对象类型"objecttype1"，数据条目文件取默认名"d_objecttype1"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/MODRWE4uTfSYq4WjQS-8gQ/zh-cn_image_0000002214858965.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A9DAD1C979020BECE58F434C8DCE88B8D4B087ACC224E4D6948B1C46474ADAA)

   如下图，"clouddb/dataentry"目录下生成并打开新建的数据条目JSON文件"d_objecttype1"，该文件中已为您预置好所属对象类型名称（"objecttype1"）与对象类型的字段名（"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/ijMrL4QwSf-l-_skg0vFDw/zh-cn_image_0000002214858961.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=580A8ED1DC480D22B37BCD3DC5594378FB69A919A560E6AD81BFCDA146A4981A)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/HphLKG7YRWiHNriuegGYsQ/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0F9F707E2E1CC317181BE0B5A223C5EEAFA738C59C24A3C3D73FE23BC9DBD02)

## 自动生成数据条目文件

1. 右击对象类型JSON文件，选择"Generate Data Entry"。 依旧以对象类型"objecttype1"为例，其包含了"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"六个字段。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/LSXAe0fvQKSkQTtVY7nrdw/zh-cn_image_0000002485251140.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=468D2531A67DF6FF18E518944B9A0A77E0056F78A2534CF5EFDC4B5AAF000375)


2. 在弹出的"New Cloud DB Data Entry"框内，为即将生成的数据条目文件定义名称。此处取默认值"d_objecttype1"为例。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/1K-yGst0SwCa5PCWJ0woUw/zh-cn_image_0000002179498336.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EE6E814ED18DEA457B0C11C9D9B42633B9EC58EC1ACD213B3FEF3E074BEE649)

   如下图，"clouddb/dataentry"目录下自动为对象类型"objecttype1"生成数据条目文件"d_objecttype1"，该文件中已为您预置好所属对象类型名称（"objecttype1"）与对象类型的字段名（"id"、"bookName"、"author"、"price"、"publishTime"、"shadowFlag"）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/3S3_0qK4RAmH-2-xrqfj0Q/zh-cn_image_0000002179338636.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=B086B28D3455F4248C1756298B525F6AD04F8C613AC34301FDF38534DC2A030E)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/GBRD_QUzRg6I64d6GMkRTQ/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=846E4738829CD102E3DD658022862C2702968739DFD3F14FFD55B4AA26B9064E)

