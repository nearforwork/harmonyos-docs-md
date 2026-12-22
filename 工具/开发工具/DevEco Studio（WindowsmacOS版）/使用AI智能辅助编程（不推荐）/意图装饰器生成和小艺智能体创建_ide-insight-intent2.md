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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/sMC8JXg6S26BeS-qTJ_UVA/zh-cn_image_0000002838710851.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=22A8EC2C46BC2ECD21B84FE4FB4217B265D75B231BB2934C7889BF521E9502BD "单击放大")
2. 在class头部或内部位置，右键选择**CodeGenie > Insight Intent > Link Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/iUunpBXmQv6WfxzbN_C9nA/zh-cn_image_0000002838710837.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A959FCB259FA29698230685F2B221BCACA306155DC6FEFB8EF0142A690A691C "单击放大")
3. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/Jkv-SfOvR0iyVEi8L6rxbQ/zh-cn_image_0000002810430908.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=0774ECEB252629699E9D733F55A25FECC91767516DCB4E130997702906FB9D7C "单击放大")

4. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/k5dMK9rDTgGcrdifa-wIrw/zh-cn_image_0000002838590839.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=12F72FD251DABD9E121AE3102C2DDEBB1EE876D3B317AA8604ED3D30A3134205 "单击放大")

### @InsightIntentPage装饰器

基于组件导航（Navigation）的子页面使用，@Component和struct需成对出现。

1. 在@Component头部\struct结构体内部\选中整个结构体区域，点击**右键 > CodeGenie > Insight Intent > Page Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/p32-kKEJQwSeCb6nhyK5jA/zh-cn_image_0000002810590906.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=90738DBC84DEF993475C4AE820142A06576BD41771865450E1E8E588E6C71340 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/69DpKkD3QhWiT8B6WD7lGg/zh-cn_image_0000002810430936.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=05A739D480FF373412F0D8F54BEE26F1F5213D9C74908AE377729DC16E5C309F "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在@Entry上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/gwJ43XCXTX-dz7ElS88Utg/zh-cn_image_0000002838710835.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EF9E0A840DB7520796808BB948C164EB19EB5F52C5B9C0F0776DBEE2C4115EB "单击放大")

### @InsightIntentFunction装饰器

1. 在类中静态方法区域，右键选择**CodeGenie > Insight Intent > Function Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/ANDE6T1DQ1-fPKvIqXlXRw/zh-cn_image_0000002810590910.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1AC77BBCC270BFA76E1E135707CD9A7834B376F08B49BAE3B87E9056F188E14 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/TK551dTWQ9Kyw-JJ0tQGHA/zh-cn_image_0000002810430924.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=615F47D992C2D9E5BFF316F755FA48A2F692813D8D23F1709659BC5CBB0442A1 "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入@InsightIntentFunction，在class内部插入@InsightIntentFunctionMethod生成内容。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/bZC9_SnARlq75V0WtD0dJA/zh-cn_image_0000002838590849.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=79B8958D50F3382B52775C2D276F5168F58AB4C619D25490ED96ADE4FAE98CB5 "单击放大")

### @InsightIntentForm装饰器

1. 基于FormExtensionAbility使用，在继承FormExtensionAbility的class头部或内部，右键选择**CodeGenie > Insight Intent > Form Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/VbBKiTdaRuyVawspgK7ezA/zh-cn_image_0000002838710869.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=5456FFFC3B18C832FA9A31DA8B8B10C69BD07CC7F378BE604A487C210ADD9830 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/05/v3/yRv9RvA9RcO3nz05WszKGA/zh-cn_image_0000002838710839.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=9157B2B9B998C1C0E79B612AABD21E6E1D8DDA34AE29296972632DB6716F76A8 "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/j02McGKPTi66BhVBsFyP_g/zh-cn_image_0000002810590922.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=A48DE50E1CA9FE39E3537AC73E29B4369FD5C05D013BEE99027A6A24FEC921EE "单击放大")

### @InsightIntentEntry装饰器

1. 基于InsightIntentEntryExecutor使用，在直接继承InsightIntentEntryExecutor的class头部或内部，右键选择**CodeGenie > Insight Intent > Entry Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/ke8UBAJfSJCOtj275-eWuA/zh-cn_image_0000002810430934.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C04734A798889D55D53B3AD3C9EEFB9472FCE96735DD6959317CF8F475D9A77 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/hqit7XzDTciQTnHsn51s_A/zh-cn_image_0000002810590914.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C5BCABFEBCDEAF6753F40AD25DC2071C987BA04EFD3557D6733CBE5A2B4DA9A "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/SO22fbOQSU2Q74MIbQFtpQ/zh-cn_image_0000002838590845.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=973A6BEA8D6139C11014EF39D6AA282B35FF3F4DDBC2D48E587380DB43A387BB "单击放大")

## 生成意图插件和创建小艺智能体

1. 点击DevEco Studio右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/al7Y2zH9QPG7AHoRojYG6A/zh-cn_image_0000002810590908.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=567E72B5ED543F1CD0DA7B3AB2C6E85E59B2B10F58DD87D99D0EDD543EB50250)图标登录个人账号，再切换至个人所在的团队账号。 说明
   > * 个人账号需要完成实名认证。
   > * 如下企业开发者账号为某团队账号名称，仅供参考。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/eWci2y7yRxSz19-72uDzHA/zh-cn_image_0000002838590829.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6A1A6EA595A21B7B067BC0788427F795ADD6CFE9D060CD4696CED3CBEBFE18C)
2. 在意图注解代码块内部任意位置，右键选择**CodeGenie > Add Intent Plugin** ，生成的意图注解插件将注册到小艺智能平台中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/93/v3/o5AvdtXnQiKmFLuDzqHUhg/zh-cn_image_0000002810430942.png?HW-CC-KV=V1&HW-CC-Date=20261219T031104Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F23CBA83D4DDB9CAAF8F66498942970A2BB8F981ED42C9BBE44F6C730AF2D7F "单击放大")
3. 在DevEco Studio菜单栏点击**View > Tool Windows > Application Agent**，打开内嵌的小艺智能平台新建智能体和添加插件。

