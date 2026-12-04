# 创建云对象

首先您需要在云侧工程下创建云对象。

1. 右击"cloudfunctions"目录，选择"New > Cloud Function"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/wiuH6bvpTD-WJy3BjM8Ljg/zh-cn_image_0000002383015456.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECB9F3253CF9B4298B0BC9E423E87EE2F621889AC8574B46BC4B0688DF7B2235)

2. 在"Select the Cloud Function Type"栏选择"Cloud Object"，输入云对象名称（如"my-cloud-object"），点击"OK"。 与云函数名一样，云对象名称长度2-63个字符，仅支持小写英文字母、数字、中划线（-），首字符必须为小写字母，结尾不能为中划线（-）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/Stc1sPqOSL2DWdfb2lmtSg/zh-cn_image_0000002179498304.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=88E718EFCDEA96AE0AA52CDD47E610F76964C05C05AF697C3F3A72954F0B47B1)

   "cloudfunctions"目录下生成新建的云对象目录，目录下主要包含如下文件：
   * 云对象配置文件"function-config.json"：包含handler、触发器等信息。
     * handler: 云对象的入口模块及云对象导出的类，通过"."连接。
     * functionType：表示函数类型，"0"表示云函数，"1"表示云对象。
     * triggers：定义了云对象使用的触发器类型，当前云对象仅支持HTTP触发器。

     > 说明
     >
     > 云对象的配置文件"function-config.json"不建议手动修改，否则将导致云对象部署失败或其它错误。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/gwwYY-_UQNyoVQhWeu5DXA/zh-cn_image_0000002214858949.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=A44D6E43C88E158B4DB0C39ECEDD981553DCB4426A0626068DA7154D218524C3)
   * 云对象入口文件"*xxx* .ts"（如"myCloudObject.ts"）：在此文件中编写云对象代码。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/8EsQKWnRS8WKwNEwUnllYw/zh-cn_image_0000002214704565.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=68374C26DC1880F1F3DAE414711D3B08917A0AFC5BE9D86A0F380F0B16CD3A94)
   * 云对象依赖配置文件"package.json"：在此文件中添加依赖。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Y_xGHux4Tq2G27yUDjbprw/zh-cn_image_0000002179338620.png?HW-CC-KV=V1&HW-CC-Date=20261128T013709Z&HW-CC-Expire=31536000000&HW-CC-Sign=486619AAFBD058E076D278F004A3928E45497B96B7704CCAA0D205281ECE20AD)

