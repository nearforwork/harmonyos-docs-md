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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/dLpkSRvlQTuTL5Q27CWjog/zh-cn_image_0000002725439384.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=E32E77A80A6D3B77A0A4D3193129A796EF22EAA065C4E1629A5F09041C11A347)

3. 在"添加Profile"页面，填写应用名称、Profile名称等必填信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/n8QXM4KnRp2qKvqTRTGSKg/zh-cn_image_0000002748530249.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=962FA79E052283208EC523CD345689B73B10B3CD5DB16FF777F83EC311669ACF)

   |参数|说明|
   |:--------|:-------------------------------------------------------------------------------------------------------------------------------------------------------------|
   |应用名称|选择需要申请Profile的应用名称。 如弹出"当前应用未申请In-house发布，去申请"提示，表示当前应用尚未获取In-house分发权限，请先[完成权限申请与审批](https://developer.huawei.com/consumer/cn/verified/enterpriseDistribute)。|
   |包名|选择应用名称后自动填充。|
   |Profile名称|不超过100个字符。|
   |类型|选择"In-house发布"。|
   |选择证书|点击"选择"，选择In-house发布证书。|

4. （可选）如果您之前为应用/元服务申请并获取了ACL权限，还需将权限添加至Profile内，才能真正使用权限。若不涉及使用ACL权限，可忽略此步骤。 选择应用名称后，"添加Profile"页面下方将显示"申请权限"栏。选中"受限ACL权限（HarmonyOS API9及以上）"选项，应用/元服务获取的所有ACL权限都将被添加至Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/HVKDKm8vQaKF27GxEeZvrQ/zh-cn_image_0000002718930426.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=587124F8C5B50660ECA7F2BFA9E7E5E7A8F45E8CF3135C819F8773407236A58E)

   点击"查看"，可在弹出的"选择受限ACL权限"窗口查看当前应用/元服务已获取的ACL权限。 说明
   >
   > 若应用/元服务尚未获取任何ACL权限、或者您想增加更多ACL权限，可点击界面下方的"去申请"，前往"ACL权限"页面申请获取，具体操作请参见[申请ACL权限](https://developer.huawei.com/consumer/cn/doc/app/agc-help-apply-acl-0000002394212138#section156171230179)。获取ACL权限后，再参考本文档添加最新权限到Profile内。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/e6RKnEoAQx22qv2yAvPrhQ/zh-cn_image_0000002748610327.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF2A3340432930CBA31A09F4D8095BF293849ACE6423F62FD20DFAE70A21FF38 "点击放大")

5. 点击右上角"添加"，In-house发布Profile申请成功，"Profile"页面展示Profile名称、类型等信息。点击"下载"，将生成的Profile保存至本地，供后续发布签名使用。 说明
   >
   > Profile申请成功即为"生效"状态。若Profile状态变为"失效"或"已吊销"，表示当前Profile已不可用，您需要重新申请Profile。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/sV1kel4mSXedt_kijK_5Aw/zh-cn_image_0000002755001103.png?HW-CC-KV=V1&HW-CC-Date=20261207T073830Z&HW-CC-Expire=31536000000&HW-CC-Sign=D26595218F6769C45B4B0424C9D59643E2EB29A43D914E367E2C69990D25AAD9)

