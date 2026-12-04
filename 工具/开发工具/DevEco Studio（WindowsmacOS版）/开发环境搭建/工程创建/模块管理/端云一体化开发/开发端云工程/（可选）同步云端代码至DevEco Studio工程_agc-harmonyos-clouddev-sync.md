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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/wI3w53FBRNm45Vj-F3VHRA/zh-cn_image_0000002214704461.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=871B6FE93D9EC23D12AC66E12FC3E75F57F706D9A7AFAE9C796A46BDB02A85EF)
2. 在确认弹框中点击"Overwrite"，HarmonyOS 开发者中心的云对象"id-generator"将覆盖更新本地云对象"id-generator"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/8LC3pDtFQj69mb_8p5TWmw/zh-cn_image_0000002214704477.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B9D223AABD918EF58E8E6DEFF437E407D7D87E113C406B84EEBD4D911D6573A)

3. 等待同步完成，"cloudfunctions"目录下将生成从云端同步下来的云对象"id-generator"，同时将本地原云对象"id-generator"备份在同路径下。 说明
   >
   > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/ysCC1NSOTbKZtNJWRI8icQ/zh-cn_image_0000002179498228.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=3762B76742AE5A2E93FD8008039C3743908CB9DA45C43F3F638D99347409F8B5)

### 批量同步云函数/云对象

批量同步云函数/云对象即将HarmonyOS 开发者中心当前项目下的所有云函数/云对象同步至本地工程。

1. 右击"cloudfunctions"目录，选择"Sync Cloud Functions"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/i2c4uu-0SEuUhIvcRsXlEw/zh-cn_image_0000002179338512.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F37034F8B678E8EE5A381248A4B2AE706EDFD846B54D5CB76CE84C9207F3802)
2. 弹窗提示您本地工程下存在同名云函数/云对象。
   * 选择"Skip"，同步时将跳过本地同名云函数/云对象。
   * 选择"Overwrite"，HarmonyOS 开发者中心的云函数/云对象将覆盖更新本地同名云函数/云对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/OBBpT6JCTx-6JMAZqBF7Pg/zh-cn_image_0000002214704441.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=B44DAE58B8D10B91C13FC34793414B1B1BF91E48309BAE6069003C677591B59D)
3. 如选择"Skip"，等待同步完成后，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的不同步。 如下图，"cloudfunctions"目录下新增了云端同步下来的"test-cloud-function"，上图中本地已存在的云函数/云对象未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/EXzHm_NGRkOKJelsML8n1g/zh-cn_image_0000002214704485.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=6AE9B68773EF522E376E5AA46E8EB03B7B2031C261F32CBE76575289AC42BA3D)
4. 如选择"Overwrite"，等待同步完成后，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象；本地同名云函数/云对象也被覆盖更新，同时更新前的原云函数/云对象会备份在同路径下。 如下图，"cloudfunctions"目录下新增了云端同步下来的"test-cloud-function"，本地已存在的几个云函数/云对象也被覆盖更新，并且均生成了备份文件"xxxx-*备份时间*.backup"。

   > 说明
   >
   > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/7kmwbWcnSuykh2h27UQ_Zg/zh-cn_image_0000002179338508.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=C16D76CF8E41ED54360F08814A2C585B9D8FF3B9AF2025E52908FA59CAE3BE5D)

## 同步云数据库

> 说明
>
> 目前仅支持同步对象类型。

### 同步单个对象类型

对象类型部署到HarmonyOS 开发者中心后，如又发生了新改动，您可再将云端的对象类型同步到本地。

1. 右击对象类型JSON文件（以"objecttype1.json"为例），选择"Sync 'objecttype1.json'"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/A9Run01wQp-122Kjj46wFQ/zh-cn_image_0000002179498216.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB21AAD5FFDE1B6731C70B6F636273DC6EB65F85484002B000FEA07E249F5381)

2. 在确认弹框中点击"Overwrite"，HarmonyOS 开发者中心的对象类型"objecttype1.json"将覆盖更新本地对象类型"objecttype1.json"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/cOEcn23rTnS-Pj7aIzJBiw/zh-cn_image_0000002214704465.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=B17169F969D03CED2A7C32D42482520214DECE74B3378AEACCB61B8B2D2E48C1)

3. 等待同步完成，"objecttype"目录下将生成从云端同步下来的对象类型"objecttype1.json"。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。

   > 说明
   >
   > 后续如执行部署，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/oIMcaAH3QXWV6KRg6j5roQ/zh-cn_image_0000002214704445.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=4498BAA47CE343A7A04405D7754208862450E1CEEB6A9351678E7A64BDBF2192)

### 批量同步对象类型

您可以将HarmonyOS 开发者中心当前项目下所有的对象类型一键同步至本地。

1. 右击"objecttype"目录，选择"Sync Object Type"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/eUG6YU03Qw-E8DlOm0Ytvg/zh-cn_image_0000002179338532.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E6E821687A40A40B6D700260C4E6A05926B929E2763F93F2F34A25E07917573)


2. 弹窗提示您本地工程下已存在同名对象类型，如下图"Post.json"与"objecttype1.json"。
   * 选择"Skip"，同步时将跳过本地同名对象类型。
   * 选择"Overwrite"，HarmonyOS 开发者中心的对象类型将覆盖更新本地同名对象类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/UHQKMCWdRp6QWoOjpMxN9g/zh-cn_image_0000002179498208.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=9160EB06B3A6BE8E0DCA6A97C9CF163F18A7F561B7F6530A54D789AEEE06F29B)
3. 如选择"Skip"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，本地已存在的不同步。 如下图，"objecttype"目录下新增了云端同步下来的"test_object.json"，本地已存在的"Post.json"与"objecttype1.json"未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/GMuVCFk1T-iygK80PksrAQ/zh-cn_image_0000002179498196.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABEECA51AFAF1CA23D3B14CF94CDABB5D9598DFFA88B3065A7B67122F5892D03)
4. 如选择"Overwrite"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的所有对象类型，本地已存在的对象类型也被覆盖更新。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。

   如下图，"objecttype"目录下生成了"test_object.json"、"Post.json"与"objecttype1.json"三个对象类型文件，其中："test_object.json"为从云端新同步下来的对象类型；"objecttype1.json"本地已存在且与云端内容一致，不生成备份；"Post.json"本地已存在但与云端内容存在差异，因此被覆盖更新，同时原"Post.json"备份为"Post.json-*备份时间* .backup"。 说明
   >
   > 后续如执行部署，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/4Jere4zhSLONE4aJTC2wvg/zh-cn_image_0000002214704489.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EA5959E761EC8A2522F6FD453DAC435AC9ACF32CBE67B4ED57642DE5735AA8A)

## 一键同步云侧代码

> 说明
>
> 对于使用DevEco Studio 4.1 Canary 2之前的版本部署的函数，同步下来的是JavaScript代码。

1. 右击云开发工程（"CloudProgram"），选择"Sync Cloud Program"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/ecKEn896QquxJCNnNRa_Aw/zh-cn_image_0000002214858849.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=F81356E3EAD5D2E38712DC61E8BE8FB42BD0BC6F2CDBD4F2F999262EFAEEE3B4)
2. 弹窗提示您本地工程下已存在同名对象类型/云函数/云对象。
   * 选择"Skip"，同步时将跳过本地同名对象类型/云函数/云对象。
   * 选择"Overwrite"，HarmonyOS 开发者中心的对象类型/云函数/云对象将覆盖更新本地同名对象类型/云函数/云对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/fZv1Ij-ZT8W2lhu1tdaelw/zh-cn_image_0000002214858861.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4FDCD75012EF6C1219BB0A852E9BFC710CE6A517F8835F8F7778D2BAF181680)
3. 如选择"Skip"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的云函数/云对象/对象类型均不同步。 如下图：

   * "objecttype"目录下新增了云端同步下来的"test_object.json"，本地已存在的"Post.json"与"objecttype1.json"未被覆盖更新。
   * "cloudfunctions"目录下生成了从云端同步下来的"test-cloud-function"，本地已存在的"id-generator"、"my-cloud-function"与"my-cloud-object"未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/fMaVx2UdQvis9xYeb2deXw/zh-cn_image_0000002179498236.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBAADC24EA23ABAF0ABF9D5F670C44FE0E0E3EBC97E2A9E6A5B35043304A43CD)
4. 如选择"Overwrite"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的云函数/云对象/对象类型也被覆盖更新。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。
   * 无论云端和本地的同名云函数/云对象代码是否一致，均会将本地原云函数/云对象备份在同路径下。

   如下图：
   * "objecttype"目录下生成了"test _object.json"、"Post.json"与"objecttype1.json"三个对象类型文件，其中："test _object.json"为从云端新同步下来的对象类型；"Post.json"本地已存在且与云端内容一致，不生成备份；"objecttype1.json"本地已存在但与云端内容存在差异，因此被覆盖更新，同时原"objecttype1.json"备份为"objecttype1.json-*备份时间*.backup"。
   * "cloudfunctions"目录下生成了从云端同步下来的"test-cloud-function"，本地已存在的"id-generator"、"my-cloud-function"与"my-cloud-object"也被覆盖更新，并且均生成了备份文件"xxxx-*备份时间* .backup"。 说明
     >
     > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/VN5m0fH0TkSWjRakhYKj0g/zh-cn_image_0000002179338516.png?HW-CC-KV=V1&HW-CC-Date=20261128T013708Z&HW-CC-Expire=31536000000&HW-CC-Sign=93AFEEE1EAA2B702E7805F38E5F18B8FF08CA9733DD734ACBF5D5306F62DA46F)

