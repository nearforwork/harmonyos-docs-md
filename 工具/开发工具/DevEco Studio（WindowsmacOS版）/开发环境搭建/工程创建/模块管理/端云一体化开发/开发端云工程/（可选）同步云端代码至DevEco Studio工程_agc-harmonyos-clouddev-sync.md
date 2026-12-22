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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/IkbCbnaYTx2RSGz7N4PjZg/zh-cn_image_0000002214704461.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=66A4A33844533BB41EEADBE2F8D53048EC130322221704205A5F6153825A7889)
2. 在确认弹框中点击"Overwrite"，HarmonyOS 开发者中心的云对象"id-generator"将覆盖更新本地云对象"id-generator"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/ABHLGd74QQ6SF80YDkz-jw/zh-cn_image_0000002214704477.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE7B3B2315A7C2DB2C6D3046151A4982B517467B06B4FD1C344F6C1DE0214A9F)

3. 等待同步完成，"cloudfunctions"目录下将生成从云端同步下来的云对象"id-generator"，同时将本地原云对象"id-generator"备份在同路径下。 说明
   >
   > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/mC--lmXpSiuAtrUE9szvjg/zh-cn_image_0000002179498228.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=2085BA6CDDA85DF90A16117E34D9EEC010FC7D91248478835215012B72255CC4)

### 批量同步云函数/云对象

批量同步云函数/云对象即将HarmonyOS 开发者中心当前项目下的所有云函数/云对象同步至本地工程。

1. 右击"cloudfunctions"目录，选择"Sync Cloud Functions"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/AUWrgoAzQbO_zMb7D4cunA/zh-cn_image_0000002179338512.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=41B40DCC65ACDEA87AF20FE73012B2BEC1D0F2E45627F8173ECE9D57EFEEC206)
2. 弹窗提示您本地工程下存在同名云函数/云对象。
   * 选择"Skip"，同步时将跳过本地同名云函数/云对象。
   * 选择"Overwrite"，HarmonyOS 开发者中心的云函数/云对象将覆盖更新本地同名云函数/云对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/fbYRy_l4T1yUQmo5a9uqEg/zh-cn_image_0000002214704441.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=9D0C06E12D0EF0848D0EC832EF55C92FF67E65BBD97C1017EF733A197FE1EF9F)
3. 如选择"Skip"，等待同步完成后，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的不同步。 如下图，"cloudfunctions"目录下新增了云端同步下来的"test-cloud-function"，上图中本地已存在的云函数/云对象未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/G4M4BmCOStWRKa9wH-4p9g/zh-cn_image_0000002214704485.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1E0AF388D768CA93E1A4B409F376055E29753553B796DCE0E403E64182709B0)
4. 如选择"Overwrite"，等待同步完成后，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象；本地同名云函数/云对象也被覆盖更新，同时更新前的原云函数/云对象会备份在同路径下。 如下图，"cloudfunctions"目录下新增了云端同步下来的"test-cloud-function"，本地已存在的几个云函数/云对象也被覆盖更新，并且均生成了备份文件"xxxx-*备份时间*.backup"。

   > 说明
   >
   > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/B_PrCV8AShCvkDUaQm_brQ/zh-cn_image_0000002179338508.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C90E250B2E91505C66B049000614D27018236AE5E430A66CB07116669AA4E82)

## 同步云数据库

> 说明
>
> 目前仅支持同步对象类型。

### 同步单个对象类型

对象类型部署到HarmonyOS 开发者中心后，如又发生了新改动，您可再将云端的对象类型同步到本地。

1. 右击对象类型JSON文件（以"objecttype1.json"为例），选择"Sync 'objecttype1.json'"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/Ls1ZkgrTRBOUK0UUCvL8IA/zh-cn_image_0000002179498216.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA13DD55EAE71B78BAEEF1D0BEEF635576BBDDABC19AE3005E58A5CADF837022)

2. 在确认弹框中点击"Overwrite"，HarmonyOS 开发者中心的对象类型"objecttype1.json"将覆盖更新本地对象类型"objecttype1.json"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/6g5JgiQmQw-T0kHACX0nvg/zh-cn_image_0000002214704465.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=26FAB1DD0D7F725880A4E7CD27EC67D72F35A17FD2C742BF45F929EC792C3B46)

3. 等待同步完成，"objecttype"目录下将生成从云端同步下来的对象类型"objecttype1.json"。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。

   > 说明
   >
   > 后续如执行部署，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/q6uDn1IdTdmSSTtFgDIKMw/zh-cn_image_0000002214704445.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=86B9E4A3BC9377D5CB33778CDC0CC7209245DE0F01A1A99BD75D4F678FCBD8B4)

### 批量同步对象类型

您可以将HarmonyOS 开发者中心当前项目下所有的对象类型一键同步至本地。

1. 右击"objecttype"目录，选择"Sync Object Type"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/PQT2KoVESfWtgOSOMnqtkw/zh-cn_image_0000002179338532.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=36B901A171385586C3D75F24F5BE42152AA0F5ADCADAE8A4D54AE0C1B0B39511)


2. 弹窗提示您本地工程下已存在同名对象类型，如下图"Post.json"与"objecttype1.json"。
   * 选择"Skip"，同步时将跳过本地同名对象类型。
   * 选择"Overwrite"，HarmonyOS 开发者中心的对象类型将覆盖更新本地同名对象类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/WXVSPG5qQd2iDDtmnrshTQ/zh-cn_image_0000002179498208.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB12430C10FD252703F74487027A9C9F5101037EF048C911A851D10E13C3EE81)
3. 如选择"Skip"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，本地已存在的不同步。 如下图，"objecttype"目录下新增了云端同步下来的"test_object.json"，本地已存在的"Post.json"与"objecttype1.json"未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/8ZrbeUbXQaSl_kWWUxVNDg/zh-cn_image_0000002179498196.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=F65B0CE2C536E47373477AE3658B89E7B0C1F3EEAFC64341570A9F29CB1FF5DB)
4. 如选择"Overwrite"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的所有对象类型，本地已存在的对象类型也被覆盖更新。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。

   如下图，"objecttype"目录下生成了"test_object.json"、"Post.json"与"objecttype1.json"三个对象类型文件，其中："test_object.json"为从云端新同步下来的对象类型；"objecttype1.json"本地已存在且与云端内容一致，不生成备份；"Post.json"本地已存在但与云端内容存在差异，因此被覆盖更新，同时原"Post.json"备份为"Post.json-*备份时间* .backup"。 说明
   >
   > 后续如执行部署，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/9oVWKyzmSEiG93KReRdIhA/zh-cn_image_0000002214704489.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=22D0CA93D2E3B8C9CD5B872AD42E3C384EE0BEEFFB3F5A8AD3FAC6035A8F51D2)

## 一键同步云侧代码

> 说明
>
> 对于使用DevEco Studio 4.1 Canary 2之前的版本部署的函数，同步下来的是JavaScript代码。

1. 右击云开发工程（"CloudProgram"），选择"Sync Cloud Program"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/DXJeBHAbRWGfcfHPIuNxCw/zh-cn_image_0000002214858849.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=59EE6C6D9A44B2B741A46974130213252E5688D4A04C9FAB420D130045624C67)
2. 弹窗提示您本地工程下已存在同名对象类型/云函数/云对象。
   * 选择"Skip"，同步时将跳过本地同名对象类型/云函数/云对象。
   * 选择"Overwrite"，HarmonyOS 开发者中心的对象类型/云函数/云对象将覆盖更新本地同名对象类型/云函数/云对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/56-NsK_gTtajfy7_NUu8Lg/zh-cn_image_0000002214858861.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=7346D08B4B34481ADAD6C8691EFEA2FC466F5FEA92ACD3606AB3ADA1420EDD01)
3. 如选择"Skip"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的云函数/云对象/对象类型均不同步。 如下图：

   * "objecttype"目录下新增了云端同步下来的"test_object.json"，本地已存在的"Post.json"与"objecttype1.json"未被覆盖更新。
   * "cloudfunctions"目录下生成了从云端同步下来的"test-cloud-function"，本地已存在的"id-generator"、"my-cloud-function"与"my-cloud-object"未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/KSLPKJQgSyKkjFeXfAZUyw/zh-cn_image_0000002179498236.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDA591B294BDB0D0BF3114B027D41F3A42FAA89AF01DC774C1B50EE81ED64A70)
4. 如选择"Overwrite"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的云函数/云对象/对象类型也被覆盖更新。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。
   * 无论云端和本地的同名云函数/云对象代码是否一致，均会将本地原云函数/云对象备份在同路径下。

   如下图：
   * "objecttype"目录下生成了"test _object.json"、"Post.json"与"objecttype1.json"三个对象类型文件，其中："test _object.json"为从云端新同步下来的对象类型；"Post.json"本地已存在且与云端内容一致，不生成备份；"objecttype1.json"本地已存在但与云端内容存在差异，因此被覆盖更新，同时原"objecttype1.json"备份为"objecttype1.json-*备份时间*.backup"。
   * "cloudfunctions"目录下生成了从云端同步下来的"test-cloud-function"，本地已存在的"id-generator"、"my-cloud-function"与"my-cloud-object"也被覆盖更新，并且均生成了备份文件"xxxx-*备份时间* .backup"。 说明
     >
     > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/C4W84EdfSPGorBOKIlwLPQ/zh-cn_image_0000002179338516.png?HW-CC-KV=V1&HW-CC-Date=20261219T031103Z&HW-CC-Expire=31536000000&HW-CC-Sign=7EDBF0D7B87ECB3537D42CF1E2423376002AB3328158CB06BB6A8F4FF51EA775)

