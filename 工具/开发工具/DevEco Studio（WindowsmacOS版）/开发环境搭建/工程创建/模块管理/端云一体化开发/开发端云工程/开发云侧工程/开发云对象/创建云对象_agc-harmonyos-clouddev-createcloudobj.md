# 创建云对象

首先您需要在云侧工程下创建云对象。

1. 右击"cloudfunctions"目录，选择"New > Cloud Function"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/rMwl292GR72OqsBVIrLfpQ/zh-cn_image_0000002383015456.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED47E9D6A7346BA21A97E89ECA125B79BBBDE0DD85FBAE12A24D4F821627828E)

2. 在"Select the Cloud Function Type"栏选择"Cloud Object"，输入云对象名称（如"my-cloud-object"），点击"OK"。 与云函数名一样，云对象名称长度2-63个字符，仅支持小写英文字母、数字、中划线（-），首字符必须为小写字母，结尾不能为中划线（-）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/yZPLrxNxRHuhC3nrEPhw3w/zh-cn_image_0000002179498304.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCA92F6DDD92BA71460461893F8B4C22B754EEBB12EF568576F7493767F9CD43)

   "cloudfunctions"目录下生成新建的云对象目录，目录下主要包含如下文件：
   * 云对象配置文件"function-config.json"：包含handler、触发器等信息。
     * handler: 云对象的入口模块及云对象导出的类，通过"."连接。
     * functionType：表示函数类型，"0"表示云函数，"1"表示云对象。
     * triggers：定义了云对象使用的触发器类型，当前云对象仅支持HTTP触发器。

     > 说明
     >
     > 云对象的配置文件"function-config.json"不建议手动修改，否则将导致云对象部署失败或其它错误。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/o-5pwHuaQK6nTeboYYFs2g/zh-cn_image_0000002214858949.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=F23C50001360AB7DDB9A313219E48FE6B127D8F7A3ADD2C01B7487945C35E6FF)
   * 云对象入口文件"*xxx* .ts"（如"myCloudObject.ts"）：在此文件中编写云对象代码。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/PsIcbFBHQDWnB-7KiMKJug/zh-cn_image_0000002214704565.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8F2D58957444BF09C520E8DA61A27CEA8A29F9CA66A04C138DDEDB0ABC5AD8A)
   * 云对象依赖配置文件"package.json"：在此文件中添加依赖。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/uC133Sw4T5KKmS7OuVpIlw/zh-cn_image_0000002179338620.png?HW-CC-KV=V1&HW-CC-Date=20261215T023602Z&HW-CC-Expire=31536000000&HW-CC-Sign=9BDBA35BBA22D2F58A5E599C57B20B9107F2EA70019EDFDC484B2FE2B13E71CC)

