# 意图装饰器生成和小艺智能体创建

通过装饰类或方法可以将应用的功能定义为"意图"，然后将应用功能以"意图"形式集成至系统入口。用户通过系统入口（如语音助手、智能推荐卡片）触发意图执行，即可便捷使用应用提供的功能。

从DevEco Studio 6.0.0 Beta2开始，CodeGenie新增通过装饰器开发意图的功能，支持生成五类意图装饰器。同时，DevEco Studio新增Application Agent入口，通过该入口可完成意图插件注册、智能体创建等，提升开发效率。

## 使用约束

* 使用API 20及以上版本。
* 仅支持使用团队账号登录时，添加意图插件。
* 应用在AGC已注册，具体可参考[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506#section1772711713288)。
* 生成意图装饰器时使用HarmonyOS Ask智能体。

## 意图装饰器分类

CodeGenie提供了几类意图装饰器，开发者可根据业务场景进行选择，具体请参考[意图装饰器定义](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-app-ability-insightintentdecorator)：

* @InsightIntentLink装饰器：在class头部或内部位置唤起意图装饰器，在class上方插入生成的代码。
* @InsightIntentPage装饰器：在@Component头部/struct结构体内部/选中整个结构体区域唤起意图装饰器，在@Entry上方插入生成的代码。
* @InsightIntentFunction装饰器：在类中静态方法区域唤起意图装饰器，在class上方插入@InsightIntentFunction，在class内部插入@InsightIntentFunctionMethod生成内容。
* @InsightIntentForm装饰器：在继承FormExtensionAbility的class头部或内部唤起意图装饰器，在class上方插入生成的代码。
* @InsightIntentEntry装饰器：在直接继承InsightIntentEntryExecutor的class头部或内部唤起意图装饰器，在class上方插入生成的代码。

### @InsightIntentLink装饰器

1. 打开module.json5文件，配置**abilities > skills > uris** 字段。uri格式要求请参考[应用链接说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-uri-config)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/BsKDP73QSZ69lPlKanyvoQ/zh-cn_image_0000002821823203.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEFA0E1704536FB1029FFB3615BEFA1B92A4DF076A0BA78B4FA1C3C4EE5460D0 "单击放大")
2. 在class头部或内部位置，右键选择**CodeGenie > Insight Intent > Link Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/DMyaZHh_S5uO0JcQ0A5cCA/zh-cn_image_0000002792863288.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=033DA8EDC00FEBEC1505A5EBE94234152F3240BCB69A7CAB2990067B424ABA50 "单击放大")
3. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/LseIC1e8SdmPpHSiCIN4fQ/zh-cn_image_0000002821823195.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B7C53607A30A5F4C7030FE6FA809F7CD34295599FED7973A248946088CF85AD "单击放大")

4. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/MRPB96NRTguXN_iHJEkIgw/zh-cn_image_0000002821823201.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=237A0E831FD4B2FB0BFE70D821548DFC5D764AABDA4CF5D255E86021D7C720D5 "单击放大")

### @InsightIntentPage装饰器

基于组件导航（Navigation）的子页面使用，@Component和struct需成对出现。

1. 在@Component头部\struct结构体内部\选中整个结构体区域，点击**右键 > CodeGenie > Insight Intent > Page Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/nMCPNrAnT3e537tskKDqqQ/zh-cn_image_0000002821743211.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=50B096B0E7145FABC45FBBBBD4465F06E207EFDEAD4176C57306DE0B032736F4 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/-if_M1kBQOKTLoRuQoRNkQ/zh-cn_image_0000002793023260.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=531CE2DA9F5423C7A34EE86F7E42E7F91834BD83DACAAA88DF30154496D6A65D "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在@Entry上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/q7Tz5j0kT-CVaRz9uUdzXA/zh-cn_image_0000002792863302.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B8761522B4CECDCFB85CECDF20F3F1911911FFD5600E3FE4DADF9F91CCFD864 "单击放大")

### @InsightIntentFunction装饰器

1. 在类中静态方法区域，右键选择**CodeGenie > Insight Intent > Function Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/ZZkQc7d2T0iT9rN14dMirA/zh-cn_image_0000002792863300.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=4E6391B57CBD93E354AA3BE3B87AA253F863E3FCB7076633744FBEECB8846FFA "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/di-OmjMNRw-7lH0nnrKN_A/zh-cn_image_0000002793023246.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=96A1A46C8AD0C9758DC4A1E796BB15891456CC53CA3638388905C2D1F7E9C9BF "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入@InsightIntentFunction，在class内部插入@InsightIntentFunctionMethod生成内容。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/G42rJuUGR2aYJdtYTyNvxg/zh-cn_image_0000002821743195.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=211C8E6A7D58A5036FE222B0B1E283A89D2FDB04A0211BBFE40D498C4C660D8E "单击放大")

### @InsightIntentForm装饰器

1. 基于FormExtensionAbility使用，在继承FormExtensionAbility的class头部或内部，右键选择**CodeGenie > Insight Intent > Form Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/0DBYBge0Qo69GFXDHrZpFQ/zh-cn_image_0000002792863290.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=C9C851D55E45195529A09B3FC16855BB9573089547929001E4B86445C32497EB "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/JOZN8jFPSKigk4IU8pvgKA/zh-cn_image_0000002821743205.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=F965032F69A757429835F81D2B7E7E3EABA545BE78FB2C1EEADA97978F6EB29F "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/so9W9XQgT5OYPh-II2fP3A/zh-cn_image_0000002821743213.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F1320A321AB47EFB9EBE0CE9819F329AF9170A043B269339300690B05C4E85A "单击放大")

### @InsightIntentEntry装饰器

1. 基于InsightIntentEntryExecutor使用，在直接继承InsightIntentEntryExecutor的class头部或内部，右键选择**CodeGenie > Insight Intent > Entry Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/vOBzTGm8T825_QVJ1ZUSyA/zh-cn_image_0000002821743197.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=0254D1D6D6672436DA68BE77776545CE00CAF4A1F564D04A8C2BAB7B69F3968B "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/rIaWiNeARtuxvVOer-myOA/zh-cn_image_0000002793023254.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D682648DE257E046C4EE7635283246CC3131C4B758CB44ED9959E3EEBFA7444 "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/7nu0BNeETy6blRejrQbZrQ/zh-cn_image_0000002792863306.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=99C5EEAE26A4E147162EA47C42884EF583B1EDA388B15032A578DDBC9592CB22 "单击放大")

## 生成意图插件和创建小艺智能体

1. 点击DevEco Studio右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/zgL44kPLRIOxKIOCzqru-Q/zh-cn_image_0000002793023258.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=33BEED71DBCB7BCCB4F4CA4ED85F1AB8A4EE9CC80869D30503CF05FFCE24E0B3)图标登录个人账号，再切换至个人所在的团队账号。 说明
   > * 个人账号需要完成实名认证。
   > * 如下企业开发者账号为某团队账号名称，仅供参考。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/mFUFwjFMSE26CBhViGgDBg/zh-cn_image_0000002821743215.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=36273FF6465FA8EB3F6B8091B52CACCFAF79B727C4D4720512C9C36C2EB6BF61)
2. 在意图注解代码块内部任意位置，右键选择**CodeGenie > Add Intent Plugin** ，生成的意图注解插件将注册到小艺智能平台中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/P3iVKMWWSr-0QMI7r3Ktiw/zh-cn_image_0000002821823209.png?HW-CC-KV=V1&HW-CC-Date=20261209T070901Z&HW-CC-Expire=31536000000&HW-CC-Sign=5716FF259D55976C9B42024F56FF7E9EF1A8CC756CD425D9F9B89C4C5773DF67 "单击放大")
3. 在DevEco Studio菜单栏点击**View > Tool Windows > Application Agent**，打开内嵌的小艺智能平台新建智能体和添加插件。

