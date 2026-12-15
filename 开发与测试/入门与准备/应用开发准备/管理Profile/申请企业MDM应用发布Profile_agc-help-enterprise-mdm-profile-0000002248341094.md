# 申请企业MDM应用发布Profile

在发布企业MDM应用时，您需要使用企业MDM应用发布证书和企业MDM应用发布Profile手动签名后，才能编译构建正式发布包。请参考本文档申请并下载企业MDM应用发布Profile。
> 说明
>
> 一个应用最多可申请100个Profile文件。

## 前提条件

* 已[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)。
* 已[申请企业MDM应用发布证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-enterprise-mdm-cert-0000002283256801)。
* （如需使用ACL权限）已[申请并获取ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138)。
* 当前账号角色已[获取"访问发布类Profile"权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-team-account-guide-0000002752529227#ZH-CN_TOPIC_0000002752529227__li554810202712)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > Profile"，进入"Profile"页面，点击右上角"添加"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/IL-I76H4SCO9KoCjOMcTqA/zh-cn_image_0000002725439384.png?HW-CC-KV=V1&HW-CC-Date=20261215T040230Z&HW-CC-Expire=31536000000&HW-CC-Sign=006F17E05ACC5DD32B6B520BD9BCBF1E47955FA4973749825076669873E50A92)

3. 在"添加Profile"页面，填写应用名称、Profile名称等必填信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/jS_muWJuS02QXcnpsrTBlw/zh-cn_image_0000002748609765.png?HW-CC-KV=V1&HW-CC-Date=20261215T040230Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0FAB99928E5361978AA68779C013FECFFDC768A61A869CE108ECFB4539CB1BC)

   |参数|说明|
   |:--------|:---------------------------|
   |应用名称|选择需要申请企业MDM应用发布Profile的应用名称。|
   |包名|选择应用名称后自动填充。|
   |Profile名称|不超过100个字符。|
   |类型|选择"企业MDM应用发布"。|
   |选择证书|点击"选择"，选择企业MDM应用发布证书。|

4. （可选）如果您之前为应用/元服务申请并获取了ACL权限，还需将权限添加至Profile内，才能真正使用权限。若不涉及使用ACL权限，可忽略此步骤。 选择应用名称后，"添加Profile"页面下方将显示"申请权限"栏。选中"受限ACL权限（HarmonyOS API9及以上）"选项，应用/元服务获取的所有ACL权限都将被添加至Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/amYkDv2-TauTMFh9NhGUhw/zh-cn_image_0000002719089786.png?HW-CC-KV=V1&HW-CC-Date=20261215T040230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9809382BD380497B31F43D5B052B022BC87C01B7B9E4B363078C45E238DF808F)

   点击"查看"，可在弹出的"选择受限ACL权限"窗口查看当前应用/元服务已获取的ACL权限。 说明
   >
   > 若应用/元服务尚未获取任何ACL权限、或者您想增加更多ACL权限，可点击界面下方的"去申请"，前往"ACL权限"页面申请获取，具体操作请参见[申请ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138#section156171230179)。获取ACL权限后，再参考本文档添加最新权限到Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/rNVdNaY5Rm2onkmBRj_zDg/zh-cn_image_0000002718929868.png?HW-CC-KV=V1&HW-CC-Date=20261215T040230Z&HW-CC-Expire=31536000000&HW-CC-Sign=753476EA1280A30584B48E808D61841EC0A6AA4B70BFBFF02102A090D2CA3F28 "点击放大")

5. 点击右上角"添加"，企业MDM应用发布Profile申请成功，"Profile"页面展示Profile名称、类型等信息。点击"下载"，将生成的Profile保存至本地，供后续发布签名使用。 说明
   >
   > Profile申请成功即为"生效"状态。若Profile状态变为"失效"或"已吊销"，表示当前Profile已不可用，您需要重新申请Profile。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/hwqVvXRsRtyJlFlA_kpecA/zh-cn_image_0000002727456408.png?HW-CC-KV=V1&HW-CC-Date=20261215T040230Z&HW-CC-Expire=31536000000&HW-CC-Sign=4BD6B1F3A2DF75C3DE3545CEAB710CF58C9DB1CED6B4C37A09F0516F118CF5CE "点击放大")

