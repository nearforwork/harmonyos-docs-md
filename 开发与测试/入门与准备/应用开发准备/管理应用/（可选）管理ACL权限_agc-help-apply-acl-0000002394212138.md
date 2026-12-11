# （可选）管理ACL权限

## 概述

ACL权限即允许普通应用使用ACL方式跨级别申请的system_basic权限，又名受限开放权限。关于每个ACL权限的介绍、可用场景及其建议方案，请参考[受限开放权限列表](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions)。

若应用/元服务确定使用ACL权限，请按如下流程操作：

**第一步：** **[申请ACL权限](#ZH-CN_TOPIC_0000002789635188__section1845215191112)**

首先需在HarmonyOS 开发者中心申请ACL权限，HarmonyOS 开发者中心会根据应用/元服务的使用场景审核是否可以使用对应的权限。

**第二步：** **[添加ACL权限至Profile文件中](https://developer.huawei.com/consumer/cn/doc/app/agc-help-profile-0000002270709473)**

审批通过、应用/元服务获取ACL权限后，您需创建用于签名的Profile文件，Profile文件将包含应用/元服务已获取的所有ACL权限。

**第三步：[在软件包配置文件中声明权限](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions)**

在软件包配置文件中添加权限信息。
> 注意
>
> 在Profile中添加的权限必须包含软件包中声明的所有权限。如果应用/元服务使用的权限超出申请范围，或申请权限后使用的功能和场景超出可使用的范围，将影响应用/元服务调试或上架。

本文档介绍如何在HarmonyOS 开发者中心申请ACL权限。

## 前提条件

* ACL权限仅允许在实现特殊场景与功能时使用。申请前，请先参考[受限开放权限列表](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions)，确保应用/元服务的场景与功能满足申请ACL权限的条件。
* 目前海外仅支持亚太和欧洲地区申请ACL权限，其他区域暂不开放。

## 申请ACL权限

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)，进入"开发者管理"页面。
2. 左侧导航栏选择"ID、证书和Profile > APP ID"，点击"ACL权限"页签。
3. 在"选择应用"下拉框选择需申请ACL权限的应用/元服务，首先进入"我的申请"页面，若有申请过的权限，将会在此展示。 说明
   > * 支持对申请过的ACL权限按状态进行筛选。
   > * 在草稿态，您可以编辑或删除草稿。
   > * 在审核驳回状态，您可以查看驳回原因或重新申请。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/nOrzWgiuQr-Ynpa7A5zzUw/zh-cn_image_0000002832347471.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=62110A502AFEC02279D2556E890B2FA771CA74660C39DA67C0B5509F6E9BA078 "单击放大")

4. 点击"ACL权限申请"，即可看到可申请的ACL权限列表。
   * 若申请单个权限，可以点击操作栏的"申请开通"，进入权限申请页面。
   * 若申请多个权限，仔细阅读注意事项后勾选"我已知晓"，选择需申请的权限，然后点击"批量申请"，进入权限申请页面。 **一次最多可申请30条权限，如果一次申请多个权限，单条权限的审批结果会通过互动中心和邮件通知您，无需等待所有权限审核完毕，通过后即可使用。**

> 说明
>
> * 界面可选的ACL权限因当前应用类型和开发者类型等条件的不同而存在差异，请以实际展示为准。
> * 选择权限时，请关注各权限的"申请规则"，确保应用/元服务的场景与功能满足申请该权限的条件。
> * 选择权限时，请注意各权限支持的设备类型，确保软件包声明的设备类型范围不超出申请的权限支持的设备类型范围，否则将导致应用/元服务安装失败。
> * 如果应用/元服务使用的受限开放权限超出申请范围，或申请权限后使用的功能和场景超出可使用的范围，将影响应用/元服务调试或上架。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e5/v3/cZJpJibGTg-JmVRfp_FPsQ/zh-cn_image_0000002793526952.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=65527BA7D729C4D8D7B7565435E346F4A0CA9E13E00C5CA1F0F5A7D1AD501633 "单击放大")

5. 申请界面因ACL权限的不同而存在差异，下文仅大致描述权限申请流程，请以实际界面展示为准。
   * 部分权限支持申请条件预检：系统会检测开发者信息和应用信息配置是否满足申请要求，并展示检测结果。
     * 申请单个权限 如权限显示"待填写"，表示满足申请条件。按要求填写申请信息，点击右上角"提交"。

       > 说明
       >
       > 若不满足申请条件，则不支持填写申请信息，且界面会展示相应文字提示：
       >
       > 若原因是当前开发者类型或者应用类型等不可更改的信息不满足权限申请要求，请您重新创建满足条件的账号或者应用后再申请。
       >
       > 若原因是当前应用分类和支持设备暂不满足权限申请要求，请您设置为满足条件的信息后再申请。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/ng9yYRWGShK1puJ0WALbNg/zh-cn_image_0000002795536926.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=12CC90CDDB59EE684D55CEFC93A58FE9CD5CABB6794393A30B3726F5703D6AA9 "单击放大")
     * 批量申请权限
       * 满足申请条件的权限：合并展示在左侧导航栏，按要求逐一填写各权限申请信息，点击右上角"提交"。之后在"我的申请"界面，您可以看到每一条权限的申请记录，单条权限的审批结果会通过互动中心和邮件通知您，通过后即可使用，无需等待所有权限审核完毕。
       * 不满足申请条件的权限：逐一展示在左侧导航栏下方，权限下方显示"不满足申请条件"。 若原因是当前开发者类型或者应用类型等不可更改的信息不满足权限申请要求，请您重新创建满足条件的账号或者应用后再申请。

         若原因是当前应用分类和支持设备暂不满足权限申请要求，请您设置为满足条件的信息后再申请。设置完成后，该权限会被合并展示在满足申请条件的权限栏，之后便可正常申请。

       ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/u9_Vv1bmSU224WNjNuiRqw/zh-cn_image_0000002795400294.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=8CAA129C9F6F7402995B530362E27DBD75A3A2D0C8E2423E9C6A1AD7801F1ED2 "单击放大")
   * 部分权限不支持申请条件预检，可直接申请，但可能存在审批不通过的风险，建议详细了解权限的申请规则，确保满足所有申请条件。 在"新建业务申请"窗口，按要求逐个填写申请信息，点击"提交"。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/yg8HmrDDTiSJFb0CwEroTA/zh-cn_image_0000002793525708.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=30ADDBE4D634332AD59B3F2CFF0E427836666705907E912B17C106BD4B18420F "单击放大")

     需要注意的是，如您同时勾选了支持预检和不支持预检的权限，权限申请页面将统一按[批量申请权限](#ZH-CN_TOPIC_0000002789635188__li2349152082718)的布局展示，其中不支持预检的权限将展示在满足申请条件的权限栏，如下图所示。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/xp_vCgDNSJ2A8JFcAHQnVg/zh-cn_image_0000002823961159.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C659DE74067DA607901EC160D0530F35F701B13134B9A46065D39BE4BE0B0AF2 "单击放大")
   * 若申请信息未填写完成，可以点击申请界面右上角的"保存草稿"，会提示您草稿保存成功。 返回"我的申请"界面，您可以编辑草稿或删除草稿。点击"编辑"进入上次未填写完成的申请界面，在此页面您可以继续保存草稿或提交申请。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/MyjtE7g3Tjq6KXtjb83zvQ/zh-cn_image_0000002822486325.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=88F134CC92C1B7A9842FFCA7A6DE72C74956FF260F850E82BE3DD080F30200D0)
6. 弹出如下对话框，提示您可以创建试用调试Profile来提前试用申请的这些权限。 说明
   >
   > 如未弹出此对话框，请核实当前账号角色是否已[获取"访问调试类证书"权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-team-account-guide-0000002752529227#ZH-CN_TOPIC_0000002789634982__li554810202712)。

   申请单个权限的提示框如下图所示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/PKkKjWPYTP2cl7rhQXlxig/zh-cn_image_0000002797119512.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=77023E75E70DE3CF7C8E43F1D37CD6FC97CBBC93DB7C57C59E4691867770859C)

   批量申请权限的提示框如下图所示。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/AwKt-hLbTpWdECriTEOT_Q/zh-cn_image_0000002825475929.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=291E02FABA6FDD7FB318110CB9218D23CA06085504EBFCC833D014B1B8FE7C64)
   * 如需创建，点击"Profile页面"链接，打开创建试用调试Profile窗口，具体操作可参考[创建试用调试Profile](#ZH-CN_TOPIC_0000002789635188__section1443958124819)。
   * 如无需创建，点击"关闭"，打开互动中心页面，可查看申请已提交的消息。 注意
     >
     > 此入口为创建试用调试Profile的唯一途径，一旦关闭则无法恢复，只能等待ACL权限申请审批通过之后再正式使用权限，请您谨慎操作。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/YjI2qgK4RSeuAB7X-r5G8w/zh-cn_image_0000002789637174.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=C417082128E3D8E53EF2FDA0EAF89E9D5012109D430EA2354B5D9FA9728E078D)

7. 返回"ACL权限"页签，可看到权限申请状态变为"审核中"。权限申请将在限定的审核时长内处理，[步骤5](#ZH-CN_TOPIC_0000002789635188__li696283018438)权限申请页面会展示每个权限的审核时长，您也可以查询[受限开放权限列表](https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/restricted-permissions)了解。审核结果将通过互动中心消息和邮件发送给您，请您耐心等待。

   审核通过后，在"ACL权限申请"页，对应权限的申请状态变为"已通过"。**后续您在为应用/元服务** **[创建Profile](https://developer.huawei.com/consumer/cn/doc/app/agc-help-profile-0000002270709473)时，** **所有** **获取的权限都将全部写入Profile内，** **以** **防止应用/元服务打包上架时因缺少相关配置导致被驳回。** **权限全部写入不会影响后续的传包及上架流程。**
   > 说明
   >
   > ACL权限信息需要添加到Profile中，建议您在创建Profile前先完成ACL权限申请。如果在创建Profile后ACL权限又有变化，需重新创建Profile。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/wq3bI71bQaiH6hc6PWL5XA/zh-cn_image_0000002796978832.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AB1444D719C87B17279C5F32A8C087959E50E3A50955A590F68956E590EAAAD)

   在"我的申请"页面，可看到状态列变为"审核通过"。![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/ZFF96CeJSw2_ASEuiNrMSw/zh-cn_image_0000002796979462.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFB43EAAAAED88EBF65DD6F2FF07207D5953E6866946CE4EDCA88F322DD5AC3F)

## （可选）创建试用调试Profile

ACL权限审核等待期间，您还可以创建试用调试Profile来提前试用您申请的这些权限。试用调试Profile有效期为5天，到期即失效。一个应用/元服务最多支持创建5个试用调试Profile。
> 注意
>
> 您必须先提交ACL权限申请，才能创建试用调试Profile。不支持直接创建试用调试Profile。

具体操作指导如下：

1. 在提交ACL权限申请后弹出的提示框中，点击"Profile页面"链接。 说明
   >
   > 如未弹出此对话框，请核实当前账号角色是否已[获取"访问调试类证书"权限](https://developer.huawei.com/consumer/cn/doc/app/hdc-team-account-guide-0000002752529227#ZH-CN_TOPIC_0000002789634982__li554810202712)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/Li96Zqn5S5STb12lJgK7wA/zh-cn_image_0000002789637160.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=DA455AF740A3DD700EF2D711530CBE2E02998B860BCF1E53FF347C15B350B28E)

   > 说明
   >
   > 提交ACL权限申请后，若界面提示当前应用/元服务的试用调试Profile数量已达到上限，您可先前往"证书、APP ID和Profile > Profile"页面删除部分试用调试Profile，下一次提交ACL权限申请时便可创建新的试用调试Profile。
2. 进入"添加试用调试Profile"页面，配置Profile信息。 ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/UFoZ5n9rSOGH3kyAV-G21A/zh-cn_image_0000002818956461.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=7333BC1973E0C85896C87A6AD94838ED77541B136F8AE11FE721FED27CF15610)

   |参数|说明|
   |:--------|:---------------------------------------------------------------------------------------------------------------------------------|
   |应用名称|自动带入之前申请ACL权限的应用/元服务名称，不可更改。|
   |包名|自动填充，不可更改。|
   |Profile名称|不超过100个字符。|
   |类型|固定为"试用调试"。|
   |选择证书|点击"选择"，选择一个[调试证书](https://developer.huawei.com/consumer/cn/doc/app/agc-help-debug-cert-0000002283256797)。 > 注意 > 仅支持选择调试证书。|
   |选择设备|点击"选择"，选择一个或多个[调试设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937)。最多可选择100个设备，已删除的设备不可选。|
   |申请权限|申请中以及之前已获取的所有ACL权限将会全部写入试用调试Profile。点击"查看"，可以查看权限详情。|

3. 核对Profile信息无误后，点击右上角"添加"，试用调试Profile创建成功。点击"下载"，将生成的Profile保存至本地，供后续签名使用。 说明
   >
   > Profile创建成功即为"生效"状态。若Profile状态变为"失效"，表示当前Profile已不可用，您需要重新创建Profile。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/OVSuh_YmRJWmDh5T57iojw/zh-cn_image_0000002789797098.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=A57B3863210F468B457845F9F25DEE8F500BE1C778926060B20FFEDC62EE504B)

4. （可选）"生效"状态的试用调试Profile还支持修改Profile绑定的调试设备。点击"编辑设备"，重新选择调试设备即可。 说明
   > * 修改调试设备后，会生成新的试用调试Profile，请在生效后重新下载试用调试Profile。
   > * 如后续需添加新的调试设备，请先参考[注册设备](https://developer.huawei.com/consumer/cn/doc/app/agc-help-add-device-0000002283189937)将新设备添加到设备列表，再点击"编辑设备"新增选择该设备，之后重新下载试用调试Profile即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/zWcW42PvQIe0ugbpGTgGmw/zh-cn_image_0000002789797106.png?HW-CC-KV=V1&HW-CC-Date=20261211T070430Z&HW-CC-Expire=31536000000&HW-CC-Sign=2194B46611C8ACE10E589550DFF3C3A2B4422EF43E94006BAABF10F0DA635952)

