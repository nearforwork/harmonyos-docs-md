# 申请运动健康服务

申请运动健康服务前，请先参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)，确认开发环境并完成[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)、[添加公钥指纹](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview#条件必选添加公钥指纹)等基本准备工作，再继续进行以下开发活动。

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"开发者管理 > ID、证书和Profile > APP ID > 开放能力管理"页面，在应用列表下选择需要申请的应用。

2. 点击**运动健康服务** 对应的**管理**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/3WvjgIIoQcm0wTGCj4Bd3A/zh-cn_image_0000002810524882.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDA7A31F12EC8BB2944B71328227C42DF9F6A6FD1B8DD0C307D7B7EB9D2EA225)
   > 说明
   > * 暂不支持团队账号下的成员账号独立使用运动健康开发服务，详情请参见[团队账号](https://developer.huawei.com/consumer/cn/doc/start/team-account-guides-0000001053785552)。
3. 单击**申请Health Service Kit服务**，同意协议后，进入数据权限申请页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/iq6uHG4YSgqL9uiaavyhug/zh-cn_image_0000002838484815.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E8C6B2BA05F86D0EBCB19E5C7A07B32F848D57634681FCB164F697B00085A49)
4. 产品类型选择**HarmonyOS应用**，并填写申请信息，勾选产品必需申请的数据权限。

   > 说明
   > * 添加运动健康服务时，遵循权限最小化原则。数据访问权限应与业务相符，不可申请超出业务范围或者暂不使用的权限。
   >
   > * 在应用或服务发布后，华为会对权限使用情况进行不定期抽查，抽查形式包括但不限于对已发布的应用进行抽样检查、对API调用情况进行监控、派遣专员核查等。您可以通过在申请运动健康服务前签署的合作协议，了解核查标准以及核查后的处理方式。
   >
   > * 数据类型对应的OAuth权限请参见[权限说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-permission-description)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/_yunZUoyRsex7V--xbCspw/zh-cn_image_0000002810364888.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=EB0D7B0BF3CE8FFEBC9F6B4CF0BE93DE21E0E3E0709010BC2780200476C99609)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/AHuZqQc2TZiEHvAG9-geoQ/zh-cn_image_0000002838524787.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E38AE6BEAD2CB1C9372BA0A83474AF7798274700DACFB8C933B92119D747F93)
5. 为保障用户隐私和数据安全，运动健康服务需要开发者反馈相关材料和信息，以确保应用向用户请求数据权限是合理的。

   > 说明
   >
   > 请在提交材料前先阅读[申请运动健康被驳回的常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-faqs#申请运动健康被驳回的常见问题)，以避免在您的申请材料中出现同类问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/2ZCr5HFKTDa5WMnzjvTySg/zh-cn_image_0000002810524884.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1E0B46FBC5FB383DC29C71FCB871E6D43FCC96D0F66F33BB28B69861FD15795)
6. 申请开通测试权限。

   您提交的申请需要经过人工审核，审核周期约10个工作日，请耐心等待，审批结果将以短信和邮件的形式通知您。
   * 如果提交的材料不满足要求，审批将不能通过，请您根据短信或邮件通知中的驳回原因进行修改并重新提交。重新提交的审核周期约为10个工作日，如有其他疑问，请通过[智能客服](https://developer.huawei.com/consumer/cn/customerService/#/bot-dev-top/faq-top/faq-talk-top)反馈。

   * 如果审批通过，即可进入"已开通测试权限"阶段，应用可调用相应的接口获取运动健康服务数据进行测试开发。

     > 说明
     > * 首次申请开通测试权限后权限将及时生效，若业务范围发生变动，修改权限并重新提交申请，请修改测试权限1小时后进行测试验证。
     >
     > * 当前审核通过仅以开发测试为目的，测试阶段有用户数量的限制，仅前100位用户可使用您申请应用中的华为运动健康服务。为解除用户数量的限制，请在应用完成开发测试验证后提交验证申请，具体请参见[申请验证获取正式权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-verification)提交验证申请。
     >
     > * 测试权限开通后，请于一年内完成[申请验证获取正式权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-verification)操作，否则平台将关闭您已开通的测试权限。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/7-Abr3tYQkWDF5R09AdtDg/zh-cn_image_0000002838484817.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=F45FE52EE269F7C7535C1CFDD86FF8955AE7D822FA1218A0D3511B71C77F29CF)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/sAnygBAfQzuaxiEe5D2-zA/zh-cn_image_0000002810364890.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=EFFE5586E17F4C75291523A8644D90F43E001FC609BC65AFADAA5CB7348657FD)
7. 权限管理。

若您的业务范围发生变动，需要修改相应的数据权限，您可以单击"管理"更新权限再次提交申请。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/nSLcF-a1SoiqfpkEKmVjHA/zh-cn_image_0000002838524789.png?HW-CC-KV=V1&HW-CC-Date=20261217T121132Z&HW-CC-Expire=31536000000&HW-CC-Sign=049FC96A9F0DFDA6675533D80C22431AE3B17A7A2FC56558BAA5F53D82F7A79C)

