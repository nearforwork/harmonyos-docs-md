# 创建云对象

首先您需要在云侧工程下创建云对象。

1. 右击"cloudfunctions"目录，选择"New > Cloud Function"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/NGWXB-RQT-WsZLfvKIJI5w/zh-cn_image_0000002383015456.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A827ABA3C1021712EA8BC3E774771038B1342F924EA4D92CC44175822F6ACD40)

2. 在"Select the Cloud Function Type"栏选择"Cloud Object"，输入云对象名称（如"my-cloud-object"），点击"OK"。 与云函数名一样，云对象名称长度2-63个字符，仅支持小写英文字母、数字、中划线（-），首字符必须为小写字母，结尾不能为中划线（-）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/eZpFDfDSRN-IgtrsZNbdzA/zh-cn_image_0000002179498304.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=85A08C9ED5F5C3155370632FCB70E6B324FA3DCD0D62CD1C02B7279D73CCFC42)

   "cloudfunctions"目录下生成新建的云对象目录，目录下主要包含如下文件：
   * 云对象配置文件"function-config.json"：包含handler、触发器等信息。
     * handler: 云对象的入口模块及云对象导出的类，通过"."连接。
     * functionType：表示函数类型，"0"表示云函数，"1"表示云对象。
     * triggers：定义了云对象使用的触发器类型，当前云对象仅支持HTTP触发器。

     > 说明
     >
     > 云对象的配置文件"function-config.json"不建议手动修改，否则将导致云对象部署失败或其它错误。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/YlZ8AmovT5CuhJ4NbM65Tw/zh-cn_image_0000002214858949.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6CAC599BB86A50C595A4E18D2F23A554FD00EEB3A73E6D0A186E268A961ED61)
   * 云对象入口文件"*xxx* .ts"（如"myCloudObject.ts"）：在此文件中编写云对象代码。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/aEsFjrUuRjeQZ9IDu2kzLQ/zh-cn_image_0000002214704565.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=CD055AE9A71EE39C2C7E4B0FB06B4BDA7D11B70E5DA49CDDD6CC701E0381AA7D)
   * 云对象依赖配置文件"package.json"：在此文件中添加依赖。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/e9yDFOGuS5-LsqUobqSsZA/zh-cn_image_0000002179338620.png?HW-CC-KV=V1&HW-CC-Date=20261229T071836Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3BACB528ED9995CE0BE28BE718B3D2B7CEC85BB569FF5EE2A75F66FD0BF184F)

