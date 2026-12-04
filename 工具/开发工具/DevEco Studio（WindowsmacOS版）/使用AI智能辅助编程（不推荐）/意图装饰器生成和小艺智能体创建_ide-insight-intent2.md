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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/cRplwhWRQTyzaDbUDRB0iw/zh-cn_image_0000002821823203.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=7C9CCB34B08B36EFC81620BB552707F4EB96F282167F2B731FB867A9876732BF "点击放大")
2. 在class头部或内部位置，右键选择**CodeGenie > Insight Intent > Link Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/lK9ZQzsYQkeXXtTD8QGNuQ/zh-cn_image_0000002792863288.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=673E7C8B73407C047973CF98F3B546A26C7639D7E653C0F6DEACE198591188B7 "点击放大")
3. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/TVGvOTHJROWPyzDQEZhbBg/zh-cn_image_0000002821823195.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=85D44E3CBDD49BAAC96A253712E89B3F128643433805E42C4BB524025C756C07 "点击放大")

4. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/gS9W4_mCTyCbP32zGTbh2Q/zh-cn_image_0000002821823201.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=266DB1ED9D541F3EB658EE355CF50A6033C0C17A717E9480F3CE055B27FD3949 "点击放大")

### @InsightIntentPage装饰器

基于组件导航（Navigation）的子页面使用，@Component和struct需成对出现。

1. 在@Component头部\struct结构体内部\选中整个结构体区域，点击**右键 > CodeGenie > Insight Intent > Page Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/YWiKS5EhT72tM8YdlLqfjA/zh-cn_image_0000002821743211.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E768AA833CE875791F87911FECFC1C56CA2C6057788A8C3960E7DC96D6861DB "点击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/Or8VArk_QwC6zdIoFLx8vg/zh-cn_image_0000002793023260.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=D763D8A037B725C8D4BC17B8183E3AFD3E6330673200E2893D77292D414BEBAD "点击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在@Entry上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/6zyoK5AcR9OL34waT8UNLw/zh-cn_image_0000002792863302.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=495BC259D3BD595B4596F645B3290F87155C92B798810A03751F2C7664249E11 "点击放大")

### @InsightIntentFunction装饰器

1. 在类中静态方法区域，右键选择**CodeGenie > Insight Intent > Function Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/q6yF6MXXQyWNs_0yI2qAKQ/zh-cn_image_0000002792863300.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=157D364D265D7639D556F5D561AD9E99B724B0CD3BFF30884F7BB3122C5BEF1A "点击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/iiO7g9LgQGCawNiKmQWlTw/zh-cn_image_0000002793023246.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBA40454DA847C7C9BB433612FCC7EF6EA5B2FA90066008C331CEE8C801F91A4 "点击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入@InsightIntentFunction，在class内部插入@InsightIntentFunctionMethod生成内容。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/gRkjGtziQH2-32JzSquxZw/zh-cn_image_0000002821743195.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8EAB32D7B438047BAB2D649313E99FF0DC9B25F8A4A810E6E545821E0BA81DC "点击放大")

### @InsightIntentForm装饰器

1. 基于FormExtensionAbility使用，在继承FormExtensionAbility的class头部或内部，右键选择**CodeGenie > Insight Intent > Form Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/MtJC8w25SOmxdAfdg95Qqg/zh-cn_image_0000002792863290.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=273EB5CA7B6B549EF0C51CFB0E5DE57B5422B9F8236B33E2C7C4B012C5E331C3 "点击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/4rIvPbVhSNSKdiWjBn1vHw/zh-cn_image_0000002821743205.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=C84AE4AC3097FE960432D8BE43B9803D5BB41DC21AEFD1C6AED99AA3C84BD772 "点击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/z64aBTA_RRCPyzpPCvXH6A/zh-cn_image_0000002821743213.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF9388E6BF927C7EF9EED56833981CEB93DEF724312359D0A91DAEEB036DEB0D "点击放大")

### @InsightIntentEntry装饰器

1. 基于InsightIntentEntryExecutor使用，在直接继承InsightIntentEntryExecutor的class头部或内部，右键选择**CodeGenie > Insight Intent > Entry Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/lynIBQY4R6aMH5z4BcNefQ/zh-cn_image_0000002821743197.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE508771CB4695D40BD8D07D4C7F8DEA289F6757770EE0A22EE40989AC10C696 "点击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/Reo0_gskQNGw5_odATxfqw/zh-cn_image_0000002793023254.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=885705821EDD8A1626D8AAD8E0F0CCD1B52ED7094B921511290B47E8E4150F4E "点击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/4fAtkbw6T4a4LbJrlRppZg/zh-cn_image_0000002792863306.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=52C9C8E45F5C771DB75830793710EEC76AEC39C6DE4FB25A94FD1DA4D70CC101 "点击放大")

## 生成意图插件和创建小艺智能体

1. 点击DevEco Studio右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/okG8u9bORjaZV2rfsX_ygQ/zh-cn_image_0000002793023258.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=02CF66AF8FE2E8CF3FE76DC2446AE8C169605CD6345AB1C81E3BD22B3293B34B)图标登录个人账号，再切换至个人所在的团队账号。 说明
   > * 个人账号需要完成实名认证。
   > * 如下企业开发者账号为某团队账号名称，仅供参考。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/ST5VPAToQPW0oBkROUarUQ/zh-cn_image_0000002821743215.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0A8EDF5EBCB0452334E214DC8F2EB41F107ED8AF1D32CB5D2A35994D6E668AD)
2. 在意图注解代码块内部任意位置，右键选择**CodeGenie > Add Intent Plugin** ，生成的意图注解插件将注册到小艺智能平台中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/bFvER-jfT6igiPHPd_xz6w/zh-cn_image_0000002821823209.png?HW-CC-KV=V1&HW-CC-Date=20261128T013704Z&HW-CC-Expire=31536000000&HW-CC-Sign=301DC72EB1B5F448581B5AF81664BC9D25F1A2BB457B0943DE3F629B8C0F5CDB "点击放大")
3. 在DevEco Studio菜单栏点击**View > Tool Windows > Application Agent**，打开内嵌的小艺智能平台新建智能体和添加插件。

