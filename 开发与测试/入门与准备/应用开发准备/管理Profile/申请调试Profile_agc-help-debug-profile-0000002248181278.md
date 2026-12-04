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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/CemEFZyORwyHHFtYtk6Y5A/zh-cn_image_0000002725439384.png?HW-CC-KV=V1&HW-CC-Date=20261130T074230Z&HW-CC-Expire=31536000000&HW-CC-Sign=5687D9535F7A8BD20DBCA47F96C0D2DA2C04A7183CE3FE08E897E8B80791AE8F)

3. 在"添加Profile"页面，填写应用名称、Profile名称等必填信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/Mzcdk22kRDKYRT862ks0sg/zh-cn_image_0000002748609303.png?HW-CC-KV=V1&HW-CC-Date=20261130T074230Z&HW-CC-Expire=31536000000&HW-CC-Sign=620DC40D0DD5DF1FA998AAD13F3F7D5254118C709672EBA99AC134D0FE85DBD7)

   |参数|说明|
   |:--------|:------------------------------------------|
   |应用名称|选择需要申请调试Profile的应用名称。|
   |包名|选择应用名称后自动填充。|
   |Profile名称|不超过100个字符。|
   |类型|选择"调试"。|
   |选择证书|点击"选择"，选择一个调试证书。 > 注意 > 调试Profile不支持选择发布证书。|
   |选择设备|点击"选择"，选择一个或多个调试设备。最多可选择100个设备，已删除的设备不可选。|

4. （可选）如果您之前为应用/元服务申请并获取了ACL权限，还需将权限添加至Profile内，才能真正使用权限。若不涉及使用ACL权限，可忽略此步骤。 选择应用名称后，"添加Profile"页面下方将显示"申请权限"栏。选中"受限ACL权限（HarmonyOS API9及以上）"选项，应用/元服务获取的所有ACL权限都将被添加至Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/MlWLeYCCSj6k9XQ7T7lKcg/zh-cn_image_0000002719089326.png?HW-CC-KV=V1&HW-CC-Date=20261130T074230Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CBF73A48C4234DC8FB58DD5B649BEFA3F29E2CBB26CF5EA23819637EB6834A7)

   点击"查看"，可在弹出的"选择受限ACL权限"窗口查看当前应用/元服务已获取的ACL权限。 说明
   >
   > 若应用/元服务尚未获取任何ACL权限、或者您想增加更多ACL权限，可点击界面下方的"去申请"，前往"ACL权限"页面申请获取，具体操作请参见[申请ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138#section156171230179)。获取ACL权限后，再参考本文档添加最新权限到Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3/v3/FvXYHaH_Q3mXN9ktWMVfLg/zh-cn_image_0000002719089320.png?HW-CC-KV=V1&HW-CC-Date=20261130T074230Z&HW-CC-Expire=31536000000&HW-CC-Sign=99CBAED73A0AEEF660338920B5AD3EA463541FCFCEA5158FA33AABCE21F637CE "点击放大")

5. 点击右上角"添加"，调试Profile申请成功。

   如果当前应用/元服务尚未配置Profile关联的调试证书对应的指纹，还会提示您进行配置，具体操作可参考[配置公钥指纹](https://developer.huawei.com/consumer/cn/doc/app/agc-help-cert-fingerprint-0000002278002933)。此操作只有应用/元服务集成了依赖公钥指纹的华为开放能力时才需执行，如不涉及请忽略。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/K_HRoyz1SUaiKmkf5Vy4EA/zh-cn_image_0000002725440718.png?HW-CC-KV=V1&HW-CC-Date=20261130T074230Z&HW-CC-Expire=31536000000&HW-CC-Sign=091F2FA8429165698A5A118B9843F606594A214FEDDA37EEDC3B2E096F434964)

6. 点击"下载"，将生成的Profile保存至本地，供后续签名使用。 说明
   > * Profile申请成功即为"生效"状态。若Profile状态变为"失效"或"已吊销"，表示当前Profile已不可用，您需要重新申请Profile。
   > * 如果您在创建Profile后再次修改了ACL权限，需重新创建新的Profile。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/2P6f3MOKRbOsMZTFz4V3bQ/zh-cn_image_0000002725280786.png?HW-CC-KV=V1&HW-CC-Date=20261130T074230Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4A2F1BC36DEB48D1768583A261DDCE586ED0A018C550D9A0FC4C11AD95605C7)

7. （可选）"生效"状态的调试Profile还支持修改Profile绑定的调试设备。点击"编辑设备"，重新选择调试设备即可。 说明
   > * 修改调试设备后，会生成新的调试Profile，请在生效后重新下载调试Profile。
   > * 如后续需添加新的调试设备，请先参考[注册设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937)将新设备添加到设备列表，再点击"编辑设备"新增选择该设备，之后重新下载调试Profile即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/qoWCPu7uTUWWB0c2Ek4lNA/zh-cn_image_0000002748529229.png?HW-CC-KV=V1&HW-CC-Date=20261130T074230Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F90685D6351A124250BB18E74B69BA750E9362C3377098BDFDCA86309EBF371)

