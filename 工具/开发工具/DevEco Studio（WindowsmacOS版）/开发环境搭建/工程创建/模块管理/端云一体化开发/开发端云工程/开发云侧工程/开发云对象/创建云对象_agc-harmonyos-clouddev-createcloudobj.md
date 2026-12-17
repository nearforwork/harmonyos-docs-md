# 创建云对象

首先您需要在云侧工程下创建云对象。

1. 右击"cloudfunctions"目录，选择"New > Cloud Function"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/yfOqAJXmQxOICLF1zKle6w/zh-cn_image_0000002383015456.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3453FF6B371419C574C96E93A6C0D14581C05E62218A1F47488173D003FBE7A)

2. 在"Select the Cloud Function Type"栏选择"Cloud Object"，输入云对象名称（如"my-cloud-object"），点击"OK"。 与云函数名一样，云对象名称长度2-63个字符，仅支持小写英文字母、数字、中划线（-），首字符必须为小写字母，结尾不能为中划线（-）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/JT-k1mhaS0qRxI-VUF_ECw/zh-cn_image_0000002179498304.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B70509BEBE8AB83C51D6FC616ABD302BB4F242C7138000D585F2DEC0D490E7F)

   "cloudfunctions"目录下生成新建的云对象目录，目录下主要包含如下文件：
   * 云对象配置文件"function-config.json"：包含handler、触发器等信息。
     * handler: 云对象的入口模块及云对象导出的类，通过"."连接。
     * functionType：表示函数类型，"0"表示云函数，"1"表示云对象。
     * triggers：定义了云对象使用的触发器类型，当前云对象仅支持HTTP触发器。

     > 说明
     >
     > 云对象的配置文件"function-config.json"不建议手动修改，否则将导致云对象部署失败或其它错误。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/T-rkG18AQp2foKjffngbXg/zh-cn_image_0000002214858949.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=79DFC1D3E55655480C8BE57B361F3828AED9F881A81B5711270136E884A9697D)
   * 云对象入口文件"*xxx* .ts"（如"myCloudObject.ts"）：在此文件中编写云对象代码。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/gmKEZp23TRGjrJnBMVRClA/zh-cn_image_0000002214704565.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=6173A0EC3E0BDD131E1787E5CA2354D16D2D38F2F9C907BB59951271DB46505C)
   * 云对象依赖配置文件"package.json"：在此文件中添加依赖。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/W9IUovZxS7qs9ucMbMtUVw/zh-cn_image_0000002179338620.png?HW-CC-KV=V1&HW-CC-Date=20261217T034406Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5BA8E1D80475E6C9D2CCA5FFB10CFD45C4FE64B029805090C73B26A520C2E06)

