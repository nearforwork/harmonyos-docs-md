# 创建云对象

首先您需要在云侧工程下创建云对象。

1. 右击"cloudfunctions"目录，选择"New > Cloud Function"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/dCPE5OFcRfeQ3JXYG72liA/zh-cn_image_0000002383015456.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=7CE33A69CD4A1F5DEE970D25E0690FEF22325608B8008D28BFCA60DC1DC009A9)

2. 在"Select the Cloud Function Type"栏选择"Cloud Object"，输入云对象名称（如"my-cloud-object"），点击"OK"。 与云函数名一样，云对象名称长度2-63个字符，仅支持小写英文字母、数字、中划线（-），首字符必须为小写字母，结尾不能为中划线（-）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/M_iK66DBSa2LIG7qB4ZaNg/zh-cn_image_0000002179498304.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0AFC89ED1E772DB9CECBB535D98E0E4A5079C9F48607CD6170734F1DB10317B)

   "cloudfunctions"目录下生成新建的云对象目录，目录下主要包含如下文件：
   * 云对象配置文件"function-config.json"：包含handler、触发器等信息。
     * handler: 云对象的入口模块及云对象导出的类，通过"."连接。
     * functionType：表示函数类型，"0"表示云函数，"1"表示云对象。
     * triggers：定义了云对象使用的触发器类型，当前云对象仅支持HTTP触发器。

     > 说明
     >
     > 云对象的配置文件"function-config.json"不建议手动修改，否则将导致云对象部署失败或其它错误。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/QmHH6PavSVG-DUapW4H-wA/zh-cn_image_0000002214858949.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=19E75F12EF229D70E3D4FCD172F8707E98F385EF403D2203D6E12304D28DF712)
   * 云对象入口文件"*xxx* .ts"（如"myCloudObject.ts"）：在此文件中编写云对象代码。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/QKw5J9_PTWGigqGOeIFSTw/zh-cn_image_0000002214704565.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=6285760BF6619534DEB165CC872D7B5DC7B3F340CF5A933DC239FA239EB0C3A8)
   * 云对象依赖配置文件"package.json"：在此文件中添加依赖。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/7nZktBnMTlC09JQCpQYNOg/zh-cn_image_0000002179338620.png?HW-CC-KV=V1&HW-CC-Date=20261219T031105Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E5AD6850E031DEAFBE10F23C2A8A3452EE08D69CC30D4CBBC1C2403EAE2C307)

