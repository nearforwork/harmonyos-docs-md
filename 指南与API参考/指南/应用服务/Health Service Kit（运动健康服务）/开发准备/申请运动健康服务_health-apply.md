# 申请运动健康服务

申请运动健康服务前，请先参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)，确认开发环境并完成[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)、[添加公钥指纹](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview#条件必选添加公钥指纹)等基本准备工作，再继续进行以下开发活动。

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"开发者管理 > ID、证书和Profile > APP ID > 开放能力管理"页面，在应用列表下选择需要申请的应用。

2. 点击**开放能力申请** ，搜索运动健康服务并点击**管理**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/I7pFRKU8SlaOnLBMNxf7Bg/zh-cn_image_0000002815738984.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=F09BCF649411C24D81FBC1ADF11FBD4DBA4B294B39BFDAB312DE22982E2743B8)
   > 说明
   > * 暂不支持团队账号下的成员账号独立使用运动健康开发服务，详情请参见[团队账号](https://developer.huawei.com/consumer/cn/doc/doccenter-getting-started/hdc-team-account-overview-0000002723009438)。
3. 单击**申请Health Service Kit服务**，同意协议后，进入数据权限申请页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/c0ELzrdhRQmbEeh0vfQPbg/zh-cn_image_0000002815579014.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C60D4FC7B3FF268D16A0876466A57096F9EDE2DDA00FA2F2346857138A8C37B)
4. 产品类型选择**HarmonyOS应用**，并填写申请信息，勾选产品必需申请的数据权限。

   > 说明
   > * 添加运动健康服务时，遵循权限最小化原则。数据访问权限应与业务相符，不可申请超出业务范围或者暂不使用的权限。
   >
   > * 在应用或服务发布后，华为会对权限使用情况进行不定期抽查，抽查形式包括但不限于对已发布的应用进行抽样检查、对API调用情况进行监控、派遣专员核查等。您可以通过在申请运动健康服务前签署的合作协议，了解核查标准以及核查后的处理方式。
   >
   > * 数据类型对应的OAuth权限请参见[权限说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-permission-description)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7a/v3/88HtLxG8QdSKG4CIQ_peWg/zh-cn_image_0000002843858757.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=9035520ED9F3CE4A16C79F8C122B825DAEB2B2B0DE5E63536A9AD0936B889F78)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/BimEdQNKR8igE9fKY0VsbQ/zh-cn_image_0000002843778777.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=797EEE1106E7554800179CE5CD4E2574C7BBE679ED5746D7C6F6942F67FBBF49)
5. 为保障用户隐私和数据安全，运动健康服务需要开发者反馈相关材料和信息，以确保应用向用户请求数据权限是合理的。

   > 说明
   >
   > 请在提交材料前先阅读[申请运动健康被驳回的常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-faqs#申请运动健康被驳回的常见问题)，以避免在您的申请材料中出现同类问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/3fSKMmliQ2e1JzDu3qdhKA/zh-cn_image_0000002815738986.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=D94FE393E6374EDF1EE749330B111A12C1A615F8666524CD333FBB98F221787F)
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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/A8-UyH29TcGJCSyZSwK3-Q/zh-cn_image_0000002815579016.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=143E47147A8FE16F181D80E7C0EE3DEA505A38B10444EF18488E2C5F67C7B62D)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/0RZT9Tl5T3-lKYepYBg5rg/zh-cn_image_0000002843858759.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CC5E2056753127C55751044CD0122EA742350E80FA3E33E659381345357356D)
7. 权限管理。

若您的业务范围发生变动，需要修改相应的数据权限，您可以单击"管理"更新权限再次提交申请。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/K7D44Z8qQgWYJvFKdzAKSw/zh-cn_image_0000002843778779.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=CCA90449279CEDFA5B6228AB709898766C7097A0E8D6FB5312672C7512AD50A7)

