# 申请优先通知权益

当用户终端收到携带[priorityNotificationType](https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-apis-inner-notification-notificationrequest)字段的通知消息时，系统会将其识别为优先通知并优先显示。

申请优先通知权益存在以下限制：

1）该优先通知消息仅对商务类、社交通讯类应用开放。

2）应用内需具备重要联系人、@我、加急消息提醒功能，且申请后仅在上述场景中使用该能力，申请时需提供相应功能截图/示意图。

3）重要联系人场景需同时接入跳转应用内"重要联系人列表"能力。详情请参考[应用链接说明](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-uri-config)，[linkFeature](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/app-uri-config#linkfeature标签说明)字段使用PrimaryContactMgmt即可。

说明：优先通知权益仅允许在审核通过的场景中使用，如果申请权限后使用的功能和场景超出申请的范围，则属于违规，平台将禁用应用的优先通知权益。

## 申请步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html)，选择"应用管理"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/vA0tOsE7TQycEckj9v8Jcg/zh-cn_image_0000002815739150.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4E274A37BD3A9F1D21E5BF1B5AB125F1F73291A12F98614FE4184CBED719D71)
2. 切换至正确的项目，在项目下的应用列表中选择需要申请优先通知权益的应用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/6pn_6WeBSaKV-rJwX2dBLA/zh-cn_image_0000002815579180.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8C1D65BDE4D3781216F1B92137A1A0EA7A8BA11D2B627AFA0963CD42E771CE7)
3. 进入"开放能力管理"页面，点击"优先通知"的"申请"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/zrr35tRYTYS1oEwuUWtTaA/zh-cn_image_0000002843858923.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=9AC318E0D636E4317985DE32BA39FD20F3D99DCC5ABC3CC88DD4B2989F235412)
4. 在应用类型和业务场景满足后，开发者可参考"申请规则"中的要求，提供申请必须的相关功能示意图，完成声明确认勾选，然后点击"提交"按钮。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/NvX1LJ3QSt6SGtFsN0wwyA/zh-cn_image_0000002843778943.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=91C5E33FE9B2C8358E07031281D7972D2DAFB0D18A65AE84A9610F7AEB2BCC46)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/3NM7mLaFTlSEKDWbcKFXAQ/zh-cn_image_0000002815739152.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=42831D688892D1DB3E060FD9E77B7BBCB602DBBE085A97BF904397ACFC347B1B)
5. 开发者可通过互动中心的"服务申请"消息获取优先通知权益申请结果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/T0voN00tSaujgCiQGWtGBQ/zh-cn_image_0000002815579182.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=07A6F83C30562C8687C8DE55A7C0351EEC6520E080146DA56ADCE94085515CB9)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/Me_Cz2MsQ16U1EexHMFt-w/zh-cn_image_0000002843858925.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=C431853436DF7D0BA8E495469D1808BCB5B99ADBC6DD01E8967419AD3AF5CD4D)
6. 通知优先通知权益申请通过后，须在"开发者管理"页签下左侧树形菜单的"ID、证书和Profile"->"Profile"菜单，点击"添加"重新生成Profile文件，并下载Profile文件到本地，然后在"[发布应用](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app)"时，须将该Profile打包到应用包中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/vHpVDG_qRma1xhsd6zsDaw/zh-cn_image_0000002843778945.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=F28E4B5A5C0192642C234A5FCCA6C3043D34FBAD81FDDAF75658243E27262F22)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/duuZTKtvR5evd67TxS3LgA/zh-cn_image_0000002815739154.png?HW-CC-KV=V1&HW-CC-Date=20261225T101706Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEB1030D0178331C927AB2B49A702DB097B052A0F558D80FED96F0DD47047DD3)

