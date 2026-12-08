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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/9CLicDT6Q4yEimdVBHH0yg/zh-cn_image_0000002214704461.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=238CE6181311C92A14D56134A035B828813E7404286A06DD9A14A44A2BD474D0)
2. 在确认弹框中点击"Overwrite"，HarmonyOS 开发者中心的云对象"id-generator"将覆盖更新本地云对象"id-generator"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/W-aJU7alSsuPgeZjgvQefA/zh-cn_image_0000002214704477.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=5693681974E99D46374BC7F47CC33EFA7C7393C7FE76524153698E6C3C61F403)

3. 等待同步完成，"cloudfunctions"目录下将生成从云端同步下来的云对象"id-generator"，同时将本地原云对象"id-generator"备份在同路径下。 说明
   >
   > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/dGB0UzuJTgC7-J7jMnf5MQ/zh-cn_image_0000002179498228.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=41C3F07E73678869BC90220EB50AFA38EC408201D7A3E8D8F0B6CD1E41E629EB)

### 批量同步云函数/云对象

批量同步云函数/云对象即将HarmonyOS 开发者中心当前项目下的所有云函数/云对象同步至本地工程。

1. 右击"cloudfunctions"目录，选择"Sync Cloud Functions"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/jC5-KvazRIKn3_pP8KRj-g/zh-cn_image_0000002179338512.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=41A1D4AAC8CE2766E6133A97F55D3BAFF03194F3620246D6B23ABDF0661C63D7)
2. 弹窗提示您本地工程下存在同名云函数/云对象。
   * 选择"Skip"，同步时将跳过本地同名云函数/云对象。
   * 选择"Overwrite"，HarmonyOS 开发者中心的云函数/云对象将覆盖更新本地同名云函数/云对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/x4JvvS1SSpWrS1pbRHtp5Q/zh-cn_image_0000002214704441.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E107CF0D37EB4D75699CC8834140BD9030A7BA53160807FAFE873EF5B1CEBEB)
3. 如选择"Skip"，等待同步完成后，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的不同步。 如下图，"cloudfunctions"目录下新增了云端同步下来的"test-cloud-function"，上图中本地已存在的云函数/云对象未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/6BLJXRI5Tf2NJZPIA_yvFA/zh-cn_image_0000002214704485.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE8F02F62F4101527B47B7EBCC6BA7C73AD264524F87EC0BB09DA6CE39F1F30E)
4. 如选择"Overwrite"，等待同步完成后，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象；本地同名云函数/云对象也被覆盖更新，同时更新前的原云函数/云对象会备份在同路径下。 如下图，"cloudfunctions"目录下新增了云端同步下来的"test-cloud-function"，本地已存在的几个云函数/云对象也被覆盖更新，并且均生成了备份文件"xxxx-*备份时间*.backup"。

   > 说明
   >
   > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/jUu7kC6_SEyuceTI_NMD8g/zh-cn_image_0000002179338508.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=275A8450BC8F4489E36E9390C52C7A1C8296E29D0D186162EE2F9784790479A6)

## 同步云数据库

> 说明
>
> 目前仅支持同步对象类型。

### 同步单个对象类型

对象类型部署到HarmonyOS 开发者中心后，如又发生了新改动，您可再将云端的对象类型同步到本地。

1. 右击对象类型JSON文件（以"objecttype1.json"为例），选择"Sync 'objecttype1.json'"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/lLQl43YGSk-sXBafsPluuQ/zh-cn_image_0000002179498216.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4B3CA6498EAF8B3BB98819EC2F9FDA3ADEFE90F18321A6AD8540224943FBEC5)

2. 在确认弹框中点击"Overwrite"，HarmonyOS 开发者中心的对象类型"objecttype1.json"将覆盖更新本地对象类型"objecttype1.json"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/dKeiezHzTk6MrAwHAcktTw/zh-cn_image_0000002214704465.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D0253CE735254D7CC403DBA54B1135BCA850D9ABA70BBE22756276799E053CD)

3. 等待同步完成，"objecttype"目录下将生成从云端同步下来的对象类型"objecttype1.json"。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。

   > 说明
   >
   > 后续如执行部署，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/NNQJF1jjQc-aQTXpzS0fcQ/zh-cn_image_0000002214704445.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=114C60FCF2802D3B1CF478F36ABEB3DA5948F9C6FC311E71A339448E1BE4B440)

### 批量同步对象类型

您可以将HarmonyOS 开发者中心当前项目下所有的对象类型一键同步至本地。

1. 右击"objecttype"目录，选择"Sync Object Type"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/86nIaguvTkSWnUW0rpt5TA/zh-cn_image_0000002179338532.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=1536D3E5D4460F3AB7CDF3527C77FEF343A9DB22FFBB1119A3D560B6AC32380A)


2. 弹窗提示您本地工程下已存在同名对象类型，如下图"Post.json"与"objecttype1.json"。
   * 选择"Skip"，同步时将跳过本地同名对象类型。
   * 选择"Overwrite"，HarmonyOS 开发者中心的对象类型将覆盖更新本地同名对象类型。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/w_zmIYfLRg6PNe2TU7i2zQ/zh-cn_image_0000002179498208.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=49F678792EF1866CBBD5D1551D716839590E13ACCD7E2738F85ECE54269D165C)
3. 如选择"Skip"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，本地已存在的不同步。 如下图，"objecttype"目录下新增了云端同步下来的"test_object.json"，本地已存在的"Post.json"与"objecttype1.json"未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/xrZxc5gUSkqaL5681ZrjzQ/zh-cn_image_0000002179498196.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B7F74C8B5C7A144AAA9F34FFD842B7B8E91042BCA102066ED0619EBCFFEC80A)
4. 如选择"Overwrite"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的所有对象类型，本地已存在的对象类型也被覆盖更新。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。

   如下图，"objecttype"目录下生成了"test_object.json"、"Post.json"与"objecttype1.json"三个对象类型文件，其中："test_object.json"为从云端新同步下来的对象类型；"objecttype1.json"本地已存在且与云端内容一致，不生成备份；"Post.json"本地已存在但与云端内容存在差异，因此被覆盖更新，同时原"Post.json"备份为"Post.json-*备份时间* .backup"。 说明
   >
   > 后续如执行部署，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/6o9sumpwRUWqo42v5K0uCQ/zh-cn_image_0000002214704489.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=706BC848641458FBC8E86A0400ED248F93760ABF881E04FB6407599231B38844)

## 一键同步云侧代码

> 说明
>
> 对于使用DevEco Studio 4.1 Canary 2之前的版本部署的函数，同步下来的是JavaScript代码。

1. 右击云开发工程（"CloudProgram"），选择"Sync Cloud Program"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/x_QvdnhmRFaoXItKgTExSQ/zh-cn_image_0000002214858849.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2F5C6B7654FEF3903DE82EAC905513F6EBF59AAAA87473DB13DC86EE78C2886)
2. 弹窗提示您本地工程下已存在同名对象类型/云函数/云对象。
   * 选择"Skip"，同步时将跳过本地同名对象类型/云函数/云对象。
   * 选择"Overwrite"，HarmonyOS 开发者中心的对象类型/云函数/云对象将覆盖更新本地同名对象类型/云函数/云对象。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/wSRoAcuDT0aGDpq3PXyAHg/zh-cn_image_0000002214858861.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=64CB4E0A314CA34AFEF7C209C9BB0A4CCA7DAD7C4547EE40B2652D3EDC26CEBC)
3. 如选择"Skip"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的云函数/云对象/对象类型均不同步。 如下图：

   * "objecttype"目录下新增了云端同步下来的"test_object.json"，本地已存在的"Post.json"与"objecttype1.json"未被覆盖更新。
   * "cloudfunctions"目录下生成了从云端同步下来的"test-cloud-function"，本地已存在的"id-generator"、"my-cloud-function"与"my-cloud-object"未被覆盖更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/Zr7NaGH9QKmSpW5OWWBNWg/zh-cn_image_0000002179498236.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=2437CEEE82DA630733DD33CF994E1D8C2D5E9CC42DC4FC6D6B2E3196EBF8CD30)
4. 如选择"Overwrite"，等待同步完成后，"objecttype"目录下将生成从云端同步下来的本项目下所有对象类型，"cloudfunctions"目录下将生成从云端同步下来的本项目下所有云函数/云对象，本地已存在的云函数/云对象/对象类型也被覆盖更新。
   * 如果云端和本地的同名对象类型内容存在差异，则还会将本地原对象类型备份在同路径下。
   * 如果云端和本地的同名对象类型内容完全一致，则不生成备份。
   * 无论云端和本地的同名云函数/云对象代码是否一致，均会将本地原云函数/云对象备份在同路径下。

   如下图：
   * "objecttype"目录下生成了"test _object.json"、"Post.json"与"objecttype1.json"三个对象类型文件，其中："test _object.json"为从云端新同步下来的对象类型；"Post.json"本地已存在且与云端内容一致，不生成备份；"objecttype1.json"本地已存在但与云端内容存在差异，因此被覆盖更新，同时原"objecttype1.json"备份为"objecttype1.json-*备份时间*.backup"。
   * "cloudfunctions"目录下生成了从云端同步下来的"test-cloud-function"，本地已存在的"id-generator"、"my-cloud-function"与"my-cloud-object"也被覆盖更新，并且均生成了备份文件"xxxx-*备份时间* .backup"。 说明
     >
     > 后续如执行部署或调试，DevEco Studio会自动跳过备份数据。但出于精简包的考虑，建议您在对比代码差异后，及时将无用的备份数据删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/2azErnXMTzmLLCTcSSCYlA/zh-cn_image_0000002179338516.png?HW-CC-KV=V1&HW-CC-Date=20261208T063339Z&HW-CC-Expire=31536000000&HW-CC-Sign=03090A5332EC045FE372381BFEF5D1C21144024BF2B046F1BCB8446DD922A6DE)

