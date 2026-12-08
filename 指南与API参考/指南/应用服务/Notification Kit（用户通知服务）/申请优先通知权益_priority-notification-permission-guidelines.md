# 申请优先通知权益

当用户终端收到携带[priorityNotificationType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-notification-notificationrequest)字段的通知消息时，系统会将其识别为优先通知并优先显示。

申请优先通知权益存在以下限制：

1）该优先通知消息仅对商务类、社交通讯类应用开放。

2）应用内需具备重要联系人、@我、加急消息提醒功能，且申请后仅在上述场景中使用该能力，申请时需提供相应功能截图/示意图。

3）重要联系人场景需同时接入跳转应用内"重要联系人列表"能力。详情请参考[应用链接说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-uri-config)，[linkFeature](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-uri-config#linkfeature标签说明)字段使用PrimaryContactMgmt即可。

说明：优先通知权益仅允许在审核通过的场景中使用，如果申请权限后使用的功能和场景超出申请的范围，则属于违规，平台将禁用应用的优先通知权益。

## 申请步骤

1. 登录[AppGallery Connect](https://developer.huawei.com/consumer/cn/service/josp/agc/index.html)，选择"开发与服务"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/n7RjpAZFQqyf-Y184hsr_g/zh-cn_image_0000002829708167.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A440F5F0B4FB917ADE5C13C1D87C9C55AF08904DBDB8ED2514E2B7A2A43275C)
2. 在项目列表中找到您的项目，在项目下的应用列表中选择需要申请优先通知权益的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/6QXhB99GSCakp-veQVm2TQ/zh-cn_image_0000002829748109.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=D370EC771D7E064A8DF98CDA08866C77C384008AA2DE7A691DC9915EA2C5B4A7)
3. 进入"项目设置 > 开放能力管理"页面，点击"优先通知"的"申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/hSxdLvkqQ2G2Gyawa9iOMA/zh-cn_image_0000002801308254.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D3B18B5D5D9EFC8F358FFB9E2BA42F924E518E965E526369771BCCF38B84A8F)
4. 开发者可参考"申请原因"中的模板，提供申请必须的相关信息，包括应用介绍、使用场景、申请用途、附件、承诺信息，然后点击"提交"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/ks6keNCKTJOyrFUHYLKxfg/zh-cn_image_0000002801148314.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=B15C72AF4B162D6D90706CA3DE34FEAC517B99C4922A20249BBEECD8D2354D4F)
5. 开发者可通过互动中心的"服务开通申请"消息获取优先通知权益申请结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/m-iOc0p4SAWpDmsXf9DBgg/zh-cn_image_0000002829708169.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=06070A187F01AF0F0BA716C06D5960D9B741791B8B4456498648638218E18E7A)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/vW4wc0CLRpesGv_ztnqaag/zh-cn_image_0000002829748111.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=531A452CD2E3D95ACB77C5AFCEE01FB6BFC3D0D6D7F7FBBDDF593B4340076CF6)
6. 优先通知权益申请通过后，须在"证书、APP ID和Profile"页面下左侧树形菜单的"Profile"页签，点击"添加"重新生成Profile文件，并下载Profile文件到本地，然后在"[发布应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app)"时，须将该Profile打包到应用包中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/0yaEzUxtSfyBAkdaygx2Cg/zh-cn_image_0000002801308256.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=24D7D8336E7F2BEA00634586391218EBC362BEE5E41F11450C0EADC4B4A9329F)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/tI0iQXLUTu6MkSIuECrKCA/zh-cn_image_0000002801148316.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=09FD32B272A321F5F00054E343B176A96A6CF148DE778849EF90A0EA93A3C836)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/re2I55SGTiikisDGYs9yeg/zh-cn_image_0000002829708171.png?HW-CC-KV=V1&HW-CC-Date=20261208T060753Z&HW-CC-Expire=31536000000&HW-CC-Sign=1412522A3543799E2D8127D4C8A7DF7BC151F7371AC22C672D85FD4EDEC06A8F)

