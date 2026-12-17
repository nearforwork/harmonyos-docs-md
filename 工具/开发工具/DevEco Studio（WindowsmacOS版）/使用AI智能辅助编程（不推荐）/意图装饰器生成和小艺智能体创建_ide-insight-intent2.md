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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/ZcFZJ6P-Q0eooxYfareURQ/zh-cn_image_0000002821823203.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AA54B488FC983F0DE59FC2B79CF9873B401D3398C97FFB02FC0CD032EDBF232 "单击放大")
2. 在class头部或内部位置，右键选择**CodeGenie > Insight Intent > Link Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/yXHNn7VtSU-vjTTV03HlTw/zh-cn_image_0000002792863288.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=79C84E595B78077BE3AE638E75BDC3D14C4A801789724BF1BBEED09390FEE9DB "单击放大")
3. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/ug3mvQxoQMicjwO0vFmq6g/zh-cn_image_0000002821823195.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CC300D85FE0F54DE770A71A5AE074CEBC397DB7B0466B56E25554030546FE1B "单击放大")

4. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/5otUU3OVQHydnrUdO1o2fw/zh-cn_image_0000002821823201.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=45D95C20C66EA5673621ED2692FB3F1039B58A3E2DEAB1D60C91B2674EF96C43 "单击放大")

### @InsightIntentPage装饰器

基于组件导航（Navigation）的子页面使用，@Component和struct需成对出现。

1. 在@Component头部\struct结构体内部\选中整个结构体区域，点击**右键 > CodeGenie > Insight Intent > Page Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/dybnOp3rSy-IIhIrpR1JGg/zh-cn_image_0000002821743211.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C0E5AAEE4681CF9B05F30B8E16D9C0278AFFF5EB04488769765079F484A24EB "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/aJM4w-GWQy6tXAsCb4lwRA/zh-cn_image_0000002793023260.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE639A5001C97C54EF901CECCEDB74FFDCC3B0156917F945C19B4982AA413838 "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在@Entry上方插入生成的代码。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/OXDn2kH9Q1uLwytgtl9V2A/zh-cn_image_0000002792863302.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=C59EED4361120AC1CFD371662A5AA1B2E48875AA924D373519B80C2EF299F5E1 "单击放大")

### @InsightIntentFunction装饰器

1. 在类中静态方法区域，右键选择**CodeGenie > Insight Intent > Function Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/xvwwuWyARMOTuQbryUhNhg/zh-cn_image_0000002792863300.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4C6D635331DADE1108354F884226C35FE8A108C9928D695BB6ADD367FB33A25 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/wQWTyOTJTCKUF6IOJQsLmA/zh-cn_image_0000002793023246.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAB688F15604B0C1787EA93EBEA567C5E23A4AC0ECC25E043C6BAB18720E032E "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入@InsightIntentFunction，在class内部插入@InsightIntentFunctionMethod生成内容。开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/ToM4zfPBS1urCrkf8PcX9g/zh-cn_image_0000002821743195.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=D321A669985AB0CE54F622022746B6581D79F4A1BBA248A8FA478DF7DA74084B "单击放大")

### @InsightIntentForm装饰器

1. 基于FormExtensionAbility使用，在继承FormExtensionAbility的class头部或内部，右键选择**CodeGenie > Insight Intent > Form Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/npiTZVpaTBuSiVboIbSE1Q/zh-cn_image_0000002792863290.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=15E9745217A126BA3093FE07FC588ABEF4C8695EB1DB71BDA03EEBAF80E323F1 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/t_AgxfBaQD6wrAaF3zvgAA/zh-cn_image_0000002821743205.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=6EC7749251F9CB7C8C7197E18B3288A7947A75EB4CAA13C2593CF1E96C89E820 "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/495Gsgj_S2mgLc70r9y6nw/zh-cn_image_0000002821743213.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B2A93BA87856889FF556F04827BE1D3174A995E821BDDF6EA14AFDE896E3B81 "单击放大")

### @InsightIntentEntry装饰器

1. 基于InsightIntentEntryExecutor使用，在直接继承InsightIntentEntryExecutor的class头部或内部，右键选择**CodeGenie > Insight Intent > Entry Insight Intent** 。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/apVnwDSRSyi10JDqEduwkg/zh-cn_image_0000002821743197.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC1548BAD181A1BEDEC1271CA455A298041682F4DE6025CDE4DB44A1B59949C0 "单击放大")
2. 意图装饰器自动添加至CodeGenie对话框中，可选择输入或不输入提示词，CodeGenie根据代码上下文分析输出结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/Fqh_K3NhTxuINSMVWFl-Rw/zh-cn_image_0000002793023254.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=E57C1C32F55DB134C064C26A6ECA10A12F3DCC2F9F305BF2B9538EFF889F24E2 "单击放大")

3. 生成结果后，点击对话框中生成代码块右上方的**插入** 按钮，在class上方插入生成的代码，开发者可基于结果微调，实现意图调用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/Vz8bTuRdSuioWerQm5WvkA/zh-cn_image_0000002792863306.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=B22D42F5FAF805EE27CD77E1BFAA5E8E4D40AE3A875DEF9505BB510A43504646 "单击放大")

## 生成意图插件和创建小艺智能体

1. 点击DevEco Studio右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/T5taeOJOQkGQ4hEupiTwfg/zh-cn_image_0000002793023258.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=C252C28165D79C203582B30E998518F45231B81B31E45D1CBFBAB156AB953FE6)图标登录个人账号，再切换至个人所在的团队账号。 说明
   > * 个人账号需要完成实名认证。
   > * 如下企业开发者账号为某团队账号名称，仅供参考。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/91eOIIvLTmm3zwo5YaIFhg/zh-cn_image_0000002821743215.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BA8D5CA22176119939A6673EAA1B73546EC428E6B44E2607301270D98131978)
2. 在意图注解代码块内部任意位置，右键选择**CodeGenie > Add Intent Plugin** ，生成的意图注解插件将注册到小艺智能平台中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/VBK8_6MZSkyXiSpZ4hjjoA/zh-cn_image_0000002821823209.png?HW-CC-KV=V1&HW-CC-Date=20261217T034404Z&HW-CC-Expire=31536000000&HW-CC-Sign=C1BB7E6A75C5DE2D25478B18B431AE44542CEDABB96D4EDFCBBA581E4E3B70AB "单击放大")
3. 在DevEco Studio菜单栏点击**View > Tool Windows > Application Agent**，打开内嵌的小艺智能平台新建智能体和添加插件。

