# 申请调试Profile

在调试阶段，如果您需要使用手动签名，必须配置调试Profile。请参考本文档申请并下载调试Profile，手动签名的完整操作请参考[手动签名](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-signing-manual)。
> 说明
>
> 一个应用最多可申请100个Profile文件。

## 前提条件

* 已[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506) | [创建元服务](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-atomic-service-0000002247795706)。
* 已[申请调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-cert-0000002283256797)，并[注册调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937)。
* （如需使用ACL权限）已[申请并获取ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138)。
* 当前账号角色已[获取"访问调试类Profile"权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-team-account-guide-0000002752529227#ZH-CN_TOPIC_0000002752529227__li554810202712)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > Profile"，进入"Profile"页面，点击右上角"添加"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/CemEFZyORwyHHFtYtk6Y5A/zh-cn_image_0000002725439384.png?HW-CC-KV=V1&HW-CC-Date=20261204T022230Z&HW-CC-Expire=31536000000&HW-CC-Sign=12023B45FDFFD9712523BF636297D4068C89C5AEB80C45F49606951C7B507465)

3. 在"添加Profile"页面，填写应用名称、Profile名称等必填信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/Mzcdk22kRDKYRT862ks0sg/zh-cn_image_0000002748609303.png?HW-CC-KV=V1&HW-CC-Date=20261204T022230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E3D78D8717195ECB972E06CB18165AD8929048DEDA5E63DCB17AD39C4C9C0923)

   |参数|说明|
   |:--------|:------------------------------------------|
   |应用名称|选择需要申请调试Profile的应用名称。|
   |包名|选择应用名称后自动填充。|
   |Profile名称|不超过100个字符。|
   |类型|选择"调试"。|
   |选择证书|点击"选择"，选择一个调试证书。 > 注意 > 调试Profile不支持选择发布证书。|
   |选择设备|点击"选择"，选择一个或多个调试设备。最多可选择100个设备，已删除的设备不可选。|

4. （可选）如果您之前为应用/元服务申请并获取了ACL权限，还需将权限添加至Profile内，才能真正使用权限。若不涉及使用ACL权限，可忽略此步骤。 选择应用名称后，"添加Profile"页面下方将显示"申请权限"栏。选中"受限ACL权限（HarmonyOS API9及以上）"选项，应用/元服务获取的所有ACL权限都将被添加至Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/MlWLeYCCSj6k9XQ7T7lKcg/zh-cn_image_0000002719089326.png?HW-CC-KV=V1&HW-CC-Date=20261204T022230Z&HW-CC-Expire=31536000000&HW-CC-Sign=204EF8ED0CB0A383315CB80F913125FFD8BF96A2F3BE6268A6BAEF47B49B7837)

   点击"查看"，可在弹出的"选择受限ACL权限"窗口查看当前应用/元服务已获取的ACL权限。 说明
   >
   > 若应用/元服务尚未获取任何ACL权限、或者您想增加更多ACL权限，可点击界面下方的"去申请"，前往"ACL权限"页面申请获取，具体操作请参见[申请ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138#section156171230179)。获取ACL权限后，再参考本文档添加最新权限到Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/FvXYHaH_Q3mXN9ktWMVfLg/zh-cn_image_0000002719089320.png?HW-CC-KV=V1&HW-CC-Date=20261204T022230Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA51B8F134AA9D7725F91925294F789AC8C4C0275857FAC9F51CE93D2294D39E "点击放大")

5. 点击右上角"添加"，调试Profile申请成功。

   如果当前应用/元服务尚未配置Profile关联的调试证书对应的指纹，还会提示您进行配置，具体操作可参考[配置公钥指纹](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cert-fingerprint-0000002278002933)。此操作只有应用/元服务集成了依赖公钥指纹的华为开放能力时才需执行，如不涉及请忽略。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/K_HRoyz1SUaiKmkf5Vy4EA/zh-cn_image_0000002725440718.png?HW-CC-KV=V1&HW-CC-Date=20261204T022230Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF91803B7A5A8BB4E7AB2930F18E9841241975E00A56A7C87D5DF9C831AFCDC8)

6. 点击"下载"，将生成的Profile保存至本地，供后续签名使用。 说明
   > * Profile申请成功即为"生效"状态。若Profile状态变为"失效"或"已吊销"，表示当前Profile已不可用，您需要重新申请Profile。
   > * 如果您在创建Profile后再次修改了ACL权限，需重新创建新的Profile。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/2P6f3MOKRbOsMZTFz4V3bQ/zh-cn_image_0000002725280786.png?HW-CC-KV=V1&HW-CC-Date=20261204T022230Z&HW-CC-Expire=31536000000&HW-CC-Sign=918F565DF8987A001401509C069C02C5E12F789AD6970AE96E732C634E0F7DBC)

7. （可选）"生效"状态的调试Profile还支持修改Profile绑定的调试设备。点击"编辑设备"，重新选择调试设备即可。 说明
   > * 修改调试设备后，会生成新的调试Profile，请在生效后重新下载调试Profile。
   > * 如后续需添加新的调试设备，请先参考[注册设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937)将新设备添加到设备列表，再点击"编辑设备"新增选择该设备，之后重新下载调试Profile即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/qoWCPu7uTUWWB0c2Ek4lNA/zh-cn_image_0000002748529229.png?HW-CC-KV=V1&HW-CC-Date=20261204T022230Z&HW-CC-Expire=31536000000&HW-CC-Sign=E39F4CB485A3B2C4F63701BFC9911F06DC66DD9E65A167372745DD647EAB1A24)

