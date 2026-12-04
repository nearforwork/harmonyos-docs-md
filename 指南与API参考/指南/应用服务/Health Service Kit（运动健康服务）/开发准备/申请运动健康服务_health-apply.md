# 申请运动健康服务

申请运动健康服务前，请先参考[应用开发准备](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview)，确认开发环境并完成[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)、[添加公钥指纹](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/application-dev-overview#条件必选添加公钥指纹)等基本准备工作，再继续进行以下开发活动。

1. 登录[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入"开发者管理 > ID、证书和Profile > APP ID > 开放能力管理"页面，在应用列表下选择需要申请的应用。

2. 点击**运动健康服务** 对应的**管理**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/dtKOmG6_RpOUtkUA2zowmw/zh-cn_image_0000002798152658.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0FFCC79BB325DEAC035EA516927CA1A4A256B740BE317A3779F94545AB00933)
   > 说明
   > * 暂不支持团队账号下的成员账号独立使用运动健康开发服务，详情请参见[团队账号](https://developer.huawei.com/consumer/cn/doc/start/team-account-guides-0000001053785552)。
3. 单击**申请Health Service Kit服务**，同意协议后，进入数据权限申请页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/q-WtzAg3SJqXM6a6DtSjYQ/zh-cn_image_0000002797992730.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C9C79575311CE2D7FADE98633188B790F2C899DC3F63314AB2BD4823BA22C8B)
4. 产品类型选择**HarmonyOS应用**，并填写申请信息，勾选产品必需申请的数据权限。

   > 说明
   > * 添加运动健康服务时，遵循权限最小化原则。数据访问权限应与业务相符，不可申请超出业务范围或者暂不使用的权限。
   >
   > * 在应用或服务发布后，华为会对权限使用情况进行不定期抽查，抽查形式包括但不限于对已发布的应用进行抽样检查、对API调用情况进行监控、派遣专员核查等。您可以通过在申请运动健康服务前签署的合作协议，了解核查标准以及核查后的处理方式。
   >
   > * 数据类型对应的OAuth权限请参见[权限说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-permission-description)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/u0usv1ITS7S8Q24GrwVX4Q/zh-cn_image_0000002826632597.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=D729D17D803551B5B3A6FF18E810C270CF7D8AD94FB49687864A96E77DF50FA8)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/GTNsiIu7QNiBSQ3E8yZNvg/zh-cn_image_0000002826512655.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E8F565B139B8B306DCA6EC063BEFA19E48ABCF73D29C2AC5F5C96937158267C)
5. 为保障用户隐私和数据安全，运动健康服务需要开发者反馈相关材料和信息，以确保应用向用户请求数据权限是合理的。

   > 说明
   >
   > 请在提交材料前先阅读[申请运动健康被驳回的常见问题](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/health-faqs#申请运动健康被驳回的常见问题)，以避免在您的申请材料中出现同类问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/4SiDG32iTueldGfGupaotA/zh-cn_image_0000002798152660.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F86C96029ED4C22B1F8AFC0628811B999F279C037C0B5788728340F3274EE55)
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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/ch_WygGSQ1u6BG70VddbKA/zh-cn_image_0000002797992732.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=5F1C4A7EBA43BAB92F5A2BE0C8E436DFEAB0CF8519E11CDB5578629A194C43A7)

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/fg-WnK9wQz-rg2gIwYlDIg/zh-cn_image_0000002826632599.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DC64B1AC7B931EF54B6821DFC93CFFBB8DA0A92BE924A838294EF7C51013A3E)
7. 权限管理。

若您的业务范围发生变动，需要修改相应的数据权限，您可以单击"管理"更新权限再次提交申请。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/KXEKmhRdQPufvkbHF7S0sQ/zh-cn_image_0000002826512657.png?HW-CC-KV=V1&HW-CC-Date=20261130T072731Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D95481AE519FAD93D16FD535C3241D5DAE9E0B809BE53D33AABB4970147223F)

