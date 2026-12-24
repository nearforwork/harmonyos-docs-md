# 申请优先通知权益

当用户终端收到携带[priorityNotificationType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-notification-notificationrequest)字段的通知消息时，系统会将其识别为优先通知并优先显示。

申请优先通知权益存在以下限制：

1）该优先通知消息仅对商务类、社交通讯类应用开放。

2）应用内需具备重要联系人、@我、加急消息提醒功能，且申请后仅在上述场景中使用该能力，申请时需提供相应功能截图/示意图。

3）重要联系人场景需同时接入跳转应用内"重要联系人列表"能力。详情请参考[应用链接说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-uri-config)，[linkFeature](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-uri-config#linkfeature标签说明)字段使用PrimaryContactMgmt即可。

说明：优先通知权益仅允许在审核通过的场景中使用，如果申请权限后使用的功能和场景超出申请的范围，则属于违规，平台将禁用应用的优先通知权益。

## 申请步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html)，选择"应用管理"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/XFt_7yzHRyuQICAZ1uJrKw/zh-cn_image_0000002840626053.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=94B7EE82750F705F1DDC43352204747C32863E0EB0D2DC7FFEB68D1C060F73C8)
2. 切换至正确的项目，在项目下的应用列表中选择需要申请优先通知权益的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/NrRtDaU9TSGgr3hykrFzvQ/zh-cn_image_0000002812586198.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D885CB6341F896F4CBEFC33B437826E86EC01B1A49C0F74C0280D255E7EDF66)
3. 进入"开放能力管理"页面，点击"优先通知"的"申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/dJIaDOoMReKw8dkklErWFA/zh-cn_image_0000002812746202.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=9EC915E04795FFC2DD92AAE86936D873083130AE25516ABD9CB361A5066895CA)
4. 在应用类型和业务场景满足后，开发者可参考"申请规则"中的要求，提供申请必须的相关功能示意图，完成声明确认勾选，然后点击"提交"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/iTvqFl9AQOCe6jNd9wpiRQ/zh-cn_image_0000002840746045.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E21F0A397DCCB5341B3E2920B1D92BA3ABEBEAAB225A17785875ABFC7401F32)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/IJi3VipOQCK_tmhkYCSyDA/zh-cn_image_0000002840626055.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA7F881386C13C6C8630568F460CE98B95308590CB7CB0E05424A8CDF68E451C)
5. 开发者可通过互动中心的"服务申请"消息获取优先通知权益申请结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/9VbyBx0uRPWtUmvksC5qAg/zh-cn_image_0000002812586200.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=B388AA7A32E3D7DDC1D7981C2697B21FCD73E33BBDB707BACA93A39F4972F6DD)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/wkGXftrfSMefg8HSIrR8iA/zh-cn_image_0000002812746204.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=A316608A65A03728BFB373EFAD1569843E57F4C5446F62BEA784FE124847BB03)
6. 通知优先通知权益申请通过后，须在"开发者管理"页签下左侧树形菜单的"ID、证书和Profile"->"Profile"菜单，点击"添加"重新生成Profile文件，并下载Profile文件到本地，然后在"[发布应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app)"时，须将该Profile打包到应用包中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/xmhORYziSKSuWlm1crgx_Q/zh-cn_image_0000002840746047.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F6749E5E7B26BEA57643E48590F288997800FF5CDBBC33CB62A7D2AFE03D373)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/daknFGUARMOzNxiFZn4MkQ/zh-cn_image_0000002840626057.png?HW-CC-KV=V1&HW-CC-Date=20261221T083054Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9BBC3EEA9BAEF81926E4D7F8D86EE8EC77793DFBCA06DFDD1A6CDAC0885E957)

