# 申请发布Profile

在发布阶段，您需要使用发布证书和发布Profile重新手动签名后，才能编译构建正式发布包。请参考本文档申请并下载发布Profile，手动签名的完整操作请参考[配置签名信息](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-publish-app#section945904791115)。
> 说明
>
> 一个应用最多可申请100个Profile文件。

## 前提条件

* 已[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506) | [创建元服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-atomic-service-0000002247795706)。
* 已[申请发布证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-release-cert-0000002283336729)。
* （如需使用ACL权限）已[申请并获取ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138)。
* 当前账号角色已[获取"访问发布类Profile"权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-team-account-guide-0000002752529227#ZH-CN_TOPIC_0000002752529227__li554810202712)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > Profile"，进入"Profile"页面，点击右上角"添加"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/4ElHe_EnT9Op_4XtPBvwPA/zh-cn_image_0000002755000743.png?HW-CC-KV=V1&HW-CC-Date=20261210T030630Z&HW-CC-Expire=31536000000&HW-CC-Sign=7983ACB22BC3F7623E896C52D4448C74D5F355649929FF7913AB88940E31C43C)
3. 在"添加Profile"页面，填写应用名称、Profile名称等必填信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/fudktk92R22GkDWSuGRCrQ/zh-cn_image_0000002748529377.png?HW-CC-KV=V1&HW-CC-Date=20261210T030630Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEBCF0F0C96B037AD28C11F42B1C216E64B4BD0428CF97D86A0BEFC35A640CA0)

   |参数|说明|
   |:--------|:------------------------|
   |应用名称|选择需要申请发布Profile的应用/元服务名称。|
   |包名|选择应用名称后自动填充。|
   |Profile名称|不超过100个字符。|
   |类型|选择"发布"。|
   |选择证书|点击"选择"，选择一个发布证书。|

4. （可选）如果您之前为应用/元服务申请并获取了ACL权限，还需将权限添加至Profile内，才能真正使用权限。若不涉及使用ACL权限，可忽略此步骤。 选择应用名称后，"添加Profile"页面下方将显示"申请权限"栏。选中"受限ACL权限（HarmonyOS API9及以上）"选项，应用/元服务获取的所有ACL权限都将被添加至Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1b/v3/CHuTXOXYRqW_PjAVlrqSpQ/zh-cn_image_0000002748529381.png?HW-CC-KV=V1&HW-CC-Date=20261210T030630Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D42D551734C0379CEAD7C775FC8A8B466BD9BC333063F6B98C8652F4C2E289B)

   点击"查看"，可在弹出的"选择受限ACL权限"窗口查看当前应用/元服务已获取的ACL权限。 说明
   >
   > 若应用/元服务尚未获取任何ACL权限、或者您想增加更多ACL权限，可点击界面下方的"去申请"，前往"ACL权限"页面申请获取，具体操作请参见[申请ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138#section156171230179)。获取ACL权限后，再参考本文档添加最新权限到Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/XY81OM4vRRm39Ka-Or_jwg/zh-cn_image_0000002748529375.png?HW-CC-KV=V1&HW-CC-Date=20261210T030630Z&HW-CC-Expire=31536000000&HW-CC-Sign=6B1DE9D8B8012956A3A6FCBDE21180693596324E190525D7A8618AA83DAFA221 "点击放大")

5. 点击右上角"添加"，发布Profile申请成功，同时Profile关联的发布证书对应的指纹已自动添加到当前应用/元服务。

   如果应用/元服务集成的华为开放能力依赖公钥指纹，后续您**无需**再为其手动配置公钥指纹。如不涉及指纹配置，请忽略此提示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/T668AwU2RzuY1yb2nKrDug/zh-cn_image_0000002748529379.png?HW-CC-KV=V1&HW-CC-Date=20261210T030630Z&HW-CC-Expire=31536000000&HW-CC-Sign=19F4EE1014FD5E127A17DAA7B452E3DF0F47B6BDD47A192BDFF22987DB087359)

   如提示当前应用/元服务添加的证书指纹数量达到上限，则请先[删除部分不需要的公钥指纹](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cert-fingerprint-0000002278002933#section459617810019)，再[手动配置公钥指纹](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cert-fingerprint-0000002278002933#section7398154810570)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/PXTqLV_QTxm_3RFSe0bk6A/zh-cn_image_0000002754880871.png?HW-CC-KV=V1&HW-CC-Date=20261210T030630Z&HW-CC-Expire=31536000000&HW-CC-Sign=49520816901CE2FF6FB668F42C48DE6ABDE0EB008F25C3F19694463FD6534389)

6. 点击"下载"，将生成的Profile保存至本地，供后续发布签名使用。 说明
   >
   > Profile申请成功即为"生效"状态。若Profile状态变为"失效"或"已吊销"，表示当前Profile已不可用，您需要重新申请Profile。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/qV_ovuzdSYGdSq2mJG9kYg/zh-cn_image_0000002725441156.png?HW-CC-KV=V1&HW-CC-Date=20261210T030630Z&HW-CC-Expire=31536000000&HW-CC-Sign=3019070E42F1BD06A9121FFCCD7120824FB4056CE858E408C12EF02EEA355A77)

