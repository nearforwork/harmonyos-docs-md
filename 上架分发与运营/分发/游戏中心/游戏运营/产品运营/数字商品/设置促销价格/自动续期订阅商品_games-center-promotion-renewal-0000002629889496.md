# 自动续期订阅商品

在HarmonyOS应用数字商品服务中，针对自动续期订阅商品，支持您设置三种订阅优惠类型：新用户促销、自定义人群促销、退订挽留促销。

**新用户促销：**用户未享受过同一订阅组的新用户促销价时可享受，由您在商品管理后台设置促销价格，平台自动判断是否满足条件。

新用户促销规则：

A. 用户对每个订阅组至多享受一次新用户促销，如果一个订阅组里的多个商品均配置了新用户促销价格，在用户尝试切换该订阅组的其他商品时，用户只能享受在该订阅组第一次遇到的新用户促销。

B. 新用户促销享受的触发方式是新订阅、恢复订阅、切换订阅三种场景，无论是新发起的订阅、恢复订阅、切换订阅，均遵从"用户对每个订阅组至多享受一次新用户促销"的原则，只要用户没有享受过该订阅组的新用户促销，就可以享受该促销价。

**自定义人群促销：**
> 注意
>
> 请提前在商品管理系统中针对商品设置自定义人群促销价格，由您自行根据用户画像判断用户是否满足促销优惠条件。在发起购买前，通过调用查询商品信息接口，获取[promotionalOffers](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/iap-iap)，查询该商品的优惠活动信息；在最终发起购买时，通过将优惠活动信息（[promotionalOfferId](https://developer.huawei.com/consumer/cn/doc/doccenter-references/api/iap-iap)）传递到华为IAP Kit，最终将优惠活动信息展示给用户。

自定义人群促销规则：

A. 每个订阅商品最多可设置10个有效的自定义促销价格（与设置的优惠标识一一对应），由您自行决定每一位用户可使用的次数。

B. 当用户同时符合自定义人群促销和新用户促销的资格时，自定义人群促销的优先级高于新用户促销。

C. 当用户历史上享受过自定义人群促销，仍具备享受新用户促销的资格。

**退订挽留促销：**您可以指定优惠持续时间、促销价格类型（免费试用、按周期扣费等）和多次享受挽留促销的间隔期（从优惠结束时间起算），可用于挽留即将取消订阅的用户，当用户在订阅管理界面取消订阅且满足挽留促销条件时，系统会弹出挽留弹框提示，用户可以选择享受挽留促销并继续订阅或者仍要取消订阅。当用户选择享受挽留促销则保持订阅关系，下次续期时享受挽留促销价。

退订挽留促销规则：

A. 用户订阅该商品并生效中。

B. 用户的当期订阅以商品正价（非促销价）续期。

C. 用户在过去特定时段未享受过同一订阅商品的挽留促销优惠（支持开发者选择优惠间隔周期）；同一优惠价间隔周期内只能享受一次挽留促销优惠。

D. 用户选择享受优惠功能，是在原有的同一订阅关系、同一个订阅ID上产生订阅关系。当用户选择以优惠价格享受优惠后，您根据原有的订阅ID发放权益。

**设置活动类型说明：**

**免费试用：**设置一个免费时间段，让用户在购买初期免费享受一段时间的商品服务，到期后按原订阅价格和续费周期续订。

免费试用的优惠持续时间可以设置为：3天、1周、2周、1个月、2个月、3个月、6个月或1年。

**按周期扣费：**用户在特定时限内的每个续费周期享有折扣价，到期后按原订阅价格和续费周期续订。

可供选择的优惠持续时间：

订阅续期周期为1周，可选：1至12 周。

订阅续期周期为1个月，可选：1至12 个月。

订阅续期周期为2个月，可选：2、4、6、8、10或12个月。

订阅续期周期为3个月，可选：3、6、9或12个月。

订阅续期周期为6个月，可选：6或12个月。

订阅续期周期为1年，可选：1年。

订阅续期周期为30天，可选：30天*1~12。

订阅续期周期为31天，可选：31天*1~12。

**提前支付：**用户一次性支付未来一段优惠期的折扣价格，到期后按原订阅价格和续费周期续订。

优惠持续时间可以设置为：3天、1周、2周、1个月、2个月、3个月、6个月或1年。

## 新用户促销/自定义人群促销

1. 登录HarmonyOS 开发者中心，选择"应用管理"。
2. 在应用列表中，点击需要设置促销价格的应用。
3. 在左侧导航栏中，选择"产品运营 > 商品管理"。
4. 在商品列表中，点击待设置订阅优惠的自动续期订阅商品对应"操作"列的"编辑"。
5. 在商品编辑页面，选择"查看编辑"选项。
6. 在商品价格页面，点击"设置订阅优惠"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/4kDSnL9RSIKTzkZ8dmXEvQ/zh-cn_image_0000002735804516.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=081FAD3C85772982DE7971AECD106CDECBFCC06628C6690A67A04B6E58F59077)

7. 当弹出"设置订阅优惠"下拉框时，您可以根据业务场景需求，选择"新用户促销"或"自定义人群促销"产品能力。

   * 当您选择"新用户促销"时，请继续点击"设置订阅优惠"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/n4Mdxr2gSbmDTJYNIKsoAw/zh-cn_image_0000002735964388.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=424C29A75A8D829912A28939E58DD6735C18BBCCA9E5708959697DD29B5370B9)

     继续设置促销活动、名称和开始/结束时间，完成后请点击"下一步"即可。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/t2ojNXTIRv6Gr8LLiE1ldg/zh-cn_image_0000002412706745.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FF82E4FA0BE6FC79ED4C0FCCC8150F12A90917565A947CD23B52E6D5162D556 "单击放大")


   * 当您选择"自定义人群促销"时，请点击"设置订阅优惠"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/WBo8JsuqRXmE_G3-mZpAmg/zh-cn_image_0000002765483861.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=7724ECDC6465E44EEAAFBD0AF08621AE6ED24109CF3CFF5C10CD4C5F2B8FCA75)

     > 说明
     > * 面向新的、现有的或之前的订阅者设置优惠标识，每个订阅可以最多设置10个有效优惠标识符，由您决定每一位顾客可兑换的优惠数量。
     > * 优惠标识符的有效期取决于您设置的活动结束日期。
     > * 当用户同时符合自定义优惠促销和新用户促销时，自定义优惠促销的优先级高于新用户促销。
     > * 当用户历史上享受过自定义优惠促销，仍具备享受新用户促销的资格。但新用户促销仅可享受一次。
     > * 创建自定义优惠促销后，您可以在发起购买前，查询该商品的优惠信息，在最终发起购买时，将优惠信息传递到华为IAP，最终将优惠活动信息展示给用户。

     继续设置促销活动名称、促销优惠标识符以及开始/结束时间，完成后请点击"下一步"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/6J4UJLDSQ1G5Knk4zWsuHA/zh-cn_image_0000002412587457.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=516F8DD740B7F38BCA18910D0B136D223C0B0D5A322532B8EE31AAF205010C01 "单击放大")
     > 说明
     > * 优惠促销标识符用于区分不同优惠促销，当前商品下唯一，最大长度64个字符，需满足[0-9a-zA-Z]。
     > * 除了通过在HarmonyOS 开发者中心创建自定义人群促销活动，您还可以通过接口[创建商品促销信息](https://developer.huawei.com/consumer/cn/doc/app/agc-help-pms-api-addpromotion-0000002779728339)。
8. 设置参与促销活动的国家/地区，设置完成后点击"下一步"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/zcAtHKI2SAOoecQokIdELA/zh-cn_image_0000002379028200.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=797EC2AB28E63DF410602BBD7CD3C1F997112EDD7454D3DE36DD80571B6B34A0 "单击放大")

9. 设置活动类型：
   * 免费试用：需设置试用的期限。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/07ywAm5jRr2Psm_QUECx_Q/zh-cn_image_0000002412707653.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6CAE2AC3E4239DDB704226BC391FF592B9516C6BC21154B7B44B7255594F9D3 "单击放大")
   * 按周期扣费：需设置优惠续费周期以及促销优惠价，且促销优惠价必须低于原价。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/d2JeIIR3TKqB53yxFE4j0A/zh-cn_image_0000002187114412.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA2E365075E6E91437F1072B73D6FC14A019E68371F600335D19656F0C4554B1 "单击放大")

   * 提前支付：需设置优惠持续时间以及促销优惠价，且促销优惠价必须低于原价。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/w4k47lE3QaS6khYLkYUo1A/zh-cn_image_0000002222635493.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9022F53F3EAC861E689548FCD099B96602B425951CAFD283614365340404249 "单击放大")
10. 若选择"免费试用"，设置完成后点击"完成"即可。若选择"按周期扣费"或"提前支付"，设置完成后点击"下一步"，可对所有区域的价格进行确认或修改，确认后点击"完成"。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/6oet0f7DRQGlWcz0sknrkQ/zh-cn_image_0000002164188513.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=141651480D467203C9C80D9BB24A34CF4707A046F5C027F3DD85ACE97D72570A "单击放大") 说明
    >
    > 如果您需要调整某个国家/地区商品的用户支付促销价，可单独进行修改。
    >
    > 免费试用：用户可以在特定时限内免费体验您的订阅，到期后按原订阅价格和续费周期续订。
    >
    > 按周期扣费：用户在特定时限的每个结算周期享有折扣价，到期后按原订阅价格和续费周期续订。
    >
    > 提前支付：用户一次性支付未来一段优惠期的折扣价格，到期后按原订阅价格和续费周期续订。

## 退订挽留促销

当前商品价格-设置订阅优惠中新增"退订挽留促销优惠"活动，并支持开发者针对订阅退订人群进行挽留，在订阅退订弹窗中提供挽留营销能力。
> 注意
>
> **仅支持自动续期订阅商品使用退订挽留促销优惠功能。**

1、登录HarmonyOS 开发者中心，选择"应用管理"。

2、在应用列表中点击需要设置促销价格的应用。

3、在"运营"页签下的左侧导航栏中，选择"产品运营 > 商品管理"。

4、在商品列表中，点击待设置订阅优惠的自动续期订阅商品对应"操作"列的"编辑"。

5、 在商品编辑页面，选择"查看编辑"选项。

6、在商品价格页面，点击"设置订阅优惠"。

7、当弹出"设置订阅优惠"下拉框时，您可以根据业务场景需求，选择"新用户促销"、"自定义人群促销"或"退订挽留促销"产品能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/FE6LwoGSQNKxS_b-9du6dg/zh-cn_image_0000002321379665.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=A739B8E61F87F0B2D0044E5A58151357418349A8895F7B83C24B102FE147AD2D)

8、如果您选择"退订挽留促销"的时候，则会进入以下弹窗，请点击"设置订阅优惠"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/yBVtTOVuTd-29NbfABzvaQ/zh-cn_image_0000002286820198.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=42EB83FD9CB265D8ED36798FBC9ABC575EF8E0F7F497737734474BD7BC34F69D)
> 注意
>
> 退订用户需满足如下条件：
>
> （1）用户订阅该商品并生效中。
>
> （2）用户的当期订阅以商品正价（非促销价）续期。
>
> （3）用户在过去特定时段未享受过同一订阅商品的挽留促销优惠（支持开发者选择周期）。
>
> （4）同一优惠价间隔周期内只能享受一次挽留促销优惠。
>
> （5）用户选择享受优惠功能，是在原有的同一订阅关系、同一个订阅ID上产生订阅关系。当用户选择以优惠价格享受优惠后，开发者根据原有的订阅ID发放权益。

9、点击"设置订阅优惠"按钮，设置促销活动名称、两次优惠价的间隔时间、促销价活动开始/结束时间、参与促销活动的国家/地区、促销活动类型、促销价格，完成后请点击"下一步"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/54f-Hr_WSVqPB2NaU1mnzw/zh-cn_image_0000002286763478.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=EBA2CD6C4319026298F5D08A7171F7DD51EA8C06CC24301205AE8B4604BAD66D)
> 说明
>
> 两次优惠价的间隔时间：退订挽留优惠价的间隔时间从用户优惠价结束时间起算，以查询返回的到期时间为准。可以选择0-12个月的任意值。如选择0，表示无间隔周期，用户退订时即展示该优惠；时间选项支持选择0-12个月的任意值，不受商品续期周期影响。
> 注意
>
> 1、未享受过退订挽留优惠的用户，无间隔期。
>
> 2、间隔时间从用户优惠价结束时间起算，以查询返回的到期时间为准，开发者需要处理续期通知，详细请参考开发者文档指南。

10、设置完成后，如您需要管理退订挽留，在活动列表页，可以查看和编辑"退订挽留间隔时间"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/T877LYEuTZO_tghsMLpMUw/zh-cn_image_0000002321252745.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=A36722F4F5B1E6E8041D57E804F4FFF86F9AB9A09C03E13851693CFCD42C04E7)

## 配置挽留消息

支持开发者自定义挽留消息标题及挽留消息正文，在订阅退订弹窗中展示您配置的挽留营销信息。
> 注意
>
> 如需开通此功能，请联系行业运营或商务。

1、选择"商品管理>订阅功能设置"。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/MVGXNYD2S1C4f_qZrppeow/zh-cn_image_0000002623665467.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA55BE50FB30EA3D168A80707A5B2E81D22BFE5B32FBB263B4197311EA0C3E62)

2、点击"添加挽留消息"填写您的挽留消息详情。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/ye7daKZ3Q8OYF6pRwHzKIw/zh-cn_image_0000002623505625.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=A8598C9F072CEFF967C3CFCECCA4375DA6E954988BC03C24847301850CC0D8B7)

3、返回"商品管理"，选择您要配置挽留消息的商品，选择"编辑"，在页面底部选择退订挽留消息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/l7oDLOOYS3OPqE16w3NFSA/zh-cn_image_0000002593066102.png?HW-CC-KV=V1&HW-CC-Date=20261224T140030Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BC28D0F9F8608D5D22339BF17D774215E81C3A1806C9C67D5FE2C2559DAFA50)

4、提交审核。

