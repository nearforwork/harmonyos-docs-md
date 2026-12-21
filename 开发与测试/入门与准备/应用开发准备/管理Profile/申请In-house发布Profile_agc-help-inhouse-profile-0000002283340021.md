# 申请In-house发布Profile

在发布In-house应用时，您需要使用In-house发布证书和In-house发布Profile手动签名后，才能编译构建正式发布包。请参考本文档申请并下载In-house发布Profile。
> 说明
>
> 一个应用下申请的调试Profile和In-house发布Profile总数不得超过100个。

## 前提条件

* 已[申请In-house发布证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-inhouse-cert-0000002248337770)。
* 已[创建HarmonyOS应用](https://developer.huawei.com/consumer/cn/doc/app/agc-help-create-app-0000002247955506)并[为应用申请In-house分发权限](https://developer.huawei.com/consumer/cn/verified/enterpriseDistribute)。
* （如需使用ACL权限）已[申请并获取ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138)。
* 当前账号角色已[获取"访问发布类Profile"权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-team-account-guide-0000002752529227#ZH-CN_TOPIC_0000002752529227__li554810202712)。

## 操作步骤

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > Profile"，进入"Profile"页面，点击右上角"添加"。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/dLpkSRvlQTuTL5Q27CWjog/zh-cn_image_0000002725439384.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CBB5195A97E1DC2CA9FE02A0CB96CED116534DF815F1D5C8C0DB0E634084E09)

3. 在"添加Profile"页面，填写应用名称、Profile名称等必填信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/n8QXM4KnRp2qKvqTRTGSKg/zh-cn_image_0000002748530249.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BA64D449AC3483032B518A4615D7A3B395EC00BCB513CE9A98CA5B53E4B09EB)

   |参数|说明|
   |:--------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |应用名称|选择需要申请Profile的应用名称。 如弹出"当前应用未申请In-house发布，去申请"提示，表示当前应用尚未获取In-house分发权限，请先[完成权限申请与审批](https://developer.huawei.com/consumer/cn/verified/enterpriseDistribute)。|
   |包名|选择应用名称后自动填充。|
   |Profile名称|不超过100个字符。|
   |类型|选择"In-house发布"。|
   |选择证书|点击"选择"，选择In-house发布证书。|

4. （可选）如果您之前为应用/元服务申请并获取了ACL权限，还需将权限添加至Profile内，才能真正使用权限。若不涉及使用ACL权限，可忽略此步骤。 选择应用名称后，"添加Profile"页面下方将显示"申请权限"栏。选中"受限ACL权限（HarmonyOS API9及以上）"选项，应用/元服务获取的所有ACL权限都将被添加至Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/HVKDKm8vQaKF27GxEeZvrQ/zh-cn_image_0000002718930426.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED7EF74A388795BA30E3151E85DF80D0AA887A73EF765BE1ECAE747F4872F76D)

   点击"查看"，可在弹出的"选择受限ACL权限"窗口查看当前应用/元服务已获取的ACL权限。 说明
   >
   > 若应用/元服务尚未获取任何ACL权限、或者您想增加更多ACL权限，可点击界面下方的"去申请"，前往"ACL权限"页面申请获取，具体操作请参见[申请ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138#section156171230179)。获取ACL权限后，再参考本文档添加最新权限到Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/e6RKnEoAQx22qv2yAvPrhQ/zh-cn_image_0000002748610327.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=14C946B8AF0987200C9A6F916B2E263649D11BF5CD859EB3CD788CC08C8242C9 "点击放大")

5. 点击右上角"添加"，In-house发布Profile申请成功，"Profile"页面展示Profile名称、类型等信息。点击"下载"，将生成的Profile保存至本地，供后续发布签名使用。 说明
   >
   > Profile申请成功即为"生效"状态。若Profile状态变为"失效"或"已吊销"，表示当前Profile已不可用，您需要重新申请Profile。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/sV1kel4mSXedt_kijK_5Aw/zh-cn_image_0000002755001103.png?HW-CC-KV=V1&HW-CC-Date=20261221T093630Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B490115CBD2984335C5C45C9D0FB50F8C9AC600B26AFB42694E8DD51D39501D)

