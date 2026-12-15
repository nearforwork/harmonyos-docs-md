# （可选）同步云端代码至DevEco Studio工程

DevEco Studio还支持您将HarmonyOS 开发者中心当前项目下的代码同步至本地工程，包括之前从本地部署到HarmonyOS 开发者中心的代码、以及在HarmonyOS 开发者中心编写的代码，以保证云端和本地的版本一致性，方便您的日常开发。

云端代码同步目前支持以下模式：[仅同步云函数/云对象](#section588213529814)、[仅同步云数据库](#section474014335350)、[一键同步云侧代码](#section1198316575339)。

## 同步云函数/云对象

> 说明
>
> 对于使用DevEco Studio 4.1 Canary 2之前的版本部署的函数，同步下来的是JavaScript代码。

### 同步单个云函数/云对象

云函数/云对象部署到HarmonyOS 开发者中心后，如在云端又进行了新改动，您可再将云端的云函数/云对象同步到本地工程。云函数/云对象的同步方式一致，下文以云对象为例进行说明。

1. 右击云对象目录，选择"Sync '*云对象名* '"。下文以云对象"id-generator"为例。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/VDKz79aaTSGBf8u5MEDIWA/zh-cn_image_0000002214704461.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=516BC469829EB398A42099343C70F3BC0EF9ACA0FB4AF814A324F31B160F0A8F)
2. 在确认弹框中点击"Overwrite"，HarmonyOS 开发者中心的云对象"id-generator"将覆盖更新本地云对象"id-generator"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/5oD4CsQfT0CWspPbhPDj9g/zh-cn_image_0000002214704477.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=04483A15F39881493449B0A3529936D5EB236D720A2A70ACFD46C982474C1639)

3. 等待同步完成，"cloudfunctions"目录下将生成从云端同步下来的云对象"id-generator"，同时将本地原云对象"id-generator"备份在同路径下。 说明
   >
   > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/i2uX-gXLQPuxwU5a6LQacw/zh-cn_image_0000002179498228.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E42E344A12B3C224D535093312B8B4C24DE90273D646B8CC0330B62108C2D56)

### 批量同步云函数/云对象

批量同步云函数/云对象即将HarmonyOS 开发者中心当前项目下的所有云函数/云对象同步至本地工程。

1. 右击"cloudfunctions"目录，选择"Sync Cloud Functions"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/wy6fMulVRxW3GfBOC1PAoQ/zh-cn_image_0000002179338512.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD28525D6960878AC00A5928CC4315086C9A9573C2C924A745AB76C67816EDA0)
2. 弹窗提示您本地工程下存在同名云函数/云对象。
   * 选择"Skip"，同步时将跳过本地同名云函数/云对象。
   * 选择"Overwrite"，HarmonyOS 开发者中心的云函数/云对象将覆盖更新本地同名云函数/云对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/LdxCIIROQcKAnfFB9xGkag/zh-cn_image_0000002214704441.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=40FFE56E9FBA19609F8415EC3A8BDCDC71DB4ABF186FAA9FC4160A2C4DF4C6E0)
3. 如选择"Skip"，等待同步完成后，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的不同步。 如下图，"cloudfunctions"目录下新增了云端同步下来的"test-cloud-function"，上图中本地已存在的云函数/云对象未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/PtundX9CR9-7hWl3mKrJBA/zh-cn_image_0000002214704485.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=79F0E09CAB72EFD1A4701B8CCEEB692E9D1CA82CB3F5DB19B22BB09773B00E5D)
4. 如选择"Overwrite"，等待同步完成后，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象；本地同名云函数/云对象也被覆盖更新，同时更新前的原云函数/云对象会备份在同路径下。 如下图，"cloudfunctions"目录下新增了云端同步下来的"test-cloud-function"，本地已存在的几个云函数/云对象也被覆盖更新，并且均生成了备份文件"xxxx-*备份时间*.backup"。

   > 说明
   >
   > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/Jxx5RDQ9QBey7n6EIX33Fw/zh-cn_image_0000002179338508.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D1F54F89803CD78A70D6A14A6B194C3BB3ACD034855E0843EBC4DE4DFDADBAE)

## 同步云数据库

> 说明
>
> 目前仅支持同步对象类型。

### 同步单个对象类型

对象类型部署到HarmonyOS 开发者中心后，如又发生了新改动，您可再将云端的对象类型同步到本地。

1. 右击对象类型JSON文件（以"objecttype1.json"为例），选择"Sync 'objecttype1.json'"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/MeMz-aoFRp6psZ-Yhutetw/zh-cn_image_0000002179498216.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=C94B56E7034A572D515DC1AD0A8DB03C4353B892330118010EB68FDB09942AE6)

2. 在确认弹框中点击"Overwrite"，HarmonyOS 开发者中心的对象类型"objecttype1.json"将覆盖更新本地对象类型"objecttype1.json"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/VwQldydtTSyoyvWPuKbt8w/zh-cn_image_0000002214704465.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D8A7129F5E316FE037150FF0F1F0EDC1D7AE81DD96EB21125E8F25C40D3E65D)

3. 等待同步完成，"objecttype"目录下将生成从云端同步下来的对象类型"objecttype1.json"。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。

   > 说明
   >
   > 后续如执行部署，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/sLgEKIIMSWWxZ5cbghHYeg/zh-cn_image_0000002214704445.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB8CF7B50F1565468E3FFB48BDFB0A657E988068F547B5F0C0A1CBC6926268E5)

### 批量同步对象类型

您可以将HarmonyOS 开发者中心当前项目下所有的对象类型一键同步至本地。

1. 右击"objecttype"目录，选择"Sync Object Type"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/n7sCNGB5T0qSDaZSAjLcnw/zh-cn_image_0000002179338532.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=A68A63E10E1D448B299D7EAD80CB90F013EFA6620EF8B75D26D8D1EF6C826D16)


2. 弹窗提示您本地工程下已存在同名对象类型，如下图"Post.json"与"objecttype1.json"。
   * 选择"Skip"，同步时将跳过本地同名对象类型。
   * 选择"Overwrite"，HarmonyOS 开发者中心的对象类型将覆盖更新本地同名对象类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/GeMFn0SnTqa9MnjYxpVazg/zh-cn_image_0000002179498208.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=80356BEA2AEA60A2FEF3AB83AF06EF6A05C768295A16D2841BF70077E18A3AFF)
3. 如选择"Skip"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，本地已存在的不同步。 如下图，"objecttype"目录下新增了云端同步下来的"test_object.json"，本地已存在的"Post.json"与"objecttype1.json"未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/jMGimhsGQL6__-_RtFXsJQ/zh-cn_image_0000002179498196.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=99EBFD75B3AB8F1215E1B05DDAB05FDEEC412BB98112DF24CB01D3E62C63F6FB)
4. 如选择"Overwrite"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的所有对象类型，本地已存在的对象类型也被覆盖更新。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。

   如下图，"objecttype"目录下生成了"test_object.json"、"Post.json"与"objecttype1.json"三个对象类型文件，其中："test_object.json"为从云端新同步下来的对象类型；"objecttype1.json"本地已存在且与云端内容一致，不生成备份；"Post.json"本地已存在但与云端内容存在差异，因此被覆盖更新，同时原"Post.json"备份为"Post.json-*备份时间* .backup"。 说明
   >
   > 后续如执行部署，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a2/v3/V7n0iKNISFq8VYBpGfw6XQ/zh-cn_image_0000002214704489.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=E77871C357FCB624D73C19039C0D69E77D30EA37AE6F84CB608FA34EFA80BCAF)

## 一键同步云侧代码

> 说明
>
> 对于使用DevEco Studio 4.1 Canary 2之前的版本部署的函数，同步下来的是JavaScript代码。

1. 右击云开发工程（"CloudProgram"），选择"Sync Cloud Program"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/t9WPI_oMQ1a58MEmRxev3g/zh-cn_image_0000002214858849.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=774F668BD3A41E8DE16D408780B195F738FB1B57D15A40F980CEF3322187D556)
2. 弹窗提示您本地工程下已存在同名对象类型/云函数/云对象。
   * 选择"Skip"，同步时将跳过本地同名对象类型/云函数/云对象。
   * 选择"Overwrite"，HarmonyOS 开发者中心的对象类型/云函数/云对象将覆盖更新本地同名对象类型/云函数/云对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/-5aysGKmRx-KsIzi76rBBw/zh-cn_image_0000002214858861.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=154563CAD7FBC9B629FA799E034B0FF0044BB59FDA1E8F5CCFE0CD728F8725F6)
3. 如选择"Skip"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的云函数/云对象/对象类型均不同步。 如下图：

   * "objecttype"目录下新增了云端同步下来的"test_object.json"，本地已存在的"Post.json"与"objecttype1.json"未被覆盖更新。
   * "cloudfunctions"目录下生成了从云端同步下来的"test-cloud-function"，本地已存在的"id-generator"、"my-cloud-function"与"my-cloud-object"未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/7DRjhgeqQx2sd6Gs9yeN9w/zh-cn_image_0000002179498236.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=7083EF2923B58D25A9CB5EABF815F7852B1469B37EAF54FD35600513BFB3E0DA)
4. 如选择"Overwrite"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的云函数/云对象/对象类型也被覆盖更新。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。
   * 无论云端和本地的同名云函数/云对象代码是否一致，均会将本地原云函数/云对象备份在同路径下。

   如下图：
   * "objecttype"目录下生成了"test _object.json"、"Post.json"与"objecttype1.json"三个对象类型文件，其中："test _object.json"为从云端新同步下来的对象类型；"Post.json"本地已存在且与云端内容一致，不生成备份；"objecttype1.json"本地已存在但与云端内容存在差异，因此被覆盖更新，同时原"objecttype1.json"备份为"objecttype1.json-*备份时间*.backup"。
   * "cloudfunctions"目录下生成了从云端同步下来的"test-cloud-function"，本地已存在的"id-generator"、"my-cloud-function"与"my-cloud-object"也被覆盖更新，并且均生成了备份文件"xxxx-*备份时间* .backup"。 说明
     >
     > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/ChKhp3YCTBayUPvVG9fENw/zh-cn_image_0000002179338516.png?HW-CC-KV=V1&HW-CC-Date=20261215T023605Z&HW-CC-Expire=31536000000&HW-CC-Sign=F6BBFBCD04FFE2A5ADD851AD517F2905E6E6DFC8B9D012ACB4D5751BB299A835)

