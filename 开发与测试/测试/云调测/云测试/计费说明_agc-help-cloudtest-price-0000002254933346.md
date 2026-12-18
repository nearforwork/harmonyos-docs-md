# 计费说明

## 计费方式说明

自2022年5月23日起，云测试服务采用"赠送时长+套餐余额+按量付费"的方式进行结算。下表列举了云测试服务的计费方式，您可根据实际需求进行选择。

|计费方式|说明|
|:----------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|赠送时长|当您成功注册华为开发者账号并完成实名认证后，系统会在每日零点为您提供一定量的赠送时长，当日有效，您团队账号下的所有项目均可共用该赠送时长。赠送时长仅适用于优惠机型，可享受赠送时长的机型会在其图标下方展示"优惠"标识。 关于云测试服务的赠送时长额度，请参见[套餐价格](#section922853442512)。|
|[付费套餐](#section1973751217156)|您可以为某个项目购买云测试服务付费套餐，套餐包在套餐配额内为您提供了更加优惠的价格。套餐包的时长可用来支付非优惠机型的测试，或支付优惠机型在赠送时长用尽后的继续测试。 套餐包的时长仅支持本项目下使用，您账号中的其他项目不能共享本项目套餐包的套餐余额。 关于云测试服务的付费套餐，请参见[套餐价格](#section922853442512)。 > 注意 > 如果您的账户已经欠费，且预计消耗的套餐时长超过剩余的套餐时长时，即使存在套餐时长，套餐时长将不可用。|
|[按量付费](#section14462147149)|您可以将云测试服务升级到付费档，以启用按量付费。启用按量付费后，当您使用优惠机型测试但赠送时长和套餐余额都用尽时，或您使用非优惠机型且套餐余额用尽时，可以继续进行测试，并根据实际使用时长从您的账户余额中扣除相应费用。 若您的账户已欠费，则不能以按量付费方式继续测试，您可为账户[充值](https://developer.huawei.com/consumer/cn/doc/app/agc-help-topup-0000002277191065)。 关于云测试服务的按量付费价格，请参见[套餐价格](#section922853442512)。 > 注意 > * 升级到按量付费后，如果您的账户内有优惠券，每月将优先使用优惠券抵扣费用。费用超出优惠券金额时，则需要您付费使用。如需查看账户内的优惠券详情，请参见[管理优惠券](https://developer.huawei.com/consumer/cn/doc/app/agc-help-coupon-0000002242112062)。 > * 您超额使用的费用将自动从您的账户余额中扣除，请保证您的账户余额充足。为防止您的账户余额不足而导致扣款失败，您可以[设置账户余额不足提醒](https://developer.huawei.com/consumer/cn/doc/app/agc-help-set-balance-notify-0000002247531780)。|

## 计费优先级说明

系统按照"赠送时长＞付费套餐余额＞按量付费"的优先顺序计费：

* 如果您提交测试申请的测试设备为优惠机型，系统将优先选择赠送时长进行支付；当您的赠送时长用尽后，系统会使用套餐余额支付；套餐余额用尽后，系统将使用按量付费方式支付。
* 如果您提交测试申请的测试设备为非优惠机型，系统将直接使用套餐余额支付；当套餐余额用尽后，系统将使用按量付费的方式支付。

使用场景举例：

* 假设当前团队账号赠送时长余额为50分钟，付费套餐余额为150分钟：
  * 您选择的10台设备为优惠机型，每台测试时长设置为15分钟。则本次测试预计消耗赠送时长10*15=150分钟。赠送时长余额用尽后，优惠机型剩余的100分钟将消耗套餐余额。本次测试的实际消耗时长=赠送时长50分钟+套餐余额100分钟。
  * 您选择的10台设备中有2台优惠机型，每台测试时长设置为15分钟。则本次测试预计消耗赠送时长2*15=30分钟，消耗套餐余额8*15=120分钟。本次测试的实际消耗时长=赠送时长30分钟+套餐余额120分钟。
  * 您选择的10台设备都是非优惠机型，每台测试时长设置为15分钟，则本次测试不消耗赠送时长，将消耗套餐余额10*15=150分钟。本次测试的实际消耗时长=套餐余额150分钟。
* 假设当前团队账号赠送时长余额为50分钟，付费套餐余额为50分钟，已开通按量付费：
  * 您选择的10台设备为优惠机型，每台测试时长设置为15分钟。则本次测试预计消耗赠送时长10*15=150分钟。赠送时长用尽后，优惠机型剩余的100分钟将优先消耗套餐余额，套餐余额用尽后，使用按量付费方式继续完成测试。本次测试的实际消耗时长=赠送时长50分钟+套餐余额50分钟+按量付费50分钟。
  * 您选择的10台设备中有2台优惠机型，每台测试时长设置为15分钟。则本次测试预计消耗赠送时长2*15=30分钟，消耗套餐余额8*15=120分钟。套餐余额用尽后，非优惠机型剩余的70分钟将使用按量付费方式继续完成测试。本次测试的实际消耗时长=赠送时长30分钟+套餐余额50分钟+按量付费70分钟。
  * 您选择的10台设备都是非优惠机型，每台测试时长设置为15分钟，则本次测试不消耗赠送时长，将消耗套餐余额10*15=150分钟。套餐余额用尽后，使用按量付费方式继续完成测试。本次测试的实际消耗时长=套餐余额50分钟+按量付费100分钟。

## 套餐价格

|计费方式|配额|有效期|价格（CNY）|说明|
|:---|:------|:-------------|:------|:------------------------|
|赠送时长|600分钟/天|24小时（每天零点自动发放）|0|当您同时使用多台设备进行测试时，时长额度累加计算。|
|付费套餐|600分钟|1年|480|付费套餐目前仅支持中国大陆区域购买。|
|付费套餐|6000分钟|1年|3600|付费套餐目前仅支持中国大陆区域购买。|
|按量付费|-|-|1元/分钟|按实际使用量收费|

## 购买流程

目前，HarmonyOS 5及以上系统版本的机型均为优惠机型。在测试过程中，系统将优先扣除当日赠送时长。当日赠送时长用尽后，将自动切换为扣除套餐包时长或按量付费支付。

### 订购付费套餐包

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"应用管理"页面。
2. 在左上角的应用列表中点击"切换至项目"，选择需要订购付费套餐的项目。
3. 在左侧导航栏选择"质量和运维 > 云测试"，点击云测试服务页面右上角的"购买套餐包"。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/_NVxDxzUTUiMfcxZJX9-CA/zh-cn_image_0000002789636700.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A53AD1E6A315C920988183B0FAF5F50931B86F74A19CB975A4B5FB25F818D4C "单击放大")

4. 在弹出的"购买"窗口中，"售卖方式"选择"一次性资源包"，并选择所需规格、套餐配额和有效期，配置"购买数量"后，点击"购买"。 说明
   > * 实际套餐配额以页面展示为准。
   > * 购买的套餐包，只能在当前项目下使用，其他项目无法使用该套餐包。
   > * 如您尚未维护账户付费信息，系统会提示您，请您根据提示前往联盟付费服务处完善付费信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/s1VaOYxZSZKb-t0Ebq7b8A/zh-cn_image_0000002818955981.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5191B281CB0925384F83D72BD77D51458FCC6137C1CA93878A78B9D913EC0FD)
5. 在服务支付页面中，您可以选择"账户余额支付"，或第三方支付方式，有优惠券时，可选择[使用优惠券](https://developer.huawei.com/consumer/cn/doc/app/agc-help-coupon-0000002242112062#section1565242035812)，确认金额后点击"确认并支付"。 说明
   > * 账户余额不足时，请您尽快[充值](https://developer.huawei.com/consumer/cn/doc/app/agc-help-topup-0000002277191065)。
   >
   >
   > * 如您尚未签署华为付费服务协议或签署的协议非最新版本，请您阅读并勾选服务支付页面底部的选框，完成协议签署后才能订购付费服务。
   > * 购买的一次性资源包支持退订，详情请参见[申请退款](#section09801652524)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/58zQ5tFLTfeylHMn2gqzgA/zh-cn_image_0000002818836077.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=737AF6210DAB28EEAD92B7F54325951C8D94B744CA7D9F35351D2B4368BF926B)
6. 如您当前因余额不足或其他原因无法立即支付，可以点击"稍后支付"。后续可进入"订单管理"页面选择该订单完成支付，具体详情请参见[管理订单](https://developer.huawei.com/consumer/cn/doc/app/agc-help-order-0000002277191077)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/t-AVhVSVSvaMMlGDUSk1uA/zh-cn_image_0000002789796610.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=50B6ABB525CD7E3853133D40D8DBBAFA07E9FE2BEFB0524C87730BC188061A57)

   您也可以在云测试服务页面右上角点击"订单查看"，进入"订单管理"页面完成支付。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/7V6qiXLHSz2hHcT69xeTPA/zh-cn_image_0000002818956015.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8D8BB3A82F860F65DE9A09FBF29674D1948CD45DFF3D2C5FA2ED3E9B0B2524B "单击放大")
7. 支付完成后您即可使用套餐内的配额，如需查看项目配额，请点击"开发者管理 > ID、证书和Profile > APP ID > 项目配额"查看配额。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/ZqVsfz8CTsyR8LunXGFtrQ/zh-cn_image_0000002818836067.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=19DB5ACF30DAD841EF6375287225186B20CF0B07790AE1ABCD23D8F8C8CB975B "单击放大")

   您还可以返回云测试首页查看剩余的今日赠送时长和套餐包时长。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/RZHcWrvTQdClg_VSpSDZ_w/zh-cn_image_0000002789796644.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=11FBA4733FEECF05C8C91546F8FE9E31FED1536FE29A74F62560CD892CBCC35F "单击放大")
8. 如需开具发票，请点击云测试服务页面右上角的"订单查看"。然后在左侧菜单栏中选择"财务结算 > 费用 > 发票管理"，进入发票管理页面对已购订单申请开票。 发票开具周期为华为财务工作人员收到发票申请或您确认结算金额后的次月10号前开具完毕，如遇节假日则顺延。例如，您在11月1日提交发票申请，华为财务工作人员最迟将在12月10日前为您开具发票。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/76wysuKuRAOPm3LL5segYg/zh-cn_image_0000002789636674.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5DE658F5B25A6872F7A4B26EF65874D47AAFD8384C56B175E4DB08D9D7F65EE "单击放大")

### 升级付费档

在使用云测试服务的项目下，您可以通过两种方式将您的项目套餐升级到付费档。升级到付费档后，当您账号内的赠送时长和套餐余额用尽后，超额部分系统将采用按量付费方式结算。

* 方式一：通过"开发者管理 > ID、证书和Profile > APP ID > 项目套餐 > 升级到付费档"将您的项目套餐升级到付费档。
  1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
  2. 在左侧导航栏选择"ID、证书和Profile > APP ID > 项目套餐"，页面顶部选择需要升级付费档的项目。
  3. 定位到云测试服务，点击"升级到付费档"，并在"确认升级"弹框中点击"确认"。 说明
     > * 如您尚未维护账户付费信息，系统会提示您，请您根据提示前往付费服务处完善付费信息。
     > * 如您尚未签署付费服务协议或签署的协议非最新版本，请您阅读并勾选"确认升级"页面底部的选框，完成协议签署后才能升级到付费档。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/VF0fxltlQ0-VZulFNtWYmg/zh-cn_image_0000002818836081.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF93758DE1B9BC08275B0FE220E557484CF28BF2A025BC883DA1ECF53F90BC00 "单击放大")

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/h_7XoPzXR0-ZH1LS-Q3O-w/zh-cn_image_0000002818836087.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA7ABD2C0CBB69C941C9A2A1E3BA016AC92A15919C8C3CF565A1EEA69ABBD0EB)

     如弹出"变更套餐成功提醒"提示框，表示已成功升级到付费档。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/4RydywruRhmqJIH2F3biTg/zh-cn_image_0000002789796640.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8233BE614F93311857E6013B9BBE47679B8CBA45988D3448B74E15CD4336BB0)
  4. 升级成功后，您可以在"开发者管理 > ID、证书和Profile > APP ID > 项目套餐"页签查看开通结果。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/CUpMMm5ZTNWZ7T8pYQsdrA/zh-cn_image_0000002789636692.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=326C177028A4C97EE7293C7258015E34FEF9C728560715B75CBDD1E1700C9180)

* 方式二：在云测试服务主界面，点击"购买套餐包"，在"购买"弹出框中选择"按量付费套餐"，然后点击"开通"升级到付费档。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/fM-058sfRauxm1AvF4QYNg/zh-cn_image_0000002818955995.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B19B098C9EC399D215F79E83B2FBD3EBD8317B1D4737D24D81A1AEDE6ADFEDE "单击放大")

## 费用查询

您可在"开发者管理 > 财务结算 > 费用 > 资金账户/账单"页面查询当前账户的欠费情况、周期汇总账单以及消费明细账单。如您的账户已欠费，请您尽快充值，以免影响使用，您可参考[充值](https://developer.huawei.com/consumer/cn/doc/app/agc-help-topup-0000002277191065)为账户充值。
> 注意
>
> 充值成功后，金额到账有一定延迟，请您耐心等待。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/b4qzaQOtSJGB2XktJHuZEg/zh-cn_image_0000002789636698.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=B426FAEA2929DDC250FD4FEA188DECF030CC729B64B08E69D534AA34DF958A84 "单击放大")

## 申请退款

系统当前支持对一次性资源包进行退款，但有条件限制，需要满足以下两个条件：

* 一次性资源包中的套餐配额未被使用过。
* 购买一次性资源包时，通过第三方（支付宝/微信）扫码支付。

若满足条件且有退款需求，您可以发送退款申请邮件至[agconnect@huawei.com](mailto:agconnect@huawei.com)与我们联系，邮件中需包含开发者Developer ID和项目ID信息。我们会在1-3个工作日内完成退款审核，并邮件告知您退款申请的处理结果。
> 注意
>
> * 若一次性资源包的套餐配额使用过一部分，则不支持进行退款。
>
>
> * 如果退款申请已经通过审核，将无法取消退款，请您谨慎操作。

成功退款后，您可在云测试服务主界面，查看"套餐包时长"是否已被扣减。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/c9nBx8EwRtCCbKrJsVyfkA/zh-cn_image_0000002818956017.png?HW-CC-KV=V1&HW-CC-Date=20261218T022430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FA5281868C0B6BDC355FE4E0771FDAEC3E340C7140AA91129C3A90AFEB15AA3 "单击放大")
> 说明
>
> 若您在退款成功后再次购买一次性资源包，您仍然能够享受购买折扣。

