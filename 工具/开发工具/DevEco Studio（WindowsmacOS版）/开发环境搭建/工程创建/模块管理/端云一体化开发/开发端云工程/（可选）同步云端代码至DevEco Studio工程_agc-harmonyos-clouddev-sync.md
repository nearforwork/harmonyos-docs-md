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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/fp77OMZsSTKZGiWiHF_ULQ/zh-cn_image_0000002214704461.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=08A204B0714D66B84E9E42D76152DD03CF6B83520BAC348FEFB465A459A49BB7)
2. 在确认弹框中点击"Overwrite"，HarmonyOS 开发者中心的云对象"id-generator"将覆盖更新本地云对象"id-generator"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/wNTmK0lfQkSMEDtyi47tWw/zh-cn_image_0000002214704477.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA60A173637029240CA8E097EFDF2D44EE266F023F2A1DE35DFA1329C25A4307)

3. 等待同步完成，"cloudfunctions"目录下将生成从云端同步下来的云对象"id-generator"，同时将本地原云对象"id-generator"备份在同路径下。 说明
   >
   > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/U0DavwSzTvSGOXNPFFobeg/zh-cn_image_0000002179498228.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=539CAB39C9C81D991BDF92A8A4BC98456DA9C20004D9CEED65B559D7E66DF68E)

### 批量同步云函数/云对象

批量同步云函数/云对象即将HarmonyOS 开发者中心当前项目下的所有云函数/云对象同步至本地工程。

1. 右击"cloudfunctions"目录，选择"Sync Cloud Functions"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/W4z9CexESPOAzaECtvaEiw/zh-cn_image_0000002179338512.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D59CFF96203F8E5D9DE2AEDE44DD8C6FFE9C277D9CA7055878F4C7406261C2C8)
2. 弹窗提示您本地工程下存在同名云函数/云对象。
   * 选择"Skip"，同步时将跳过本地同名云函数/云对象。
   * 选择"Overwrite"，HarmonyOS 开发者中心的云函数/云对象将覆盖更新本地同名云函数/云对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/zN2c7LA6QmC5xxjSDwx90g/zh-cn_image_0000002214704441.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=72B1E95AC1D0DBB26E7C736F8FE16CCDE5213394F92D605806BECE023726E456)
3. 如选择"Skip"，等待同步完成后，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的不同步。 如下图，"cloudfunctions"目录下新增了云端同步下来的"test-cloud-function"，上图中本地已存在的云函数/云对象未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/lFC-pLKcRRSUSNE7je9T1Q/zh-cn_image_0000002214704485.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=772D4128299531AA5981447B95785B8778FA81533FBE76E8B2609324D0554A03)
4. 如选择"Overwrite"，等待同步完成后，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象；本地同名云函数/云对象也被覆盖更新，同时更新前的原云函数/云对象会备份在同路径下。 如下图，"cloudfunctions"目录下新增了云端同步下来的"test-cloud-function"，本地已存在的几个云函数/云对象也被覆盖更新，并且均生成了备份文件"xxxx-*备份时间*.backup"。

   > 说明
   >
   > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/evuX40HgQ_6uVS74YCTiVQ/zh-cn_image_0000002179338508.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=27070B6F89EE529B35BC3FD62EE130E92E4390C7D8144AAAD80831149A9B24A7)

## 同步云数据库

> 说明
>
> 目前仅支持同步对象类型。

### 同步单个对象类型

对象类型部署到HarmonyOS 开发者中心后，如又发生了新改动，您可再将云端的对象类型同步到本地。

1. 右击对象类型JSON文件（以"objecttype1.json"为例），选择"Sync 'objecttype1.json'"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/BnL2dN_qQOSu0mKnZFcS-Q/zh-cn_image_0000002179498216.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=E529286991A66B62B8631E67F5BD52672EC0AC050669E3A3AF2572DE93F7FDD2)

2. 在确认弹框中点击"Overwrite"，HarmonyOS 开发者中心的对象类型"objecttype1.json"将覆盖更新本地对象类型"objecttype1.json"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/5XqVivJqRZSw9E_uqXD5_g/zh-cn_image_0000002214704465.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4002A2ECCDEBD9505240A789A786608C14AC88A58DFF512C4D9E946866FDF02)

3. 等待同步完成，"objecttype"目录下将生成从云端同步下来的对象类型"objecttype1.json"。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。

   > 说明
   >
   > 后续如执行部署，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/CgXJUEgUQjyXqhGtvDXZeg/zh-cn_image_0000002214704445.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE42DFA16ADC56627CD48E0223695D2EA06975FF353B3BB4910051A82D06351E)

### 批量同步对象类型

您可以将HarmonyOS 开发者中心当前项目下所有的对象类型一键同步至本地。

1. 右击"objecttype"目录，选择"Sync Object Type"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/UKdwI9ueSx2MGbdUEdtlAQ/zh-cn_image_0000002179338532.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E43C4E825D07706BB2C96F6FA40F8A3FE133BC53EDA9E1534907FC55B897692)


2. 弹窗提示您本地工程下已存在同名对象类型，如下图"Post.json"与"objecttype1.json"。
   * 选择"Skip"，同步时将跳过本地同名对象类型。
   * 选择"Overwrite"，HarmonyOS 开发者中心的对象类型将覆盖更新本地同名对象类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/vZM7hjYMSUqwQLPa-Fc3fw/zh-cn_image_0000002179498208.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=636F182B4B02446564137BFC1033CF40FFDCE027DA51A15F45D1DD52DB4B71B6)
3. 如选择"Skip"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，本地已存在的不同步。 如下图，"objecttype"目录下新增了云端同步下来的"test_object.json"，本地已存在的"Post.json"与"objecttype1.json"未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/3Zn8szidQ8-FDMCmr8JUAQ/zh-cn_image_0000002179498196.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE76B9E75DA16F85E6EB7EA5ECB1656E45F54B1587B623619ACF6FA2356EE6C0)
4. 如选择"Overwrite"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的所有对象类型，本地已存在的对象类型也被覆盖更新。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。

   如下图，"objecttype"目录下生成了"test_object.json"、"Post.json"与"objecttype1.json"三个对象类型文件，其中："test_object.json"为从云端新同步下来的对象类型；"objecttype1.json"本地已存在且与云端内容一致，不生成备份；"Post.json"本地已存在但与云端内容存在差异，因此被覆盖更新，同时原"Post.json"备份为"Post.json-*备份时间* .backup"。 说明
   >
   > 后续如执行部署，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/ZUxlycMfSVqDSj1GcVWiUg/zh-cn_image_0000002214704489.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=53091370944F3EAACC7EA434A981B813513C6DDAB2B4AFA5B2C38775C5B9652A)

## 一键同步云侧代码

> 说明
>
> 对于使用DevEco Studio 4.1 Canary 2之前的版本部署的函数，同步下来的是JavaScript代码。

1. 右击云开发工程（"CloudProgram"），选择"Sync Cloud Program"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/Wrkn3v48QXyyOuP-6iZmpg/zh-cn_image_0000002214858849.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=C82EDD45A87DF932F8150F0E3451BB56C3C791724C1198D1B96847513F140DFE)
2. 弹窗提示您本地工程下已存在同名对象类型/云函数/云对象。
   * 选择"Skip"，同步时将跳过本地同名对象类型/云函数/云对象。
   * 选择"Overwrite"，HarmonyOS 开发者中心的对象类型/云函数/云对象将覆盖更新本地同名对象类型/云函数/云对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/_Haq1IgdRsOsd-FBb1L1iw/zh-cn_image_0000002214858861.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=951A355E118DFF52FFA966815371A5C76714C61E81BD8599F33FB4490D4AD6AA)
3. 如选择"Skip"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的云函数/云对象/对象类型均不同步。 如下图：

   * "objecttype"目录下新增了云端同步下来的"test_object.json"，本地已存在的"Post.json"与"objecttype1.json"未被覆盖更新。
   * "cloudfunctions"目录下生成了从云端同步下来的"test-cloud-function"，本地已存在的"id-generator"、"my-cloud-function"与"my-cloud-object"未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/hvCZ98hVSlKlaoyzXuA3dQ/zh-cn_image_0000002179498236.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BFB468BCD8B7181D5AE5DC8AC3DA854447BBA5278519F66ECF16B5A7C63A5AB)
4. 如选择"Overwrite"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的云函数/云对象/对象类型也被覆盖更新。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。
   * 无论云端和本地的同名云函数/云对象代码是否一致，均会将本地原云函数/云对象备份在同路径下。

   如下图：
   * "objecttype"目录下生成了"test _object.json"、"Post.json"与"objecttype1.json"三个对象类型文件，其中："test _object.json"为从云端新同步下来的对象类型；"Post.json"本地已存在且与云端内容一致，不生成备份；"objecttype1.json"本地已存在但与云端内容存在差异，因此被覆盖更新，同时原"objecttype1.json"备份为"objecttype1.json-*备份时间*.backup"。
   * "cloudfunctions"目录下生成了从云端同步下来的"test-cloud-function"，本地已存在的"id-generator"、"my-cloud-function"与"my-cloud-object"也被覆盖更新，并且均生成了备份文件"xxxx-*备份时间* .backup"。 说明
     >
     > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/Xt8aMCeVT_ijOc_IlAM7jg/zh-cn_image_0000002179338516.png?HW-CC-KV=V1&HW-CC-Date=20261229T071835Z&HW-CC-Expire=31536000000&HW-CC-Sign=D2B12D395B75350BE3FC24A787C51557F1AB2472388A4E8D1A03E4FD4D6FFF82)

