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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/t-5PxlG2Q4qTxXYzH37BdA/zh-cn_image_0000002821823203.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC46B0D40576223DE55A9CDEA86F15B2EBEEA6EEBEB925F308120709EA49ED37 "单击放大")
2. 在class头部或内部位置，右键选择**CodeGenie > Insight Intent > Link Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/O9ZLlIc6T3CaAfjZJZ7I3Q/zh-cn_image_0000002792863288.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=76F1D12E389F1E665CEBC8E60CF93DCCDBB7F4F2A5F88A0647AD0A2413ABC37B "单击放大")
3. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/LJch_vlhSbKacPA4V04F_w/zh-cn_image_0000002821823195.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FFC88C88D3F894E7C2A7D3E1BBC0D0FB10AE43C58B9EA1A507E28020AB78627 "单击放大")

4. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/ul2Mj4JURfmb3yFSb2K1pg/zh-cn_image_0000002821823201.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A30147980BB48E029E28F357A8A99DF7A2CA87FF183F9726E2FE24533E4B4C3 "单击放大")

### @InsightIntentPage装饰器

基于组件导航（Navigation）的子页面使用，@Component和struct需成对出现。

1. 在@Component头部\struct结构体内部\选中整个结构体区域，点击**右键 > CodeGenie > Insight Intent > Page Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/NnET9dxHTX6OH-CqMWfUHA/zh-cn_image_0000002821743211.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=07528954FE24AFEF45EBCB050E2FAD54422E34B6FFC1E9C9633C276D4E64CD00 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/9XEHiykXS5ugf_Jn9IU0SQ/zh-cn_image_0000002793023260.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=507A1DD0F70F88044DEC78E44ED7CE09A1CB7FE4E0C3526AE58B10142C905D06 "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在@Entry上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/u9IfaPzrTxmlFDfE9ga6eQ/zh-cn_image_0000002792863302.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=33C6591B53566029897BA57D56C82611C2038ED10E2617B9636F27B74B53C0D4 "单击放大")

### @InsightIntentFunction装饰器

1. 在类中静态方法区域，右键选择**CodeGenie > Insight Intent > Function Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0c/v3/HEg6jMnHSNawQi1FclMfNQ/zh-cn_image_0000002792863300.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=7F909C8A18B41FA97FF3005F9A15B8BBDAEC29012331AE005F9639F4B2A5F191 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/M3iykRFDRVmSS18jNLOgEA/zh-cn_image_0000002793023246.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=D8A1E61C9CFD4B3272C2F73FB0DACBDD58244835A2B5A09214984E79017D67AC "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入@InsightIntentFunction，在class内部插入@InsightIntentFunctionMethod生成内容。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/tbMgA2KPS-yv5Eq6OrSaKQ/zh-cn_image_0000002821743195.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=6706F974902B21598149772570E2B5086084DC04B0D9D5B5276E479AF1AEB844 "单击放大")

### @InsightIntentForm装饰器

1. 基于FormExtensionAbility使用，在继承FormExtensionAbility的class头部或内部，右键选择**CodeGenie > Insight Intent > Form Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/u58vQsC9QsmpT0P_oUxh_A/zh-cn_image_0000002792863290.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=9E7DD22A0719DBF90EEF1FE70002DC5081F9B987560D1B5C48A4910BA4628756 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/RmHxmDOOQBCSSNMmXD2Zvg/zh-cn_image_0000002821743205.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=475337DB6A4048DD16AB622371C78DDC31414577EFD94B59B87F4C7BA66E8C3A "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/6LY0Vf_bStCvqtpzCg2LJQ/zh-cn_image_0000002821743213.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=513C51D13E4D24DF26E3D9372A6B9C17790D9D7A3609DAA3B993F2D8552525E0 "单击放大")

### @InsightIntentEntry装饰器

1. 基于InsightIntentEntryExecutor使用，在直接继承InsightIntentEntryExecutor的class头部或内部，右键选择**CodeGenie > Insight Intent > Entry Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/Z4_HSMhyTD-JyS9QPOTi6Q/zh-cn_image_0000002821743197.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DD10C41D4982B53ABAB851FF6F437A700F4545F1891AEAAC0BC06FCFDDAAFFA "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/kHO1SAuLTL-KgsPEmbBKrw/zh-cn_image_0000002793023254.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3167517A252D5EFFD66384B6456DAA528F175E40B3036DE729E50442671BEBB "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/u05YWVxxRcepslwhQwjp7A/zh-cn_image_0000002792863306.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8F737B013D3B3B3B94B116748316C9CB5558CDDB2AEEDCD7D0C0434989B9007 "单击放大")

## 生成意图插件和创建小艺智能体

1. 点击DevEco Studio右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/1upZJo0ESjm-NnL6uT4t7Q/zh-cn_image_0000002793023258.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E534A267797806912602B82AED1C40C6EFF807879DDEA754272D11D2D4339469)图标登录个人账号，再切换至个人所在的团队账号。 说明
   > * 个人账号需要完成实名认证。
   > * 如下企业开发者账号为某团队账号名称，仅供参考。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/jljKDPSdRc69Ulz5rfPyFw/zh-cn_image_0000002821743215.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8D8030CA153BA804C56D4653A8A303F68F887F249E41ACB0F5D4462822719B4)
2. 在意图注解代码块内部任意位置，右键选择**CodeGenie > Add Intent Plugin** ，生成的意图注解插件将注册到小艺智能平台中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/YmzvyKETT1ixaFDlwjeKJg/zh-cn_image_0000002821823209.png?HW-CC-KV=V1&HW-CC-Date=20261208T063337Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC7C4C416C39B98D5F0EAB7648F191D35D90BD3B6A9DF882B2A4B87722B0D514 "单击放大")
3. 在DevEco Studio菜单栏点击**View > Tool Windows > Application Agent**，打开内嵌的小艺智能平台新建智能体和添加插件。

